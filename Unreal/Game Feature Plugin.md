# Game Feature Plugin

## 개요
- UE5에서 추가된 특수한 플러그인으로, 게임 실행 중에 켜고 끌 수 있음
- 일반 플러그인은 프로젝트 설정에서 켜두면 게임 시작할 때 로드돼서 끝날 때까지 그대로 있음. 중간에 켜거나 끌 수 없음
- GFP는 코드로 활성화/비활성화할 수 있고, 그 순간 기능이 기존 게임에 붙었다가 떨어짐
- 게임 재시작이나 맵 재로드가 필요 없고, 메인 게임 코드도 안 고쳐도 됨
- 포트나이트의 시즌 이벤트, 한정 모드가 이런 방식이고 Lyra 샘플도 맵(Experience)마다 필요한 GFP만 골라서 켬

예시: 할로윈 이벤트를 `HalloweenEvent` GFP로 만들면
1. 이벤트 기간이 시작되면 서버나 게임 코드가 플러그인을 활성화함
2. 활성화되는 순간
    - 이미 있는 플레이어 캐릭터에 `호박머리 컴포넌트`가 붙음
    - 캐릭터에 `사탕 던지기` 능력(GAS Ability)이 생김
    - 입력 매핑에 새 키가 추가됨
    - HUD에 이벤트 위젯이 뜸
3. 이벤트가 끝나 비활성화하면 위의 것들이 전부 제거됨

<br>

## 의존성 방향이 뒤집힘

| | 일반 플러그인 | Game Feature Plugin |
|---|---|---|
| 누가 누구를 아나 | 게임이 플러그인을 알고 직접 호출 | 플러그인이 게임을 알고, 게임은 플러그인을 모름 |
| 켜고 끄는 시점 | 프로젝트 설정 (시작할 때 고정) | 실행 중 언제든 |
| 기능이 붙는 방식 | 게임 코드가 직접 사용 | GameFeatureAction이 기존 액터에 주입 |

<br>

## 세팅
- `GameFeatures`, `ModularGameplay` 플러그인을 켜야 함
- Plugins 창에서 새 플러그인 → Game Feature 템플릿으로 생성. 위치는 `Plugins/GameFeatures/` 아래여야 함
- 만들면 플러그인과 같은 이름의 `GameFeatureData` 에셋이 생기는데, 여기에 액션을 넣음
- `.uplugin`의 `BuiltInInitialFeatureState`로 시작 상태를 정할 수 있음 (Installed / Registered / Loaded / Active)

<br>

## 동작 구조

### 1. 받는 쪽 (메인 게임)
액터를 리시버로 등록해둬야 GFP가 컴포넌트를 붙일 수 있음
```c++
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();
    UGameFrameworkComponentManager::AddGameFrameworkComponentReceiver(this);
}

void AMyCharacter::EndPlay(const EEndPlayReason::Type Reason)
{
    UGameFrameworkComponentManager::RemoveGameFrameworkComponentReceiver(this);
    Super::EndPlay(Reason);
}
```
- `ModularGameplayActors` 플러그인의 `AModularCharacter` 같은 클래스를 상속하면 이 등록이 이미 돼있음

### 2. 주는 쪽 (GFP)
`GameFeatureData` 에셋에 액션을 나열함
- `Add Components`: 특정 클래스의 액터에 컴포넌트 추가
- `Add Abilities`: GAS 능력이나 어트리뷰트 부여
- `Add Input Mapping`: 입력 매핑 컨텍스트 추가
- `Add Widgets`, `Add Data Registry` 등
- 직접 만든 커스텀 액션

### 3. 켜고 끄기
```c++
FString URL;
UGameFeaturesSubsystem& GFS = UGameFeaturesSubsystem::Get();
if (GFS.GetPluginURLByName(TEXT("HalloweenEvent"), URL))
{
    GFS.LoadAndActivateGameFeaturePlugin(URL, FGameFeaturePluginLoadComplete());  // 켜기
    // GFS.DeactivateGameFeaturePlugin(URL);                                       // 끄기
}
```
- GFP는 `Installed → Registered → Loaded → Active` 상태를 오가고, 위 함수들이 이 단계를 진행시키거나 되돌림

<br>

## 주의할 점
- C++ 코드를 실행 중에 새로 내려받는 게 아님. GFP 안의 C++ 모듈도 빌드할 때 실행 파일에 포함되고, 한 번 로드된 모듈은 비활성화해도 메모리에서 안 빠짐. 실제로 켜지고 꺼지는 건 액션이 붙인 컴포넌트, 능력, 위젯 같은 것들
- 에셋은 별도 pak이나 청크로 분리해두면 패치나 다운로드로 나중에 전달하는 것도 가능
- 커스텀 액션은 `OnGameFeatureDeactivating`에서 붙였던 걸 직접 제거해줘야 함. 안 하면 비활성화해도 흔적이 남음

- [Unreal Docs: 게임 피처와 모듈식 게임플레이](https://dev.epicgames.com/documentation/ko-kr/unreal-engine/game-features-and-modular-gameplay-in-unreal-engine)
- [모듈과 플러그인 차이](빌드와%20모듈.md)
