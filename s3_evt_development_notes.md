# S3 기반 공용 EVT 처리 시스템 — 개발 설계 노트

> 개발노트 1~3 통합본 · 2026-11-30
>
> 목적: A의 API 및 SQLite, S3 통신 계층, B의 EVT Consumer를 구현할 때 참고하는 설계 기준.
> 아래 SQL, Python, JSON은 구현 참고용 예시이며, 최종 API 명세나 실행 검증이 완료된 코드는 아니다.

## 1. 시스템 구조 및 기본 원칙

### 1.1. 통신 구조

```mermaid
flowchart LR
    U[User 1...N] <-->|API| A[A: FastAPI]
    A <--> DB[(SQLite3)]
    A -->|PUT| AB[S3: AB_evt]
    AB -->|Polling / GET| B[B: Consumer]
    B -->|PUT| BA[S3: BA_evt]
    BA -->|GET| A
    B <--> L[(B Local EVT)]
```

- User의 실제 상호작용 대상은 B이며, A는 API 서버 및 통신 중계자 역할을 수행한다.
- A와 B는 S3를 통해서만 통신한다.
- 여러 User가 작업 목록, 학습 진행률 및 결과를 공유한다. 사용자별 요청 큐나 결과 저장 공간을 만들지 않는다.
- Client는 자체 요청 목록이나 세션별 EVT 상태를 관리하지 않는다. 요청자 정보는 추적용 메타데이터로 저장한다.
- A는 요청 등록 및 전송 이력을 SQLite에 영속적으로 관리한다.
- B는 단일 Consumer로 요청을 수신하고 실제 작업을 처리한다.
- B는 `AB_evt`를 주기적으로 Polling한다. A의 S3 조회는 User의 조회 요청을 기반으로 수행한다.

### 1.2. 저장소 구조 및 책임

```text
S3/
├── AB_evt/                 # A → B: 요청
│   └── {id}.json
└── BA_evt/                 # B → A: 최신 상태 및 결과
    └── {id}.json

A Local/
└── events.db              # 요청 목록 및 전송/조회 상태

B Local/
└── events/                # 인수한 요청 원본 (경로명 예시)
    └── {id}.json
```

| 저장소 | 생성/갱신 | 조회 | 삭제 | 역할 |
| --- | --- | --- | --- | --- |
| A SQLite | A | A | A | EVT 목록, 전송 이력, 상태 조회 기준 |
| `AB_evt` | A | B, A(상태 확인) | B | 요청 전달 |
| `BA_evt` | B | A | 미정 | 최신 실행 상태와 결과 |
| B Local EVT | B | B | B | 인수한 요청 원본 보존 |

S3 경로는 상태가 아닌 **통신 방향(srcdst)** 으로 구분한다. 별도의 `using_evt`는 사용하지 않는다.

### 1.3. 핵심 설계 원칙

1. EVT의 존재 여부는 S3 파일 목록만으로 판단하지 않는다. A의 SQLite를 기준으로 관리한다.
2. A와 B는 각각 자신의 쓰기 영역을 관리한다. 동일 EVT의 BA 상태 갱신 주체는 하나로 유지한다.
3. S3는 개별 Object PUT의 원자성을 제공하지만, 여러 Object에 걸친 트랜잭션을 제공하지 않는다. SQLite와 S3도 하나의 트랜잭션으로 묶을 수 없다.
4. 원본을 안전하게 인수하고 다음 단계가 성공한 후에만 이전 저장소의 데이터를 삭제한다.
5. 실행 상태와 통신 이상 추정은 구분한다. 일시적 조회 누락만으로 작업 실패를 확정하지 않는다.

## 2. A — SQLite 및 FastAPI 구현

### 2.1. SQLite 도입 배경

B가 BA에 결과를 작성하고 AB 요청을 삭제하는 두 작업을 원자적으로 묶을 수 없다. A가 AB와 BA를 서로 다른 시점에 조회하면 EVT가 실제로 존재하더라도 조회 결과에서 빠질 수 있다.

따라서 A는 전체 EVT 목록을 별도로 관리한다. 메모리 목록은 API 재시작 시 유실되므로 SQLite3를 사용한다.

### 2.2. DB 스키마 초안

