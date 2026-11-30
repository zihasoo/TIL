# UI (UMG)

## UserWidget
- 모든 UI의 부모가 되는 클래스
- C++로 UI를 만들 때 해당 클래스를 상속받으면 됨

## UWidgetComponent
- UI를 컴포넌트로 배치하고 싶을때 사용하는 클래스
- 해당 컴포넌트의 `WidgetClass`를 원하는 UI로 설정해주면 해당 UI가 배치됨
- `WidgetSpace`를 `World`또는 `Screen`으로 설정 가능
- `DrawAtDesiredSize`를 켜주면 디자인한 크기대로 랜더링됨

## Widget Blueprint
- UI에서 사용하는 블루프린트
- 기본 부모는 `UUserWidget`
- Designer 탭에서 UI를 편집하고 Graph 탭에서는 일반적인 블루프린트 작성
- C++에서 `UPROPERTY(meta=(BindWidget))` 로 해놓으면, 해당 멤버 변수는 이름이 정확히 같은 UI요소와 연결됨 (없으면 오류남)

## OnDragOver vs NativeOnDragOver
- 전자는 블루프린트용 래퍼 함수, Native는 C++용
- 래퍼 함수는 인자가 좀 더 단순하고 C++에서 오버라이드 할 수 없음 (가상함수가 아님)
- `NativeOnDragOver`내부에서 `OnDragOver`를 호출하는 형태로 되어있음
- `UUserWidget`의 API 대부분이 Native와 래퍼 함수의 세트로 구성됨

## 드래그 관련 함수들

|      함수      |          설명         |
|--------------|---------------------|
| OnDragDetected | 드래그 시작           |
| OnDragEnter    | 위젯에 처음 들어올 때 |
| OnDragOver     | 위에 있는 동안 계속   |
| OnDragLeave    | 벗어날 때             |
| OnDrop         | 드롭 시               |

<br>

## 메인 UI는 어떻게 만들어야 하는가

PlayerController에서 위젯을 직접 생성

```c++
void AMyPlayerController::BeginPlay()
{
    Super::BeginPlay();

    if (MainUIClass)
    {
        MainUIWidget = CreateWidget<UUserWidget>(this, MainUIClass);
        MainUIWidget->AddToViewport();
    }
}
```

이때 `AddToViewport(100)` 처럼 zorder를 넣어줄 수 있음. 숫자가 클수록 더 위에 그려짐 (hit test 먼저 받음)

UI 2개가 같은 zorder를 가지면 hit test를 받지 않는 레이아웃 위젯이더라도 다른 UI의 hit를 막아버림 (표준인지는 모르겠음. 우연히 알아낸 결과) zorder가 다르면 괜찮음. 

> 둘 다 hit를 받는 위젯이면 당연히 하나만 hit됨. hit되지 않는 위젯과 hit되는 위젯이 만나도 zorder가 같으면 둘 다 hit가 안되는 경우가 있다는 것

### PlayerController에서 생성하는 이유?

위젯을 생성할때 Owner를 지정하게 되는데, PlayerController가 소유하는 것이 가장 자연스러움. (각 클라이언트에 하나씩 존재하기 때문)

Owner가 파괴되면 위젯도 파괴됨. 일반 엑터에 부착하면 라이프사이클 불일치

상황|추천 방식
--|--
메인 HUD, 인벤토리, 메뉴|PlayerController에서 UMG Widget
월드 공간 UI (체력바 등) |WidgetComponent (Actor에 부착)
여러 UI 관리가 복잡해질 때|UI Manager 서브시스템 별도 구성
레거시/디버그 드로잉|AHUD

<br>

## 트러블슈팅

### UMG 색 설정 버그 해결법

UMG에서 UI를 만들다보면 가끔 몇몇 요소에서 아무리 색을 설정해도 내가 설정한 색으로 나오지 않을 때가 있다. 아래는 Tint Color를 완전히 흰색, 불투명으로 설정했지만 인게임에서 반투명으로 나오는 모습이다.

| 인게임 모습 (반투명) | 실제 설정 (불투명) |
|---|---|
| ![bug1](images/umg-색버그-1.png) | ![bug2](images/umg-색버그-2.png) |

이때 설정의 Draw As를 "Border"로 바꿔보면 갑자기 알 수 없는 이미지가 나온다. 크게 띄워봤을 때 언리얼에서 사용되는 아이콘들이 모여있는 텍스쳐 아틀라스로 보였다.

![bug3](images/umg-색버그-3.png)

Image가 아무것도 선택되어 있지 않은데, 저 텍스쳐가 뜨는 이유를 알 수가 없다. 아무리 Draw As와 색상값을 바꿔도 저 텍스쳐는 사라지지 않고, 실제 UI의 색도 바뀌지 않는다.

해결법은 단순하다. Image 드롭다운에서 아무거나 선택하고, clear를 하면 진짜 "None" 상태가 된다. 다시 실행하면 색이 정상 적용 되어있다.

![bug4](images/umg-색버그-4.png)

내가 사용하는 버전은 언리얼 5.7.4인데, 이게 현재 버전의 버그인지, UMG의 고질적인 문제인건지, 또는 오히려 내가 해결한 방법이 버그인건지 모르겠다. (기본값을 엔진단에서 고정해놨는데 그것을 뚫어버린 것일 수도 있음)
