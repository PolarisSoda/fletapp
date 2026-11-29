# AI 학습 서버 Manager / Worker 설계 추가 내역

- 정리일: 2026-11-29
- 상태: 설계 검토 단계 (구현 완료 아님)
- 범위: GPU 정보 조회 API, Manager–Worker 통신, Manager 자동 재시작 및 장애 복구

## 1. 기존 시스템 구조

서버 A와 서버 B는 직접 통신할 수 없으며, 공용 S3 버킷을 통해 요청과 결과를 교환한다. 서버 B에서는 Manager가 학습 작업을 관리하고 독립적인 Worker 프로세스가 실제 학습을 수행한다.

```text
Server A (API / CLI)
        ↕
    S3 Bucket
        ↕
Server B
    ├── Manager
    │   ├── S3 이벤트 수신 및 결과 동기화
    │   ├── GPU 상태 조회
    │   ├── Worker 실행 및 복구
    │   └── Worker 상태 조회 및 종료 제어
    └── Train Workers
        ├── 실제 학습 수행
        ├── 진행률 및 결과 기록
        └── Signal 기반 종료 처리
```

## 2. GPU 정보 조회 및 API 제공

### 2.1. 목적

`nvidia-smi`의 기본 콘솔 표를 직접 파싱하지 않고 GPU 정보를 구조화된 형태로 수집하여 API 또는 S3 응답으로 전달한다.

### 2.2. 후보 방식

| 방식 | 장점 | 단점 |
|---|---|---|
| `nvidia-smi --query-gpu` | 추가 Python 패키지 불필요, 구현 간단 | 외부 프로세스 실행 및 CSV 파싱 필요 |
| NVML (`nvidia-ml-py`) | 외부 프로세스 없이 직접 조회, 데이터 구조 자유도 높음 | Python 패키지 및 NVIDIA 드라이버 필요 |
| `gpustat` | JSON 출력 지원, 구현 편리 | 추가 패키지, 제공 데이터 구조에 의존 |

#### nvidia-smi CSV

```bash
nvidia-smi --query-gpu=index,uuid,name,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv,noheader,nounits
```

Python의 `csv` 모듈로 파싱할 수 있다. 위 메모리 값은 MiB이며, GPU에서 지원하지 않는 항목은 `N/A`로 반환될 수 있으므로 처리해야 한다.

#### NVML

```bash
uv add nvidia-ml-py
```

```python
import pynvml as nv


def get_gpu_info():
    nv.nvmlInit()
    try:
        gpus = []
        for index in range(nv.nvmlDeviceGetCount()):
            handle = nv.nvmlDeviceGetHandleByIndex(index)
            memory = nv.nvmlDeviceGetMemoryInfo(handle)
            utilization = nv.nvmlDeviceGetUtilizationRates(handle)
            gpus.append({
                "index": index,
                "uuid": nv.nvmlDeviceGetUUID(handle),
                "name": nv.nvmlDeviceGetName(handle),
                "utilization_percent": utilization.gpu,
                "memory_used_bytes": memory.used,
                "memory_total_bytes": memory.total,
                "temperature_celsius": nv.nvmlDeviceGetTemperature(
                    handle, nv.NVML_TEMPERATURE_GPU
                ),
            })
        return gpus
    finally:
        nv.nvmlShutdown()
```

위 코드는 기본 조회 예시다. 실제 API에서는 NVML 초기화 실패, 미지원 지표, GPU 접근 권한 등의 예외를 처리한다. 반복 수집 시 Manager 시작과 종료 시점에 NVML 초기화 및 해제를 수행하는 방식도 고려한다.

#### gpustat

```bash
uv add gpustat
gpustat --json
```

### 2.3. 설계 방향

- GPU 모델, UUID, 사용률, VRAM 사용량, 온도 등을 제공한다.
- API 응답에서는 단위를 명확하게 정의한다. NVML 메모리 값은 Byte, 위 CSV 조회의 메모리 값은 MiB이다.
- GPU 인덱스는 변경될 수 있으므로 지속적인 식별에는 UUID를 우선 고려한다.
- 별도 의존성을 줄이고 싶다면 CSV, 반복 조회 및 직접 제어가 중요하다면 NVML을 우선 고려한다.
- 최종 방식은 미확정이다.

## 3. Manager ↔ Train Worker 통신

### 3.1. 핵심 원칙

- Manager와 Worker의 생명주기를 분리한다.
- Manager는 Worker의 학습 완료를 기다리지 않는다.
- Manager가 종료되어도 일반적인 Linux 환경에서 Worker는 학습을 계속할 수 있도록 한다.
- 상태 공유에는 PIPE 대신 로컬 JSON 파일을 사용한다.
- 프로세스 제어에는 Linux Signal을 사용한다.
- Task ID는 작업 식별용, PID는 프로세스 제어용으로 구분한다.