```sql
CREATE TABLE IF NOT EXISTS events (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    requested_by TEXT,
    created_at   TEXT NOT NULL,
    sent_at      TEXT,
    status       TEXT NOT NULL DEFAULT 'RECEIVED'
);
```

| 컬럼 | 용도 |
| --- | --- |
| `id` | SQLite에서 발급하는 고유 ID. 현재는 Task/EVT 식별자 및 S3 파일명으로 사용 |
| `requested_by` | 요청자 정보. 사용자별 작업 분리가 아닌 추적 목적 |
| `created_at` | API 요청 등록 시각 |
| `sent_at` | S3 전송 성공 시각 |
| `status` | 현재까지 A가 확인한 EVT 생명주기 상태 |

추후 상태 동기화 및 정리 구현에 따라 `accepted_at`, `started_at`, `completed_at`, `last_updated_at` 등을 추가할 수 있다. 구체적인 스키마는 미확정이다. A의 관측 시각과 B가 보고한 실행 시각은 필요 시 구분한다.

### 2.3. ID 발급 및 관리

- UUID 대신 SQLite의 `INTEGER PRIMARY KEY AUTOINCREMENT`를 사용한다.
- INSERT 직후 **해당 Cursor의 `lastrowid`** 를 가져온다.
- DB COMMIT이 성공한 이후 발급 ID를 외부(S3, API 응답)에 사용한다.
- 정상 커밋된 자동 발급 ID를 재사용하지 않도록 `AUTOINCREMENT` 및 `sqlite_sequence`를 초기화하지 않는다.
- ID는 64비트 정수 범위이므로 주기적 초기화가 필요하지 않다. 연속 번호나 실행 순서를 보장하는 값으로 해석하지 않는다.
- DB 파일 삭제, 초기화 또는 오래된 백업 복원 시 기존 S3 파일과 ID가 충돌할 수 있으므로 주의한다.
- 하나의 Task에 생성/취소/재시작 등 여러 EVT가 필요해지면 `task_id`와 `evt_id`를 분리하는 방안을 검토한다.

### 2.4. API 요청 처리 순서

```mermaid
sequenceDiagram
    participant U as User
    participant A as A / FastAPI
    participant D as SQLite
    participant S as S3 / AB_evt
    U->>A: 작업 요청
    A->>D: INSERT (RECEIVED)
    D-->>A: lastrowid + COMMIT
    Note over A,D: DB Connection 종료
    A->>S: PUT {id}.json
    S-->>A: 성공
    A->>D: UPDATE (SENT) WHERE id = ?
    D-->>A: COMMIT
    A-->>U: ID 반환 (응답 형식 예시)
```

| 단계 | 처리 | 성공 후 상태 |
| --- | --- | --- |
| 1 | SQLite INSERT, ID 발급, COMMIT | `RECEIVED` |
| 2 | `AB_evt/{id}.json` PUT | DB에는 아직 `RECEIVED`일 수 있음 |
| 3 | 해당 ID의 전송 시각 및 상태 UPDATE, COMMIT | `SENT` 또는 이미 관측된 후속 상태 |

DB와 S3 사이의 원자성은 보장할 수 없다. 다만 등록 이력이 남아 있으므로 API 재시작 이후에도 해당 EVT의 존재와 불확실한 전송 상태를 추적할 수 있다.

### 2.5. FastAPI 동시성 및 DB Connection 관리

| FastAPI 실행 방식 | 동작 |
| --- | --- |
| 일반 `def` | Thread Pool에서 실행 |
| `async def` | Event Loop에서 실행 |
| Multiple Workers | 독립 프로세스에서 실행 |

현재는 동기 `sqlite3`와 `boto3`를 사용하므로 일반 `def` 방식으로 API를 구현한다.

