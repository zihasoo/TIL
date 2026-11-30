# Windows API

## Windows OS API 연표

| 연도 | 기술 | 성격 | 메모 |
|---|---|---|---|
| 1985 | Win16 API | OS API | Windows 1.0. 16비트 시절 API |
| 1992 | MFC | 프레임워크 | Windows API를 감싼 C++ 클래스 라이브러리. 처음엔 16비트였고 32비트 버전은 1993년에 나옴 |
| 1993 | Win32 API | OS API | Windows NT 3.1이랑 같이 나옴. 지금까지 쓰는 그 API |
| 1993 | COM | 컴포넌트 모델 | 바이너리 인터페이스 표준. OLE 2가 이 위에 만들어짐 (네트워크 버전인 DCOM은 1996) |
| 1996 | ATL | 프레임워크 | MFC 없이 작고 빠른 COM 컴포넌트를 만들려고 나온 C++ 템플릿 라이브러리. IUnknown, 클래스 팩토리 같은 보일러플레이트를 템플릿으로 찍어줌. 지금은 지원만 하고 새 기능은 안 넣음 |
| 2002 | .NET CLR | 런타임 | .NET Framework 1.0. 관리 코드 실행 환경 |
| 2012 | WinRT | OS 런타임 | Windows 8이랑 같이 나온 새 API 모델. 내부는 COM 기반 |
| 2021 | Windows App SDK | 앱 플랫폼 | 원래 이름은 Project Reunion. WinUI 3 같은 최신 API를 OS 버전이랑 분리해서 Win32 앱에서도 쓸 수 있게 해줌 |

## Windows 그래픽 기술 연표

| 기술 | 등장 | 분류 | 용도 | 언어 | GPU 가속 | 메모 |
|---|---|---|---|---|---|---|
| GDI | 1985 | 그래픽 API | 기본 2D | C/C++ | 버전마다 다름 | XP까지는 드라이버 통해서 가속됐는데 Vista에서 빠짐. 7에서 BitBlt, AlphaBlend 같은 일부 연산만 다시 가속됨. 레거시지만 아직 지원은 됨 |
| Win32 Controls | 1985 | UI 컨트롤 | 표준 GUI | C/C++ | X | 버튼, 에디트 같은 기본 컨트롤은 Windows 1.0부터 있었고, 리스트뷰나 트리뷰 같은 공용 컨트롤(comctl32)은 Windows 95 즈음 추가됨. 내부적으로 GDI로 그림 |
| DirectDraw | 1995 | 그래픽 API | 2D 게임 | C++ | O | DirectX 1.0에 들어있었음. DirectX 8(2000)에서 Direct3D로 합쳐짐. 지금은 deprecated인데 옛날 게임 돌리라고 ddraw.dll은 남아있음 |
| Direct3D | 1996 | 그래픽 API | 3D 렌더링 | C++ | O | DirectX 2.0부터 있었음. DirectX 8부터는 2D도 얘가 담당 |
| GDI+ | 2001 | 그래픽 API | 향상된 2D | C++/C# | X | XP랑 같이 나옴. C#의 System.Drawing이 GDI+ 래퍼. 7에서 GDI 가속이 돌아올 때도 GDI+는 빠짐 |
| WPF | 2006 | UI 프레임워크 | 데스크톱 GUI | C#/XAML | O | .NET 3.0. 내부적으로 Direct3D로 그림 |
| DWM | 2007 | 컴포지터 | 창 합성 | - | O | Vista부터. 각 창을 따로 버퍼에 그려놓고 GPU로 합성해서 화면에 띄움 |
| Direct2D | 2009 | 그래픽 API | 고성능 2D | C++ | O | Windows 7. 새로 짜는 2D 코드는 GDI 말고 이거 쓰라고 MS가 권장함 |
| DirectWrite | 2009 | 텍스트 API | 텍스트 렌더링 | C++ | Direct2D랑 쓸 때만 | 텍스트 레이아웃이랑 글리프 담당. GDI 비트맵에 그리면 CPU로 처리됨. 텍스트 쪽 GDI 대체제 |
| WinRT XAML | 2012 | UI 프레임워크 | 터치 UI | C#/C++ | O | Windows 8 메트로 앱용. 망함 |
| UWP | 2015 | 앱 모델 | 스토어 앱 | C#/C++ | O | WinRT 기반으로 만든 앱 모델. 지금은 유지보수 모드고 새 프로젝트는 WinUI 3 쓰라고 함. 사실상 망함 |
| WinUI 2 | 2018 | UI 프레임워크 | UWP UI | C#/C++ | O | UWP용 컨트롤 라이브러리 (NuGet 패키지). WinUI 3로 대체됨 |
| WinUI 3 | 2021 | UI 프레임워크 | 최신 데스크톱 UI | C#/C++ | O | Windows App SDK 1.0에 포함. 지금 MS가 미는 UI 프레임워크 |

## 대충 흐름

처음(1985 ~ 90년대)에는 GDI랑 기본 컨트롤로 다 그렸다. CPU로 그리고 메시지 루프 돌리는 구조인데, 이게 지금도 Windows의 뼈대다.

90년대 중반에 DirectX가 나오면서 게임은 DirectDraw, Direct3D로 따로 그리기 시작했다. DirectDraw는 실패했다기보다는 DirectX 8에서 Direct3D에 흡수된 거고, 그 뒤로는 2D도 Direct3D가 맡는다. UI 쪽은 GDI+로 조금 좋아진 정도.

Vista 때 크게 바뀌었다. DWM이 들어오면서 화면 합성을 GPU가 하게 됐고, WPF, Direct2D, DirectWrite처럼 GPU로 UI를 그리는 기술이 이 시기에 몰려 나왔다. 근데 Vista에서는 GDI 가속이 빠져서 GDI 쓰는 프로그램은 오히려 느려졌음 (7에서 일부 복구).

Windows 8부터는 모바일 따라간다고 WinRT, UWP를 밀었다. Win32랑 따로 노는 샌드박스 앱 모델이었고 스토어 배포 중심이었는데, Windows Phone이 망하면서 같이 힘을 잃었다.

지금은 다시 Win32로 돌아왔다. 앱은 Win32 그대로 두고 UI만 WinUI 3로 바꾸는 방향이고, 그걸 위한 게 Windows App SDK다.

## 비주얼 스튜디오

### 공유 프로젝트

여러 프로젝트에서 같이 쓰는 코드를 모아두는 프로젝트 유형이다. 공유 프로젝트 자체는 혼자 빌드되거나 실행되지 않고, 이걸 참조하는 프로젝트에 파일이 그대로 포함돼서 그 프로젝트의 일부로 빌드된다.