PIPE는 실시간 메시지 전달에 적합하지만 Manager가 종료되면 연결이 끊어지고, 읽지 않으면 버퍼가 차서 Worker가 차단될 수 있다. 최신 진행률과 결과를 공유하는 목적이라면 파일 기반 IPC가 단순하고 재시작 복구에도 유리하다.

### 3.2. 작업별 디렉터리

```text
tasks/
├── task_0001/
│   ├── config.json
│   ├── process.json
│   ├── status.json
│   ├── result.json
│   ├── train.log
│   └── worker.lock
└── task_0002/
    └── ...
```

| 파일 | 작성 주체 | 용도 |
|---|---|---|
| `config.json` | Manager | 학습 설정 및 요청 정보 |
| `process.json` | Worker | PID, 프로세스 생성 시간 |
| `status.json` | Manager(최초 대기 상태), Worker(실행 이후) | 진행률 및 작업 상태 |
| `result.json` | Worker | 최종 결과 |
| `train.log` | Worker | 표준 출력 및 오류 로그 |
| `worker.lock` | Worker | 동일 작업의 동시 학습 방지 |

기존 S3 이벤트 ID를 Task ID로 재사용할 수 있다. 동일 Task의 재시도는 같은 디렉터리와 Lock 파일을 사용한다.

### 3.3. Worker 독립 실행

```python
import subprocess
import sys
from pathlib import Path


def start_worker(task_dir: Path):
    task_dir = task_dir.resolve()
    worker_path = Path("/app/train_worker.py")

    with (task_dir / "train.log").open("a") as log:
        return subprocess.Popen(
            [sys.executable, "-u", str(worker_path)],
            cwd=task_dir,
            stdin=subprocess.DEVNULL,
            stdout=log,
            stderr=subprocess.STDOUT,
            start_new_session=True,
            close_fds=True,
        )
```

- `Popen()`은 학습 종료까지 기다리지 않는다.
- `start_new_session=True`로 터미널 세션과 분리한다. 별도의 `nohup`은 일반적으로 필요하지 않다.
- `cwd`로 작업 디렉터리를 지정하여 Worker 내부 파일명을 고정할 수 있다.
- Manager가 살아 있는 동안에는 생성한 `Popen` 객체를 주기적으로 `poll()`하여 종료된 자식 프로세스를 회수한다.
- systemd 등에서 cgroup 전체를 종료하는 정책이 적용되면 세션 분리만으로 Worker의 독립 실행이 보장되지 않는다.

### 3.4. Atomic JSON Write

파일을 직접 덮어쓰면 Manager가 기록 도중 불완전한 JSON을 읽을 수 있다. 같은 디렉터리에 임시 파일을 완성한 뒤 `os.replace()`로 교체한다.

```python
import json
import os
import tempfile
from pathlib import Path


def atomic_write(path: Path, data: dict):
    path = Path(path)
    tmp_path = None
    try:
        with tempfile.NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=path.parent,
            prefix=f".{path.name}.", delete=False,
        ) as f:
            tmp_path = Path(f.name)
            json.dump(data, f, ensure_ascii=False)

        os.replace(tmp_path, path)
    finally:
        if tmp_path is not None:
            tmp_path.unlink(missing_ok=True)
```

일반적인 Linux 로컬 파일시스템에서는 독자가 교체 전 또는 교체 후의 완성된 파일을 읽게 된다. 읽고 있던 기존 파일은 교체 이후에도 기존 inode를 통해 읽을 수 있다.

주의 사항:

- 임시 파일과 대상 파일은 동일 파일시스템에 있어야 한다.
- 원자적 교체는 다중 작성자의 갱신 유실까지 방지하지 않는다. 실행 이후에는 Worker가 상태의 작성 주체가 되도록 한다.
- 원자성과 전원 장애 시 영속성은 별개다. 영속성이 필요하다면 파일 및 디렉터리 `fsync()` 등 추가 처리를 검토한다.

### 3.5. Worker 식별 및 Manager 복구

Worker가 시작되면 직접 자신의 프로세스 정보를 저장한다.

```python
import os
import psutil

atomic_write("process.json", {
    "pid": os.getpid(),
    "create_time": psutil.Process().create_time(),
})
```

Manager 재시작 시 `tasks/*/process.json`을 탐색하고 PID, 생성 시간, 프로세스 생존 여부 및 작업 상태를 함께 확인한다. PID 재사용을 고려하여 PID만으로 기존 Worker라고 판단하지 않는다. 좀비 프로세스도 실행 중으로 간주하지 않는다.