- SQLite는 동시에 하나의 Write Transaction만 허용한다. 쓰기 요청은 직렬화된다.
- 전역 SQLite Connection을 여러 요청이 공유하지 않는다.
- 각 DB 작업에서 독립 Connection을 생성하고 종료한다. 트랜잭션은 짧게 유지한다.
- S3 I/O 중에는 DB Transaction이나 Write Lock을 유지하지 않는다.
- Lock 경합에 대비하여 Connection `timeout`을 설정한다.
- 초기화 시 WAL 모드를 적용한다. WAL에서는 읽기와 쓰기의 병행이 가능하지만 쓰기끼리는 여전히 직렬화된다.
- 독립적인 INSERT 및 ID 기반 UPDATE 자체에는 별도의 Python `threading.Lock`이 필요하지 않다. 동일 EVT의 여러 상태 갱신에는 상태 역행 방지 조건이 필요하다.

```sql
-- DB 초기화 시 실행. 반환값이 wal인지 확인한다.
PRAGMA journal_mode = WAL;
```

### 2.6. Python 구현 예시

```python
import json
import sqlite3
from contextlib import closing
from datetime import datetime, timezone

DB_PATH = "events.db"


def utc_now():
    return datetime.now(timezone.utc).isoformat()


def register_evt(requested_by):
    with closing(sqlite3.connect(DB_PATH, timeout=5.0)) as conn:
        with conn:
            cursor = conn.execute(
                """
                INSERT INTO events (requested_by, created_at, status)
                VALUES (?, ?, 'RECEIVED')
                """,
                (requested_by, utc_now()),
            )
            evt_id = cursor.lastrowid
        # with conn: 정상 종료 시 COMMIT
    return evt_id


def mark_sent(evt_id):
    with closing(sqlite3.connect(DB_PATH, timeout=5.0)) as conn:
        with conn:
            conn.execute(
                """
                UPDATE events
                SET sent_at = COALESCE(sent_at, ?),
                    status = CASE
                        WHEN status = 'RECEIVED' THEN 'SENT'
                        ELSE status
                    END
                WHERE id = ?
                """,
                (utc_now(), evt_id),
            )


def submit_evt(s3, bucket, requested_by, payload):
    evt_id = register_evt(requested_by)

    # DB Connection 종료 후 S3 통신
    s3.put_object(
        Bucket=bucket,
        Key=f"AB_evt/{evt_id}.json",
        Body=json.dumps(
            {"id": evt_id, "payload": payload},
            ensure_ascii=False,
        ).encode("utf-8"),
        ContentType="application/json",
    )

    mark_sent(evt_id)
    return evt_id
```

위 코드는 기본 처리 순서만 보여준다. 예외 응답, 자동 재전송, 요청 검증, 복구 및 API 라우팅은 포함하지 않았다. `timeout=5.0`은 예시 값이다. `mark_sent()`의 조건부 UPDATE는 조회 요청이 먼저 B의 상태를 반영한 경우 `SENT`로 역행하는 것을 방지하기 위해 추가한 구현 권고 사항이다.

### 2.7. DB 유지보수

- 오래된 EVT 이력은 1주일을 기준으로 주기적으로 정리한다.
- 권고: 생성 시각이 아닌 완료 시각을 기준으로 정리하고 미완료 EVT는 삭제 대상에서 제외한다. 세부 정책은 추후 확정한다.
- SQLite는 삭제된 페이지를 이후 INSERT에 재사용할 수 있다.
- 물리적인 DB 파일 크기를 줄여야 할 때만 `VACUUM`을 검토한다. 운영 중 실행 시 Lock 및 가용성에 유의한다.
- `sqlite_sequence`는 초기화하지 않는다.

## 3. B — EVT Consumer 및 실행 상태 관리

### 3.1. EVT 생명주기

```mermaid
stateDiagram-v2
    [*] --> RECEIVED: A / DB INSERT
    RECEIVED --> SENT: A / AB PUT
    SENT --> ACCEPTED: B / Local 저장 + BA PUT
    ACCEPTED --> RUNNING: B / 실행 시작
    RUNNING --> RUNNING: B / 진행률 갱신
    RUNNING --> COMPLETED: B / 완료
    COMPLETED --> [*]
```

| 상태 | 결정 주체 | 의미 |
| --- | --- | --- |
| `RECEIVED` | A | API 요청 수신 및 SQLite 등록 성공 |
| `SENT` | A | S3의 AB에 요청 전송 성공 |
| `ACCEPTED` | B | 요청 원본을 로컬에 안전하게 저장하고 BA에 인수 상태를 전달 |
| `RUNNING` | B | 실제 작업 실행 중 |
| `COMPLETED` | B | 실제 작업 완료 및 BA에 완료 상태 전달 |

