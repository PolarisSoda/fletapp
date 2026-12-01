# WPF 개발노트 — FTP 이미지 탐색 및 Drag & Drop

> 개발 환경: WPF · WPF-UI · FluentFTP · CommunityToolkit.Mvvm
>
> 목적: FTP 서버의 이미지를 Windows 탐색기와 유사한 방식으로 표시하고, 드래그 앤 드롭으로 폴더에 분류한다.
>
> 이미지 한 장의 FTP 획득 시간: 약 0.1초. 아래 코드는 우선 적용할 설계 및 구현 예제이며, 실제 프로젝트에서의 통합 테스트는 아직 수행하지 않았다.

## 목차

- [1. FTP 이미지 지연 로딩 및 UI 가상화](#1-ftp-이미지-지연-로딩-및-ui-가상화)
- [2. GongSolutions를 이용한 Drag & Drop](#2-gongsolutions를-이용한-drag--drop)
- [3. Static FTP Connection Pool](#3-static-ftp-connection-pool)
- [4. 구현 및 테스트 체크리스트](#4-구현-및-테스트-체크리스트)

## 전체 구조 요약

| 번호 | 기능 | 우선 적용 방식 |
| --- | --- | --- |
| 1 | 이미지 표시 및 사전 로딩 | `VirtualizingGridView` + `IsAsync=True` |
| 2 | 이미지 Drag & Drop | `gong-wpf-dragdrop` + `IDropTarget` |
| 3 | FTP 연결 재사용 및 병렬 다운로드 | Static `Ftp` + `BlockingCollection<FtpClient>` |

```mermaid
flowchart TD
    A[ItemsSource: ImageItem 목록] --> B[VirtualizingGridView]
    B --> C[화면 및 가상화 캐시 범위 UI 생성]
    C --> D[IsAsync Binding: Thumbnail Getter]
    D --> E[ImageService 또는 이미지 로딩 헬퍼]
    E --> F[Static Ftp Connection Pool]
    F --> G[FTP 서버]
    G --> H[BitmapImage 생성 및 Freeze]
    H --> I[Image.Source 표시]
    B --> J[GongSolutions DragSource]
    J --> K[폴더 ListView DropTarget]
    K --> L[IDropTarget: 분류 및 하이라이트]
```

---

## 1. FTP 이미지 지연 로딩 및 UI 가상화

### 1-1. IsAsync Binding 방식 (우선 적용)

`VirtualizingGridView`(이하 vgridview)의 UI 가상화를 활용한다. 전체 이미지 경로 목록만 `ItemsSource`에 등록하고, 화면 및 캐시 범위에 필요한 아이템의 `Thumbnail` Getter가 평가될 때 실제 이미지를 다운로드한다.

#### XAML

```xml
<ui:VirtualizingGridView
    ItemsSource="{Binding Images}"
    VirtualizingPanel.IsVirtualizing="True"
    VirtualizingPanel.CacheLength="1,1"
    VirtualizingPanel.CacheLengthUnit="Page"
    VirtualizingPanel.VirtualizationMode="Recycling">

    <ui:VirtualizingGridView.ItemTemplate>
        <DataTemplate>
            <Image Width="120"
                   Height="120"
                   Stretch="Uniform"
                   Source="{Binding Thumbnail, IsAsync=True, Mode=OneWay}" />
        </DataTemplate>
    </ui:VirtualizingGridView.ItemTemplate>

</ui:VirtualizingGridView>
```

| 설정 | 역할 |
| --- | --- |
| `IsAsync=True` | Getter를 백그라운드에서 평가하여 UI 스레드의 대기 방지 |
| `CacheLength="1,1"` | 현재 화면 앞뒤로 캐시 범위 설정 |
| `CacheLengthUnit="Page"` | 캐시 범위를 페이지 단위로 지정 |
| `VirtualizationMode="Recycling"` | 기존 UI 컨테이너 재사용 |
| `Mode=OneWay` | Getter의 결과를 UI에 표시 |

#### C# — ImageItem 예제 (3번의 static Ftp 사용)

```csharp
using System.IO;
using System.Windows.Media.Imaging;

public class ImageItem {
    public string FtpPath { get; }

    public ImageItem(string ftpPath) {
        FtpPath = ftpPath;
    }

    public BitmapImage? Thumbnail {
        get {
            var bytes = Ftp.Download(FtpPath);
            if (bytes is null)
                return null;

            using var stream = new MemoryStream(bytes, writable: false);

            var bitmap = new BitmapImage();
            bitmap.BeginInit();
            bitmap.CacheOption = BitmapCacheOption.OnLoad;
            bitmap.DecodePixelWidth = 160;
            bitmap.StreamSource = stream;
            bitmap.EndInit();
            bitmap.Freeze();

            return bitmap;
        }
    }
}
```

실제 프로젝트에서는 이미지 로딩 코드를 `ImageService` 또는 기존 이미지 처리 헬퍼로 분리해도 된다. 위 예제는 흐름을 한눈에 보기 위한 최소 구현이다. FTP 예외 및 손상 이미지의 디코딩 예외는 해당 로딩 계층에서 처리하고, 실패 시 `null` 또는 기본 이미지를 반환하도록 보완한다.

| BitmapImage 옵션 | 역할 |
| --- | --- |
| `BitmapCacheOption.OnLoad` | 이미지 초기화 완료 후 Stream을 닫을 수 있게 함 |
| `DecodePixelWidth = 160` | 썸네일 해상도로 디코딩하여 메모리 사용량 감소 |
| `Freeze()` | 백그라운드에서 생성된 이미지를 UI 스레드에서 사용할 수 있게 함 |

### 1-2. 동작 및 주의사항

- FluentFTP는 동기 `FtpClient` 사용. `IsAsync=True`가 Getter를 백그라운드에서 평가하므로 Getter 내부에서 `await` 또는 `.Result`를 사용할 필요가 없다.
- 캐시 범위에 UI가 준비되어 Binding이 평가되면 이미지 사전 로딩이 시작된다. 빠른 스크롤 시 다운로드 완료 전에 화면에 나타날 수 있다.
- Recycling으로 Binding 대상이 변경되면 WPF가 이전 비동기 Binding 결과를 무효화한다. 단, 이미 실행 중인 FTP 전송까지 중단시키지는 않는다.
- UI 가상화 캐시는 이미지 데이터의 영구 캐시가 아니다. 캐시 범위를 벗어났다 돌아오면 Getter 재호출 및 FTP 재다운로드가 발생할 수 있다.
- Getter는 여러 번 호출될 수 있으므로 호출 횟수가 정확히 한 번이라는 가정은 하지 않는다.
- 별도 이미지 캐시, 요청 취소, 사용자 정의 Hook 및 Command는 우선 구현하지 않는다. FTP 동시 연결 수는 3번의 Pool로 제한한다.
- `CacheLength` 및 Recycling의 구체적인 동작은 설치된 WPF-UI 버전과 실제 레이아웃에서 확인한다.

### 1-3. 기타 구현 방법 (대안)

| 방식 | 구현 방법 |
| --- | --- |
| Getter + 비동기 로딩 | Getter 호출 시 로딩을 시작하고, 완료 후 `PropertyChanged`로 이미지 갱신 |
| ItemTemplate 이벤트 | `Loaded`, `Unloaded`, `DataContextChanged`로 로딩 및 데이터 교체 감지 |
| Attached Property | `Image`에 사용자 정의 첨부 속성을 추가하고 경로 변경에 따라 로딩 |
| vgridview 상속 | `PrepareContainerForItemOverride`, `ClearContainerForItemOverride` 재정의. 필요시 `ICommand`로 ViewModel 연결 |
| ScrollChanged | 스크롤 위치를 기준으로 필요한 이미지 범위를 직접 계산하고 관리 |

**결정:** 우선 `IsAsync=True`로 구현한다. 실제 성능에서 문제가 발생하면 데이터 캐시, 요청 취소 또는 대안 방식 도입을 검토한다.

참고: [WPF Binding.IsAsync](https://learn.microsoft.com/dotnet/api/system.windows.data.binding.isasync) · [WPF-UI VirtualizingGridView](https://wpfui.lepo.co/api/Wpf.Ui.Controls.VirtualizingGridView.html)

---

## 2. GongSolutions를 이용한 Drag & Drop

### 2-1. 목적 및 라이브러리

- NuGet: [`gong-wpf-dragdrop`](https://www.nuget.org/packages/gong-wpf-dragdrop)
- vgridview 내부 재정렬은 구현하지 않는다.
- vgridview의 이미지 아이템을 다른 컨트롤로 드래그하여 분류한다.
- 대상 예시: 폴더 엔트리를 표시하는 `ListView`.
- 드롭 가능한 폴더는 하이라이트하고, 원본 이미지 목록은 유지한다.

### 2-2. XAML

Page의 루트 요소에 네임스페이스를 추가한다.

```xml
xmlns:dd="urn:gong-wpf-dragdrop"
```

1번의 vgridview에 DragSource 속성을 추가하고, 폴더 목록에 DropTarget을 지정한다.

```xml
<!-- 이미지 목록: 1번의 가상화 설정과 함께 사용 -->
<ui:VirtualizingGridView
    ItemsSource="{Binding Images}"
    dd:DragDrop.IsDragSource="True"
    dd:DragDrop.UseDefaultDragAdorner="True" />

<!-- 폴더 목록 -->
<ListView
    ItemsSource="{Binding Folders}"
    dd:DragDrop.IsDropTarget="True"
    dd:DragDrop.DropHandler="{Binding}" />
```

각 폴더의 `ItemTemplate`에 개별적으로 DropTarget을 등록할 필요 없이, `info.TargetItem`으로 해당 폴더를 식별한다. 위 XAML은 Drag & Drop에 필요한 속성만 나타낸 것으로, 1번의 ItemTemplate 및 가상화 설정은 유지한다.

### 2-3. ViewModel — IDropTarget 구현

```csharp
using GongSolutions.Wpf.DragDrop;
using System.Windows;

// 기존 PageViewModel에 IDropTarget 인터페이스 추가
public void DragOver(IDropInfo info) {
    info.Effects = DragDropEffects.None;
    info.DropTargetAdorner = null;

    if (info.Data is ImageItem image &&
        info.TargetItem is FolderItem folder) {

        // 필요시 CanDrop(image, folder) 등의 조건 추가
        info.Effects = DragDropEffects.Copy;
        info.DropTargetAdorner = DropTargetAdorners.Highlight;
    }
}

public void Drop(IDropInfo info) {
    if (info.Data is ImageItem image &&
        info.TargetItem is FolderItem folder) {

        // DragOver와 동일한 허용 조건을 다시 검사한 후 처리
        folder.Images.Add(image);
    }
}
```

- 기존 PageViewModel의 클래스 선언에 `IDropTarget`을 추가한다. 예시는 클래스 내부 메서드이며, 사용하는 패키지 버전과 대상 프레임워크에 따라 추가 인터페이스 구현이 필요할 수 있다.
- `FolderItem` 및 `folder.Images`는 실제 애플리케이션의 데이터 모델에 맞춰 정의한다.
- 위 코드는 단일 이미지 드래그 기준이다. 실제 파일 이동이 아니라 `ImageItem` 객체의 전달 예제다.

### 2-4. 주요 기능 및 Flet 대응

| 기능 | GongSolutions | Flet 대응 |
| --- | --- | --- |
| 드래그 소스 | `IsDragSource` | `Draggable` |
| 드롭 대상 | `IsDropTarget` | `DragTarget` |
| 그룹 구분 | `DragDropContext` | `group` |
| 드롭 허용 검사 | `DragOver()` | `on_will_accept` |
| 드롭 처리 | `Drop()` | `on_accept` |
| 드래그 데이터 | `info.Data` | 드래그 데이터 |
| 대상 아이템 | `info.TargetItem` | 대상 데이터 |
| 대상 하이라이트 | `DropTargetAdorners.Highlight` | 드롭 대상 강조 |
| 드래그 미리보기 | `UseDefaultDragAdorner` | 드래그 피드백 |

#### 그룹 제한

- 컨트롤 단위 제한: `DragDropContext="A"` 등 지정. 사용자 정의 DropHandler에서는 필요시 `info.IsSameDragDropContextAsSource`를 명시적으로 검사한다.
- 아이템 단위 제한: `ImageItem`과 `FolderItem`에 `Group` 등의 속성을 정의하고 `DragOver()` 및 `Drop()`에서 동일한 조건으로 검사한다.
- 드롭 허용 시 `Highlight`와 `Copy`를 지정한다. 허용하지 않으면 `None`으로 유지한다.
- 폴더 엔트리 외 영역의 드롭을 막으려면 실제 아이템 위에 있는지 추가 검증이 필요할 수 있다.

**검증 필요:** WPF-UI vgridview와 GongSolutions의 실제 조합, 드래그 미리보기, 폴더 하이라이트, 빈 영역 판정, 다중 선택. 소스코드상 호환 가능성은 검토했으나 실제 실행은 미검증이다.

참고: [GongSolutions GitHub 및 문서](https://github.com/punker76/gong-wpf-dragdrop)

---

## 3. Static FTP Connection Pool

### 3-1. 구현 방향

기존 `static Ftp` 클래스의 공개 메서드는 유지한다. 이미지 요청마다 FTP 연결을 새로 만드는 대신, 동기 `FtpClient` 객체 여러 개를 재사용하고 동시에 사용할 수 있는 개수를 제한한다.

- `BlockingCollection<FtpClient>` 사용. 초기 크기 4개.
- Client 객체는 미리 생성하고 실제 연결은 최초 요청 시 수행한다.
- `Take()`로 대여, `Add()`로 반환. 모든 Client가 대여 중이면 추가 요청은 대기한다.
- 하나의 Client는 동시에 하나의 요청만 처리한다.
- `try-finally`로 예외가 발생해도 Client를 반환한다.
- DI 서비스 전환 없이 기존 static 호출 방식을 유지한다.
- 유휴 연결이 종료될 수 있으므로 다음 요청에서 연결을 확인한다. 상시 Keep Alive는 우선 사용하지 않는다.

### 3-2. C# — 최소 구현

```csharp
using System.Collections.Concurrent;
using FluentFTP;

public static class Ftp {
    private const int PoolSize = 4;
    private static readonly BlockingCollection<FtpClient> _pool = new(PoolSize);

    static Ftp() {
        for (int i = 0; i < PoolSize; i++) {
            // 예시 값: 실제 프로젝트의 기존 접속 설정 사용
            _pool.Add(new FtpClient("host", "user", "password"));
        }
    }

    public static byte[]? Download(string path) {
        var client = _pool.Take();

        try {
            if (!client.IsConnected)
                client.Connect();

            return client.DownloadBytes(out var bytes, path)
                ? bytes
                : null;
        } finally {
            _pool.Add(client);
        }
    }
}
```

기존 호출 방식 그대로 사용한다.

```csharp
var bytes = Ftp.Download(path);
```

> 위 코드는 Pool의 최소 구현이다. 실제 연결 장애 복구, 대여 타임아웃, 종료 시 자원 정리까지 구현한 완성 코드는 아니다. 접속 정보는 기존 설정 또는 안전한 자격 증명 관리 방식을 사용한다.

### 3-3. 동작 방식

| 상황 | 처리 |
| --- | --- |
| Client 대여 | `Take()` |
| Client 반환 | `Add()` |
| Client 4개 모두 사용 중 | 반환될 때까지 추가 요청 대기 |
| 스레드 동기화 | `BlockingCollection` 내부에서 처리 |
| 다운로드 예외 | `finally`에서 반환 (실패 연결의 복구/교체는 추가 필요) |
| 최초 연결 또는 연결 종료 | 필요할 때 `Connect()` |
| 연결 수 제한 | Pool 크기만큼 동시 대여 가능 |

`Take()`는 블로킹 메서드이므로 UI 스레드에서 직접 호출하지 않는다. 1번의 `IsAsync=True` Getter와 결합한다.

### 3-4. 추가 고려 사항

- **유휴 연결:** 서버 Idle Timeout으로 연결이 끊길 수 있다. `IsConnected`만으로 실제 연결 상태가 항상 보장되지는 않으므로 전송 실패 시 재연결 및 제한적 재시도를 고려한다.
- **오류 처리:** 통신 오류로 비정상 상태가 된 Client를 그대로 반복 사용하지 않도록 정리하거나 새 객체로 교체한다. 파일 없음과 연결 장애를 구분한다.
- **대기 제한:** 필요시 `TryTake()` 등을 이용해 대여 타임아웃을 추가한다. 전송 자체의 타임아웃도 확인한다.
- **종료 처리:** 새로운 대여를 차단하고 진행 중인 작업을 정리한 후 모든 Client 및 Pool을 Dispose한다.
- **서버 부하:** 4개는 초기 테스트 값이다. 사용자 수 및 서버 최대 접속 수에 따라 조정한다.
- **스레드 사용:** 동기 FTP 전송 및 Pool 대기 중에는 작업 스레드가 점유된다. 빠른 스크롤에서 요청 누적이 문제가 되면 별도 큐 또는 비동기 구조를 검토한다.

### 3-5. 이론적인 다운로드 시간 비교

이미지 40장, 장당 0.1초, 균등한 병렬 처리 및 연결 재사용을 가정한 예시.

| Pool 크기 | 이상적인 다운로드 시간 |
| ---: | ---: |
| 1 | 4초 |
| 2 | 2초 |
| 4 | 1초 |
| 8 | 0.5초 |

실제 측정값이 아니며, FTP 연결 시간, 데이터 연결, 네트워크 대역폭, 서버 처리량, WPF Binding 스케줄링 및 이미지 디코딩에 따라 달라진다.

참고: [FluentFTP GitHub](https://github.com/robinrodricks/FluentFTP) · [.NET BlockingCollection](https://learn.microsoft.com/dotnet/api/system.collections.concurrent.blockingcollection-1)

---

## 4. 구현 및 테스트 체크리스트

### 우선 구현

- [ ] vgridview에 `ImageItem` 목록 연결 및 `IsAsync=True` 썸네일 표시.
- [ ] `OnLoad`, `DecodePixelWidth`, `Freeze()` 적용.
- [ ] 기존 static Ftp 내부에 4개 Client Pool 적용.
- [ ] FTP 및 이미지 디코딩 실패 시 예외 처리와 기본 이미지/빈 상태 처리.
- [ ] `gong-wpf-dragdrop` 설치 및 DragSource/DropTarget 지정.
- [ ] 폴더 `TargetItem` 판정, 허용 조건, `Highlight` 및 `Drop()` 처리.

### 실제 동작 확인

- [ ] 최초 화면의 이미지 로딩 시간과 UI 응답성 확인.
- [ ] 화면 밖 캐시 범위의 Getter 호출 및 FTP 사전 로딩 확인.
- [ ] 빠른 스크롤 시 잘못된 이미지 표시, 요청 누적 여부 확인.
- [ ] 이전 위치로 돌아왔을 때 재다운로드 횟수 확인.
- [ ] 동시에 대여되는 FTP Client가 4개 이하인지 확인.
- [ ] 장시간 유휴 후 FTP 재연결 및 서버 장애 복구 확인.
- [ ] 폴더 하이라이트 및 올바른 폴더로의 드롭 확인.
- [ ] 드롭 금지 대상과 ListView 빈 영역에서의 동작 확인.
- [ ] 원본 이미지 목록이 유지되는지 확인.
- [ ] 앱 종료 시 FTP 연결 및 자원 정리 확인.

### 성능 문제가 있을 때만 추가 검토

- [ ] UI 캐시 범위 및 FTP Pool 크기 조정.
- [ ] 이미지 데이터 메모리/디스크 캐싱 또는 제한된 LRU 캐시.
- [ ] 불필요한 대기 요청 취소 및 현재 화면 요청 우선 처리.
- [ ] Attached Property, 컨테이너 Hook 또는 별도 비동기 로딩 관리자 도입.

**최종 방향:** 기존 컨트롤과 WPF Binding의 기능을 최대한 활용해 구현 복잡도를 낮춘다. 실제로 문제가 확인된 부분부터 추가 개선한다.