기존 `Popen` 객체를 복원할 수는 없지만 `psutil.Process` 또는 OS Signal로 프로세스 조회 및 제어가 가능하다. 재시작된 Manager가 기존 Worker의 원래 종료 코드를 직접 회수할 수 있다고 가정하지 않는다.

### 3.6. 학습 취소

Manager에서 Worker에 Signal을 전달한다.

```python
import os
import signal

os.kill(pid, signal.SIGTERM)
```

실제 전송 전에는 대상 프로세스의 식별 정보를 검증한다. 더 강한 PID 재사용 경쟁 방지가 필요한 Linux 환경에서는 pidfd 사용을 검토한다.

Worker의 SignalHandler에서는 종료 플래그를 설정하고, 학습 루프에서 체크포인트 저장 및 상태 기록 등 정리 작업을 수행한다.

```python
import signal

stop_requested = False


def handle_signal(signum, frame):
    global stop_requested
    stop_requested = True


signal.signal(signal.SIGTERM, handle_signal)
```

정상 종료에 실패하면 `SIGKILL`을 고려한다. 필요에 따라 `os.killpg()`로 동일 프로세스 그룹을 제어할 수 있으나, 그룹 전체 종료는 자식 프로세스의 정리에도 영향을 미치므로 신중히 사용한다. 강제 종료 시 Worker가 최종 상태를 기록하지 못할 수 있다.

## 4. Worker 실행 시점의 Race Condition

### 4.1. 문제

Manager가 상태를 기록한 후 `Popen()`을 호출하기 전에 죽으면, 실행되지 않은 작업이 실행 중인 것처럼 보일 수 있다. 반대로 Worker 실행 직후 Manager가 죽으면 실행 사실이 기록되지 않을 수 있다.

실행과 상태 기록을 하나의 원자적 트랜잭션으로 만들기는 어려우므로 다음 방식으로 단순화한다.

### 4.2. waiting_worker + Timeout

```text
pending
    ↓ Manager: 실행 요청 기록
waiting_worker
    ↓ Manager: Popen()
    ↓ Worker: Lock 획득 및 자기 정보 기록
running
    ↓ Worker: 결과 및 최종 상태 기록
completed / failed / cancelled
```

- Manager는 실제 실행 여부를 확정하지 않고 최초 `waiting_worker`를 기록한다.
- Worker가 Lock을 획득한 후 PID 및 `running` 상태를 직접 기록한다.
- 일정 시간 이상 `waiting_worker`가 유지되면 동일 Task의 실행을 재시도한다.
- Timeout은 실패 확정이 아니라 재확인 또는 재시도를 위한 휴리스틱이다.
- 재시도 횟수 및 시각은 별도 Manager 메타데이터로 관리하는 것을 고려한다. 기존 Worker의 `running` 상태를 재시도 과정에서 덮어쓰지 않는다.
- 초기화 중인 Worker가 늦게 실행될 수 있으므로 Timeout만으로 중복 학습을 방지할 수는 없다.

### 4.3. Worker 자체 flock

중복 프로세스 실행은 허용하되 동일 Task의 동시 학습은 허용하지 않는다. Worker는 무거운 학습 초기화 전에 Lock을 획득한다.

```python
import fcntl


def main():
    with open("worker.lock", "a") as lock:
        try:
            fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
        except BlockingIOError:
            return

        # 반드시 Lock을 획득한 상태에서 확인한다.
        # cancelled/failed 등도 정책에 따라 재실행을 제한한다.
        if is_task_completed():
            return

        write_process_info()
        update_status({"state": "running"})

        train()

        # 결과를 먼저 기록한 뒤 완료 상태를 기록한다.
        update_status({"state": "completed"})
```

`is_task_completed()`, `write_process_info()`, `update_status()`, `train()`은 구현할 함수이며, 예제는 예외 처리와 최종 결과 기록 구현을 생략했다.

| 상황 | 처리 |
|---|---|
| Manager가 Worker 실행 전에 종료 | Timeout 후 동일 Task 실행 |
| 기존 Worker가 이미 학습 중 | 중복 Worker는 Lock 획득 실패 후 종료 |
| 기존 Worker가 종료되고 완료 상태가 기록됨 | Lock 획득 후 완료 여부 확인, 재실행하지 않음 |
| Worker가 비정상 종료 | 상태 및 프로세스 확인 후 실패 처리 또는 복구 정책 적용 |

Lock은 참여하는 프로세스가 동일한 파일에 대해 협력적으로 사용할 때 동시 실행을 방지한다. 사용 중인 Lock 파일을 삭제하거나 교체하지 않는다. PyTorch 등에서 `fork`로 자식을 생성하면 Lock FD 상속 및 해제 시점에도 주의한다.