위 순서는 정상 생명주기를 나타낸다. A의 조회 시점에 따라 일부 중간 상태를 관측하지 못할 수 있다. `RUNNING`의 세분화 및 실패/취소 상태는 추후 정의한다.

### 3.2. B의 요청 수신 및 인수 순서

```mermaid
flowchart TD
    P[AB_evt Polling] --> G[S3 GET]
    G --> L[요청 원본 로컬 저장]
    L -->|성공| A[BA PUT: ACCEPTED]
    A -->|성공| D[AB DELETE]
    D --> R[BA PUT: RUNNING]
    R --> E[EVT 실행 및 BA 진행률 갱신]
    E --> C[BA PUT: COMPLETED]
    C -->|성공| X[Local EVT DELETE]
```

| 순서 | 작업 | 지켜야 할 조건 |
| --- | --- | --- |
| 1 | `AB_evt` Polling 및 GET | 대상 EVT 확인 및 파일 읽기 |
| 2 | 로컬에 EVT 원본 저장 | 영속 저장 성공 확인 |
| 3 | BA에 `ACCEPTED` PUT | 로컬 저장이 완료된 후 실행 |
| 4 | AB의 요청 DELETE | BA PUT 성공이 확인된 후 실행 |
| 5 | BA에 `RUNNING` PUT 및 실행 | 동일 EVT의 실행 상태 갱신 |
| 6 | 실행 중 BA 상태 및 진행률 PUT | 동일 Object 덮어쓰기 |
| 7 | BA에 `COMPLETED` PUT | 작업 정상 완료 후 실행 |
| 8 | 로컬 EVT DELETE | 완료 상태 PUT 성공 확인 후 실행 |

**삭제 안전 원칙**

- 로컬 저장 실패 시 BA에 인수 상태를 발행하지 않고 AB를 삭제하지 않는다.
- BA의 `ACCEPTED` PUT 실패 시 AB를 삭제하지 않는다.
- BA의 `COMPLETED` PUT 실패 시 로컬 EVT를 삭제하지 않는다.
- AB 삭제 실패 시의 재시도 및 실행 진행 여부는 추후 확정한다.
- 로컬 파일은 임시 파일에 먼저 저장하고 동일 파일시스템에서 `os.replace()`로 교체하는 방식을 고려한다. 전원 장애까지 대비하려면 파일 및 필요 시 상위 디렉터리의 `fsync()`를 검토한다.

### 3.3. BA_evt 최신 상태 스냅샷

B는 각 EVT에 대응하는 BA Object 하나를 지속적으로 덮어쓴다.

```text
BA_evt/1001.json

ACCEPTED → RUNNING → RUNNING (진행률 갱신) → COMPLETED
```

다음은 상태 JSON의 구현 예시다. 필드명과 세부 진행률 표현은 미확정이다.

```json
{
  "id": 1001,
  "status": "RUNNING",
  "progress": 3,
  "total": 8,
  "updated_at": "2026-11-30T09:40:00+00:00"
}
```

- A는 BA Object를 GET하여 최신 상태를 조회한다.
- S3 Object PUT이 원자적이므로 갱신 중인 불완전한 JSON이 노출되지는 않는다.
- 이 방식은 최신 상태 스냅샷이며, 모든 중간 상태 변경 이력을 보존하는 이벤트 로그는 아니다.
- B의 Consumer와 동일 EVT의 BA 갱신 주체는 하나로 유지한다. 향후 Manager와 Worker가 분리되더라도 BA 쓰기 책임은 단일화한다.
- 정상 흐름에서 별도 분산 Lock은 사용하지 않는다. 비정상 종료 이후 재수신 및 중복 실행은 별도의 복구 설계가 필요하다.

## 4. A — 상태 조회 및 이상 감지

### 4.1. 조회 원칙

1. User의 조회 요청을 받으면 SQLite에서 관리 대상 EVT 목록을 확인한다.
2. AB/BA의 상태를 조회하여 DB의 정보와 비교한다.
3. BA에 유효한 상태가 존재하면 B가 보고한 최신 실행 상태를 반영한다.
4. BA가 없더라도 기존 DB 이력을 잊거나 곧바로 실패로 변경하지 않는다.
5. 필요한 경우 상태 및 이상 감지 결과를 User에게 반환한다.

특정 EVT의 파일명은 ID로 계산할 수 있으므로 직접 GET/HEAD를 사용할 수 있다. 전체 목록 조회 시 개별 조회와 Prefix LIST 중 어느 방식이 효율적인지는 구현 단계에서 결정한다. S3 통신 오류와 실제 Object 미존재는 구분한다.

동시 조회에 대한 구현 권고: 이미 반영한 최신 상태를 이전 스냅샷으로 덮어쓰지 않도록 조건부 UPDATE를 적용한다. 동일한 `RUNNING` 내 진행률의 역행까지 방지하려면 향후 B의 갱신 순번(revision) 등 비교 기준을 정의하는 것이 좋다.

### 4.2. 휴리스틱 기반 이상 감지

| A DB 상태 | AB | BA | 해석 |
| --- | --- | --- | --- |
| `RECEIVED` | 없음 | 없음 | 아직 전송 전이거나 전송 실패 가능성 |
| `RECEIVED` | 있음 | 없음 | S3 PUT 성공 후 DB UPDATE 누락 가능성 |
| `SENT` | 있음 | 없음 | B 수신 대기. 장시간 지속 시 Polling 이상 또는 지연 의심 |
| `SENT` | 없음 | 없음 | 장시간 지속 시 EVT 누락 의심 |
| 임의의 미완료 상태 | 있음 | 있음 | 수신 진행 중일 수 있음. 장시간 지속 시 AB 삭제 실패 의심 |
| `ACCEPTED` | 없음 | 있음 | 실행 대기 |
| `RUNNING` | 없음 | 있음 | 실행 중. 갱신 지연이 허용 시간을 넘으면 정체 의심 |
| `COMPLETED` | 없음 | 없음 | 완료 상태 및 필요한 결과가 DB 등에 보존되고 정리된 경우 정상일 수 있음 |

- 단일 조회 결과만으로 장애를 확정하지 않는다.
- 상태별 경과 시간과 재조회 결과를 함께 고려한다.
- A의 조회가 사용자 요청에 의존하므로 조회 요청이 없는 동안에는 이상을 감지하지 못한다.
- 진행률 갱신 간격이 보장되지 않으면 BA 갱신 지연만으로 B의 종료를 판단할 수 없다. 필요 시 Heartbeat를 별도 검토한다.
- 실행 상태(`status`)와 이상 판단(`health` 등)을 분리하는 방안을 권고한다. 구체적인 필드와 제한 시간은 미확정이다.

## 5. 장애 경계 및 데이터 보존

### 5.1. A 비정상 종료

| 종료 시점 | SQLite | S3 | 남아 있는 문제 |
| --- | --- | --- | --- |
| INSERT COMMIT 전 | 등록 미확정 | 미전송 | 외부에 ID를 사용하지 않음 |
| INSERT COMMIT 후, PUT 전 | `RECEIVED` | 미전송 | 전송 미완료 요청 확인 가능. 원본을 저장하지 않았다면 자동 재전송 불가 |
| PUT 후, UPDATE 전 | `RECEIVED` | AB 또는 이미 B가 인수한 상태 | 전송 성공 여부 확인 및 DB 상태 복구 필요 |
| UPDATE COMMIT 후 | `SENT` 또는 후속 상태 | 전송 완료 | 정상 조회 흐름으로 이어짐 |

S3 PUT 오류 또는 Timeout은 실제 저장 실패를 항상 의미하지 않는다. 자동 재전송 시에는 동일 ID를 사용하더라도 B가 이미 처리했을 가능성을 고려해야 한다.

### 5.2. B 비정상 종료

| 종료 시점 | AB 원본 | B Local 원본 | BA 상태 |
| --- | :---: | :---: | --- |
| GET 후, Local 저장 전 | O | X | 없음 |
| Local 저장 후 | O | O | 없음 |
| ACCEPTED PUT 후 | O | O | `ACCEPTED` |
| AB DELETE 후 | X | O | `ACCEPTED` |
| 작업 실행 중 | X | O | `RUNNING` 등 |
| COMPLETED PUT 후, Local 삭제 전 | X | O | `COMPLETED` |
| Local 삭제 후 | X | X | `COMPLETED` |