정확히 한 번 실행(Exactly-once)을 보장하는 구조는 아니다. 학습 완료 후 완료 상태 기록 전에 장애가 발생하면 재실행 가능성이 남는다.

## 5. crontab + flock을 이용한 Manager 자동 재시작

별도 상주 Watchdog을 구현하는 대신 cron이 1분마다 Manager 실행을 시도하고, `flock`으로 중복 실행을 차단한다.

```bash
crontab -e
```

```cron
* * * * * /usr/bin/flock -n -o /app/manager.lock /app/.venv/bin/python /app/manager.py >> /app/manager.log 2>&1
```

| 옵션 | 역할 |
|---|---|
| `-n` | Lock 획득 실패 시 대기하지 않고 종료 |
| `-o` | 실행할 명령에 Lock FD를 넘기지 않음. `flock` 부모가 명령 실행 중 Lock을 유지 |

- Manager가 정상 실행 중이면 다음 cron 실행은 Python을 시작하기 전에 종료한다.
- Manager가 죽으면 `flock`이 종료되면서 Lock이 해제되고 다음 cron 실행에서 Manager가 재시작된다.
- 재시작 시 작업 디렉터리를 탐색하여 기존 Worker를 복구한다.
- 1분 주기의 Lock 확인 부하는 일반적인 환경에서 매우 작다.
- Lock 파일 존재 여부가 아닌 실제 Lock 점유 여부로 판단한다.

주의 사항:

- 응답 불능 상태(Deadlock 등)는 감지하지 않는다. 필요한 경우 Heartbeat 기반 감시를 추가한다.
- 의도적으로 Manager를 종료해도 다음 cron 실행 시 다시 시작된다. 유지보수 시 cron을 중지하거나 실행 비활성화 정책을 둔다.
- 정상적인 cron 동작을 전제로 복구 지연은 다음 주기까지 약 1분 이내다. 실제 시작 지연은 시스템 상황에 따라 달라진다.
- cron 환경은 일반 셸과 다를 수 있으므로 절대 경로, 작업 디렉터리, S3 인증 정보 및 환경변수를 명시적으로 설정한다.
- 모든 Manager 실행 경로에서 동일한 Lock 규칙을 사용해야 중복 실행을 막을 수 있다. 예시의 `/app` 경로는 실제 환경에 맞게 변경한다.

## 6. S3 이벤트 및 장애 복구 정책

- S3 이벤트 ID를 작업 식별자로 활용하여 재수신 시 기존 작업 기록을 확인한다.
- 요청은 로컬 작업 정보가 안전하게 기록되기 전에 삭제하지 않는다. 삭제 이전 장애로 재수신되는 경우에도 동일 Task ID로 처리한다.
- 기존 완료 작업은 재실행하지 않고 필요한 경우 결과를 다시 S3에 동기화한다.
- 결과 업로드 및 이벤트 정리는 재시도 가능한 형태로 구현한다.
- Manager 메인 루프에서는 일시적 S3 오류 등 예상 가능한 예외를 기록하고 복구하되, 복구 불가능한 오류를 무한히 무시하지 않는다.

| 장애 상황 | 대응 |
|---|---|
| Manager 비정상 종료 | cron + flock 재실행 |
| Manager 중복 실행 | manager.lock |
| Worker 실행 도중 Manager 종료 | waiting_worker + Timeout |
| 동일 Task 동시 학습 | worker.lock |
| 불완전한 JSON 읽기 | os.replace() |
| Worker 강제 종료 | 프로세스 확인 후 실패/취소 상태 정리 |
| 서버 자체 장애 | 체크포인트 기반 복구 또는 수동 재실행 |

## 7. 미확정 사항 및 구현 우선순위

- GPU 조회 방식 최종 선택 (CSV / NVML / gpustat).
- Worker 시작 Timeout, 재시도 간격 및 최대 횟수.
- Worker 실행 실패, 학습 실패, 취소 상태별 재시도 정책.
- 복수 Task의 동시 실행 허용 범위 및 GPU 자원 할당 정책. Task별 Lock만으로는 서로 다른 Task의 GPU 충돌을 막지 못한다.
- 상태 파일의 영속성 수준 및 S3 이벤트 정리 시점.
- 로그 보존/회전, 완료 작업 디렉터리 정리 정책.

### 최소 보장 목표

1. Manager가 죽어도 진행 중인 학습이 유지된다.
2. 동일한 Task가 동시에 두 번 학습되지 않는다.
3. 작업 요청이 조용히 유실되지 않는다.

모든 장애의 완벽한 자동 복구보다 구현 단순성과 유지보수성을 우선한다. 서버 자체의 장애나 복잡한 실패는 체크포인트 및 로그를 기반으로 수동 복구할 수 있도록 설계한다.