정상 수신 순서는 원본 유실 위험을 줄이지만, 디스크 손실 및 비정상 종료 이후의 중복 실행까지 자동 해결하지는 않는다. 재시작 복구 로직은 별도 설계 대상으로 남겨 둔다.

## 6. 구현 체크리스트

아래 체크리스트는 개발 진행을 위한 권장 순서이며 구현 완료를 의미하지 않는다.

### A: API 및 DB

- [ ] SQLite DB 초기화 및 WAL 설정
- [ ] `AUTOINCREMENT` ID 발급 및 COMMIT 검증
- [ ] 요청별 독립 Connection 및 timeout 적용
- [ ] `RECEIVED` → AB PUT → `SENT` 처리 구현
- [ ] User 공용 EVT 조회 및 DB/S3 상태 동기화
- [ ] 동일 EVT의 상태 역행 방지
- [ ] 1주일 기준 DB 정리 정책 구현(세부 기준 확정 후)

### B: Consumer

- [ ] `AB_evt` Polling 및 GET
- [ ] 로컬 EVT 원본의 안전한 저장
- [ ] BA `ACCEPTED` PUT 이후 AB DELETE
- [ ] 실행 및 BA `RUNNING`/진행률 갱신
- [ ] BA `COMPLETED` PUT 이후 로컬 원본 삭제
- [ ] 동일 EVT의 BA 쓰기 주체 단일화

### 검증 시나리오

- [ ] 동시 API 요청에서 ID 중복 및 다른 EVT의 상태 변경이 없는지 확인
- [ ] S3 I/O 중 DB Write Lock이 유지되지 않는지 확인
- [ ] B가 A의 `SENT` UPDATE보다 먼저 인수해도 DB 상태가 역행하지 않는지 확인
- [ ] A 재시작 후 기존 EVT 목록이 유지되는지 확인
- [ ] 로컬 저장 또는 BA PUT 실패 시 AB 원본이 남는지 확인
- [ ] 완료 상태 PUT 실패 시 B Local EVT가 남는지 확인
- [ ] 진행률 갱신 중 A가 정상 JSON을 조회할 수 있는지 확인
- [ ] 삭제/정리 이후에도 자동 발급 ID가 재사용되지 않는지 확인

## 7. 추후 설계 사항 (미확정)

| 항목 | 검토 내용 |
| --- | --- |
| A의 전송 복구 | 요청 JSON 원본을 SQLite에 함께 저장할지, 불확실한 PUT을 어떻게 재확인할지 |
| B 재시작 복구 | Local EVT와 AB/BA 상태 대조, 실행 중 작업의 복구 방법 |
| 중복 실행 방지 | 재전송 및 재수신에 대한 멱등 처리 |
| 실패/취소 | 상태명, 취소 요청 EVT의 구조 및 처리 주체 |
| ID 모델 | 한 Task에 여러 EVT가 생길 경우 Task ID와 EVT ID 분리 |
| 실행 순서 | ID 발급 순서와 S3 도착 순서가 다를 수 있으므로 엄격한 FIFO가 필요한지 검토 |
| RUNNING 세분화 | 학습 단계, 진행률, 로그 및 상태 JSON 명세 |
| 조회 동시성 | 상태 갱신 순번, 최신 상태 비교 기준, 조회 방식 |
| 이상 감지 | 상태별 제한 시간, Heartbeat, health 표시 |
| 보존/정리 | 완료 데이터의 1주일 기준, 미완료 제외, BA 삭제 주체 및 시점, 결과 보존 범위 |

---

**설계 요약:** A는 EVT 등록 및 조회의 기준을 SQLite로 유지하고, S3는 A/B 사이의 통신을 담당한다. B는 요청 원본을 로컬에 보존하고 동일 BA Object를 통해 최신 상태를 전달한다. 저장소별 쓰기 책임과 삭제 순서를 분리하여 정상 처리의 동시성 및 유실 위험을 줄인다. 장애 복구 및 중복 실행 방지는 다음 설계 단계에서 확정한다.
