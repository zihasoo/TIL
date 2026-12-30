# Lyra 메모

- `CoreMinimal.h`는 매우 크다 (전혀 미니멀하지 않음)
- UHT랑 UBT는 다르다. UHT는 리플렉션이나 generated.h만 관리하는듯

```c++
const TCHAR* CommandLineContent = FCommandLine::Get();
static bool bLogAssetLoads = FParse::Param(CommandLineContent, TEXT("LogAssetLoads"));
```

- FCommandLine으로 명령줄 인수를 받을 수 있다
- FParse로 편하게 파싱 가능

<br>

- AssetManager는 언리얼에 이미 있는거 상속받고 프로젝트 세팅에서 설정해서 사용.
- 엔진에 싱글톤으로 존재함

<br>

- Lyra에선 GameMode로 게임 형식을 바꾸기보단 GFP를 사용함
- 하나의 게임모드에 해당하는 피쳐를 "익스피리언스"라고 부름

<br>

- 레거시에서는 WorldSettings가 GameMode를 들고 있음 (레벨마다 게임 모드를 다르게 설정하기 위함)
- Lyra에서는 프로젝트 세팅으로 Default GameMode를 넣어버림 (익스피리언스 쓰니까)
- GameMode가 GameState, PlayerState, HUD, DefaultPawn 등을 물고 있음
- 다른 레벨들을 관장하는 중심 레벨을 퍼시스턴트 레벨, P레벨이라고 부름 

<br>

### PlayerController 상속 계층
`ALyraPlayerController` → `ACommonPlayerController` → `AModularPlayerController` → `APlayerController`

- 계층마다 담당 기능이 다르고, 각각 다른 플러그인에 들어있음 → 필요한 것만 골라 쓰고 재사용하려고
- `AModularPlayerController` (ModularGameplayActors 플러그인)
  - `PreInitializeComponents`에서 `UGameFrameworkComponentManager::AddGameFrameworkComponentReceiver(this)` → GFP가 런타임에 컴포넌트를 붙일 수 있게 등록
  - `ReceivedPlayer`에서 `GameActorReady` 이벤트를 보내고, `UControllerComponent`에 `ReceivedPlayer`/`PlayerTick` 전달
- `ACommonPlayerController` (CommonGame 플러그인)
  - Pawn/PlayerState가 바뀌면 `UCommonLocalPlayer`의 델리게이트(`OnPlayerPawnSet`, `OnPlayerStateSet` 등)를 broadcast
  - UI 같은 로컬 플레이어 쪽 시스템이 "내 Pawn 바뀜"을 이벤트로 받을 수 있음
- 엔진 `APlayerController`는 안 건드리고 관심사를 계층별로 붙이는 구조. GameMode, Character 등도 같은 패턴 (`AModularGameModeBase`, `AModularCharacter`...)

<br>

### 엔진 플러그인 vs 라이라 플러그인
| 플러그인 | 소속 | 역할 |
|---|---|---|
| ModularGameplay | 엔진 | `UGameFrameworkComponentManager` 본체 |
| ModularGameplayActors | 라이라 | 위 기능에 필요한 등록 코드를 미리 넣어둔 베이스 액터 모음 |
| CommonUI | 엔진 | UMG 위에 얹는 멀티플랫폼 UI 프레임워크 |
| CommonGame, CommonUser, CommonLoadingScreen | 라이라 | CommonUI랑 온라인 기능을 게임 프레임워크에 연결 |

ModularGameplay: 코드 수정 없이 외부에서 액터에 기능을 끼워넣기 위한 인프라
- 런타임 컴포넌트 주입: "이 클래스 액터가 생기면 이 컴포넌트 붙여라"를 등록함 → GFP의 `AddComponents` 액션이 이걸 씀
- Extension 이벤트: `GameActorReady` 같은 이벤트 송수신
- Init State 시스템 (`IGameFrameworkInitStateInterface`): 컴포넌트들이 `Spawned → DataAvailable → DataInitialized → GameplayReady` 단계를 서로 맞춰가며 진행
  - 라이라의 `LyraPawnExtensionComponent`, `LyraHeroComponent`가 사용
  - 엔진 초기화 순서를 못 믿어서 만든 것 (특히 클라는 리플리케이션 도착 순서가 랜덤)
- `UPawnComponent`, `UControllerComponent`, `UGameStateComponent` 같은 베이스 클래스도 여기 있음

CommonUI: 포트나이트에서 나온 UI 프레임워크
- Activatable Widget + Stack: 메뉴를 push/pop, 활성화된 위젯만 입력 받음
- 입력 라우팅: 게임패드 포커스/내비게이션, 어떤 위젯이 입력을 먹을지 결정 
- CommonInput: 현재 입력 장치 감지해서 버튼 아이콘 자동 교체 (Xbox A ↔ PS ×)
- 라이라는 CommonGame에서 `PrimaryGameLayout`으로 Game/GameMenu/Menu/Modal 레이어 스택을 구성

<br>

### InitGame에서 한 틱 기다리는 이유
```c++
// Wait for the next frame to give time to initialize startup settings
GetWorld()->GetTimerManager().SetTimerForNextTick(this, &ThisClass::HandleMatchAssignmentIfNotExpectingOne);
```

- 서버 맵 로드는 한 함수 안에서 쭉 이어짐
```
LoadMap
 └ InitializeActorsForPlay
     ├ GameMode::InitGame
     ├ 레벨 액터들 초기화 (GameState 스폰 → InitGameState → 다른 액터들 PostInit ...)
     └ FWorldDelegates::OnWorldInitializedActors
 └ World::BeginPlay
     ├ UWorldSubsystem::OnWorldBeginPlay
     └ GameMode::StartPlay → 액터들 BeginPlay
── 여기까지 같은 프레임, 같은 콜스택 ──
다음 틱: HandleMatchAssignmentIfNotExpectingOne
```
- 쓸만해 보이는 훅(`InitGameState`, `OnWorldInitializedActors`, `OnWorldBeginPlay`, `StartPlay`)은 전부 이 콜스택 안에서 불림
- 훅이 불리는 순서는 로드 경로(일반 `LoadMap`, PIE, Seamless Travel)마다 미묘하게 다름.
- 안에서 익스피리언스 처리를 시작하면, 아직 초기화 안 된 액터가 남아있는 상태에서 이런 일들이 벌어질 수 있음
  - `SetCurrentExperience` → 에셋이 이미 메모리에 있으면 로드 완료 콜백이 동기로 바로 불림 → GameFeature 활성화, 컴포넌트 추가, 리스너 브로드캐스트로 이어짐
  - 데디 서버 경로 `TryDedicatedServerLogin` → 온라인 로그인 → `HostSession` = 맵 이동. 맵 로드 도중에 다음 맵 이동을 걸게 됨.
- "초기화가 전부 끝나고 콜스택도 다 풀린 뒤"를 보장하는 GameMode 훅은 없음.
- next tick = 재진입(reentrancy)을 끊고 실행 순서를 항상 하나로 고정하는 표준 기법 (Qt QueuedConnection, JS `setTimeout(0)`이랑 같은 역할)
- 단점: GameMode는 있는데 익스피리언스는 아직 안 정해진 어중간한 한 프레임이 생김 → 라이라는 곳곳에서 `IsExperienceLoaded()` 체크로 방어

<br>

### AsyncAction_ExperienceReady가 이미 로드됐어도 한 틱 늦추는 이유
- BP의 `Wait For Experience Ready` 노드. `AsyncAction_ExperienceReady.cpp`:
```c++
if (ExperienceComponent->IsExperienceLoaded())
{
    // The experience happened to be already loaded, but still delay a frame to
    // make sure people don't write stuff that relies on this always being true
    //@TODO: Maybe just inject a random 0-1s delay in the experience load itself?
    World->GetTimerManager().SetTimerForNextTick(... Step4_BroadcastReady);
}
else
{
    ExperienceComponent->CallOrRegister_OnExperienceLoaded(... Step3_HandleExperienceLoaded);
}
```
- 이미 로드가 끝났는데도 일부러 한 프레임 늦춤 → 콜백이 어떨 땐 동기, 어떨 땐 비동기로 오는 상황을 없애려고
- JS에서 "Don't release Zalgo"라고 부르는 원칙
- PIE에서 매번 즉시 호출되는 경우만 보고 짠 코드가 패키징 빌드/첫 실행에서 비동기 경로 타면 터짐

#### Zalgo 원칙
> 콜백을 받는 API는 **항상 동기 or 항상 비동기**로 호출해야 한다.
- 문제 예시
```js
function loadData(key, callback) {
  if (cache[key]) callback(cache[key]);   // 캐시 hit → 즉시(동기) 호출
  else fetch(key).then(callback);         // 캐시 miss → 나중에(비동기) 호출
}

let ready = false;
loadData("x", () => console.log(ready));
ready = true;
// 캐시 있으면 false, 없으면 true → 같은 코드가 상황 따라 다르게 동작
```
- 호출하는 쪽은 콜백이 "다음 줄보다 먼저 도는지 나중에 도는지" 알 수 없음
- 개발 환경에선 한쪽 경로만 타기 쉬워서 배포 후에 터짐
- 해결: 이미 결과가 있어도 일부러 미뤄서 항상 비동기로 맞춤 (`process.nextTick(() => callback(...))`)
  - JS Promise는 명세상 `.then`이 항상 비동기 → 이 원칙이 언어에 박혀있는 것

| JS | 라이라 |
|---|---|
| `loadData` | 익스피리언스 로드 대기 (`AsyncAction_ExperienceReady`) |
| 캐시 hit → 즉시 호출 | PIE 두 번째 실행처럼 에셋이 이미 메모리에 있음 |
| 캐시 miss → 나중에 호출 | 패키징 빌드, 첫 실행처럼 실제로 로딩함 |
| `process.nextTick` | `SetTimerForNextTick` |

- 근데 CallOrRegister_OnExperienceLoaded 자체는 Zalgo라서 조심해야 함.
- BP에서만 Zalgo 원칙을 적용하고 C++에선 관례로 허용해주는 모양
```c++
void ULyraExperienceManagerComponent::CallOrRegister_OnExperienceLoaded(FOnLyraExperienceLoaded::FDelegate&& Delegate)
{
    if (IsExperienceLoaded())
        Delegate.Execute(CurrentExperience);        // 이미 로드됨 → 그 자리에서 동기 호출
    else
        OnExperienceLoaded.Add(MoveTemp(Delegate)); // 아직 → 나중에 비동기 호출
}
```

<br>

### HandleMatchAssignmentIfNotExpectingOne 이름의 뜻
- **Match Assignment** = 매치메이킹 백엔드가 데디 서버한테 "너 이 플레이리스트/모드로 게임 열어"라고 배정해주는 것
- 실서비스라면 서버는 이 배정을 기다리고, 도착하면 콜백 `OnMatchAssignmentGiven(ExperienceId, Source)`가 불리는 구조 (그래서 이름이 "Given")
- `IfNotExpectingOne`의 One = a match assignment
  - "Handle match assignment, if (we are) not expecting one"
  - → 배정을 받을 예정이 아니라면, 로컬 정보(URL, 커맨드라인, 월드 세팅 등)로 직접 배정을 만들어서 처리한다
- 라이라엔 매치메이킹 경로가 빠져있어서 항상 "안 기다리는" 경우. Epic 내부(포트나이트 계열) 코드 구조의 흔적

<br>

### ExperienceId 결정 우선순위

| 순위 | 소스 | 언제 쓰나 |
|---|---|---|
| 1 | URL Options (`?Experience=`) | 실제 게임 플레이 경로. 프론트엔드에서 모드 고르면 `LyraUserFacingExperienceDefinition`이 travel URL에 넣어줌 |
| 2 | DeveloperSettings (PIE 전용) | 에디터에서 맵 안 바꾸고 다른 익스피리언스로 테스트 |
| 3 | 커맨드라인 `-Experience=` | Standalone/서버 실행, 자동화 테스트 |
| 4 | WorldSettings | 맵마다 지정된 기본 익스피리언스 |
| - | AssetManager 검증 | 찾은 ID가 실제 존재하는 에셋인지 확인, 없으면 무효화 |
| 5 | 데디 서버 | 아무것도 없고 + 데디 서버 + 기본 맵이면 → 로그인 후 세션 호스트 (URL 옵션 달고 다시 travel하므로 여기서 `return`) |
| 6 | `B_LyraDefaultExperience` | 최종 폴백 |

- 같은 GameMode 하나로 프론트엔드 진입, 에디터 테스트, 커맨드라인 실행, 맵 기본값, 데디 서버 부팅을 다 처리하려는 분기
- 실제 로드는 마지막에 `SetCurrentExperience`로 한 번만

<br>

`ExperienceId = FPrimaryAssetId();` 하면 `ExperienceId.IsValid()`는 `false`가 됨
```c++
bool IsValid() const { return PrimaryAssetType != NAME_None && PrimaryAssetName != NAME_None; }
// 기본 생성자는 둘 다 NAME_None으로 시작
```

<br>

### Experience 로드 (SetCurrentExperience → StartExperienceLoad)
- 익스피리언스는 데이터 에셋이 아니라 `ULyraExperienceDefinition`을 상속한 BP 클래스
- `SetCurrentExperience`에서 `TryLoad()` → `UClass` → `GetDefault<>()`로 CDO를 꺼내서 `CurrentExperience`에 넣음
  - 이유: BP 에셋은 CDO로 데이터를 저장 → [GetPrimaryAssetId 참고](에셋%20로딩.md#getprimaryassetid의-정체)
- `StartExperienceLoad`에서 `CurrentExperience->GetPrimaryAssetId()`를 다시 넘기는 건 CDO를 또 로드하려는 게 아니라 번들 로드용 ID가 필요해서
  - `TryLoad`는 강참조만 로드함. GameFeatureAction들의 약참조는 `AssetBundles` 메타로 번들에 묶여있음 → [에셋 로딩](에셋%20로딩.md#강참조만-로드-vs-번들-로드)
  - `ActionSets`도 `TObjectPtr`라 객체는 이미 있지만 안쪽 약참조 때문에 같이 넘김

<br>

왜 TryLoad랑 번들 로드를 나눴나?
- 서버와 클라가 Experience 객체를 얻는 경로가 다름
  - 서버: `SetCurrentExperience`에서 `TryLoad`
  - 클라: `CurrentExperience`가 리플리케이트되면서 엔진이 로드해줌 → `OnRep_CurrentExperience`
- 번들 로드는 양쪽 다 필요해서 공통 함수 `StartExperienceLoad`로 뺀 것

<br>

### 네이티브 게임플레이 태그 정의
C++에서 쓸 태그는 엔진에 네이티브 태그로 등록해야 함 (`FGameplayTag` 변수만 선언하면 등록은 안 됨)

```c++
// .h
UE_DECLARE_GAMEPLAY_TAG_EXTERN(InitState_Spawned);
// .cpp
UE_DEFINE_GAMEPLAY_TAG_COMMENT(InitState_Spawned, "InitState.Spawned", "설명");
```
- `FNativeGameplayTag` 전역 객체가 만들어지고, 등록 타이밍을 알아서 맞춰줌
- 게임피처처럼 나중에 로드되는 모듈에서도 사용 가능
- `FGameplayTag`로 암시적 변환됨

예전 방식: 싱글톤 구조체에 `FGameplayTag` 멤버를 두고 `UGameplayTagsManager::Get().AddNativeGameplayTag()`로 직접 등록
- 엔진이 네이티브 태그 등록을 마감(`bDoneAddingNativeTags`)하기 전에 불러야 함 → 늦으면 ensure + 빈 태그
- 그래서 `AssetManager::StartInitialLoading()`처럼 아주 초반에 호출 (`Super` 호출 전에)

<br>

### UGameFrameworkComponentManager
- 게임인스턴스의 서브시스템
- 하는 일
  1. **Extension Handler**: 게임피처 액션이 액터에 컴포넌트를 붙이고 떼는 것 등을 관리
  2. **Initialization States**: 컴포넌트들의 초기화 단계를 관리

<br>

### InitState 시스템
컴포넌트의 초기화 단계(순서)를 게임플레이 태그로 관리함

| 순서 | 태그 | 의미 |
|---|---|---|
| 1 | `InitState.Spawned` | 스폰됨, 확장 가능 |
| 2 | `InitState.DataAvailable` | 필요한 데이터 로드/복제 완료 |
| 3 | `InitState.DataInitialized` | 데이터로 초기화 완료 (아직 게임플레이 전) |
| 4 | `InitState.GameplayReady` | 게임플레이 준비 완료 |

단계로 쓸 태그(네이티브 태그로 정의해 둔 것)를 `UGameFrameworkComponentManager`에 등록함
- 게임인스턴스를 상속받아서 `Init()`에서 `RegisterInitState` 호출
- 세 번째 인자가 앞 단계 → 이걸로 단계 순서(체인)가 정해짐

```c++
void UHakGameInstance::Init()
{
	Super::Init();

	UGameFrameworkComponentManager* ComponentManager = GetSubsystem<UGameFrameworkComponentManager>(this);
	if (ensure(ComponentManager))
	{
		ComponentManager->RegisterInitState(InitState_Spawned,         false, FGameplayTag());
		ComponentManager->RegisterInitState(InitState_DataAvailable,   false, InitState_Spawned);
		ComponentManager->RegisterInitState(InitState_DataInitialized, false, InitState_DataAvailable);
		ComponentManager->RegisterInitState(InitState_GameplayReady,   false, InitState_DataInitialized);
	}
}
```

컴포넌트는 `IGameFrameworkInitStateInterface`를 상속해서 이 시스템에 참여함
- 같은 액터의 컴포넌트끼리 서로의 단계를 기다리며 순서를 맞춤 (예: HeroComponent는 PawnExtensionComponent가 DataInitialized가 될 때까지 대기)

<br>

**오버라이드하는 함수**
| 함수 | 언제 | 하는 일 |
|---|---|---|
| `GetFeatureName()` | 매니저가 이 컴포넌트를 구분할 때 | feature 이름 반환 (라이라는 `NAME_ActorFeatureName` static 상수) |
| `CanChangeInitState(Manager, Cur, Desired)` | 다음 단계로 가려 할 때 | 조건 검사만. bool 반환 |
| `HandleChangeInitState(Manager, Cur, Desired)` | 단계가 바뀔 때 | 실제 초기화 (입력 바인딩, ASC 초기화, 카메라 등) |
| `OnActorInitStateChanged(Params)` | 같은 액터의 다른 feature 단계가 바뀌었을 때 | 기다리던 게 됐으면 `CheckDefaultInitialization()` 재호출 |
| `CheckDefaultInitialization()` | 뭔가 바뀌었을 수 있을 때마다 | 체인 넘겨서 `ContinueInitStateChain()`으로 되는 데까지 진행 |


<br>

#### 체인: 스케줄러가 아니라 재시도 루프
```c++
// ContinueInitStateChain (엔진 GameFrameworkInitStateInterface.cpp)
while (ChainIndex < Chain.Num() - 1) {
    if (CurrentState == Chain[ChainIndex] && CanChangeInitState(Manager, CurrentState, Chain[ChainIndex+1])) {
        HandleChangeInitState(...);
        Manager->ChangeFeatureInitState(...);                 // 상태 저장 + 델리게이트 발사
        CurrentState = Manager->GetInitStateForFeature(...);  // 다시 읽음
    }
    ChainIndex++;
}
```
- 매니저는 상태 저장 + 알림만. 스케줄링은 없음
- 그냥 뭔가 바뀌었을 수 있으면 일단 `CheckDefaultInitialization()`을 부르는 구조
- "A 다음에 B"(edge-triggered)가 아니라 "이벤트 올 때마다 현재 상태 보고 갈 수 있는 데까지"(level-triggered). k8s reconcile 루프랑 같은 발상
- 이렇게 한 이유: 순서를 미리 짤 수가 없음
  - 클라는 PawnData / PlayerState / Controller 복제 순서, 입력 셋업 시점이 제각각
  - GFP가 컴포넌트를 언제 붙일지, 뭘 붙일지 컴파일 타임에 모름
  - `CanChangeInitState`가 포인터 몇 개 보는 싸고 멱등적인 검사라 막 불러도 됨

**PawnExtension의 `CheckDefaultInitializationForImplementers`**
- 자기 진행 전에 같은 액터의 다른 feature들 `CheckDefaultInitialization()`을 싹 다 불러줌
- 이유: 외부 이벤트(`PossessedBy`, `OnRep_PlayerState`, `SetupPlayerInputComponent`)는 `ALyraCharacter`가 PawnExtension한테만 넘겨줌. 근데 Hero의 조건도 같은 이벤트에 달려있음 → 마스터가 깨워주는 것
```
PawnExt::Check
 └ ForImplementers → Hero::Check
    └ Hero: Spawned→DataAvailable → ChangeFeatureInitState (델리게이트 즉시 실행)
       ├ PawnExt::OnActorInitStateChanged → PawnExt::Check   ← 재진입
       │  ├ ForImplementers → Hero::Check                    ← Hero도 재진입 (헛방)
       │  └ PawnExt: DataAvailable→DataInitialized (알림은 큐에 쌓임)
       └ (Hero 알림 처리 끝) 큐에 쌓인 PawnExt DataInitialized 알림 처리
          └ Hero::OnActorInitStateChanged → Hero::Check → DataInitialized → GameplayReady
    └ 바깥 Hero 루프 복귀: 상태 다시 읽으니 이미 진행돼 있음 → no-op
```
- 그래도 호출은 중복돼도 Handle(실제 작업)은 중복 안 됨
  1. ExcludedFeature: `ForImplementers`가 자기 자신은 안 부름 (직접 자기 재귀만 막음)
  2. PawnExt `OnActorInitStateChanged`가 자기 feature 알림은 무시
  3. `ChangeFeatureInitState` 후 상태를 다시 읽음 → 중첩 호출이 이미 진행시켰으면 바깥 루프는 조건에 안 걸림. 실질적인 중복 방지는 이거
  4. `StateChangeQueue`: 델리게이트 처리 중 생긴 알림은 큐에 넣어서 평탄화 → 알림 재귀가 깊어지지 않음

<br>

#### 순서 보장 없는 의존성 푸는 방법들

| 방식 | 의존 관계를 아는 쪽 | 트리거 |
|---|---|---|
| 콜백 체인 | 각 소비자가 특정 이벤트 구독 | edge |
| await / 코루틴 | 콜백이랑 같음, 문법만 직선으로 편 것 | edge |
| 선언적 의존성 그래프 / 리액티브 (Make, 태스크 그래프, `combineLatest`) | 중앙 관리자 | 관리자가 입력 변화 추적 |
| 재조정 (라이라) | 아무도 모름. 조건이 `CanChangeInitState` 안에 숨어있음 | "뭔가 바뀜 → 전부 다시 확인" |

- 라이라가 재조정을 고른 이유
  - 조건 상당수가 엔진 바깥 상태 (PlayerState 복제됐나, Controller랑 짝 맞나, InputComponent 있나) → 통일된 이벤트 소스가 없어서 그래프 노드로 못 만듦
  - await는 취소 문제가 큼. 기다리는 도중에 폰이 죽거나 빙의가 풀리면 걸린 대기를 다 정리해야 함
  - GFP로 컴포넌트가 동적으로 붙음
- 정리: 의존 관계를 명시할 수 없는 문제를, 도구가 부족한 환경에서, 최소한의 개념(멱등 검사 + 재시도)으로 튼튼하게 푼 설계. 대가는 추적이 어렵다는 것

<br>

- initState는 매번 확인하면서 대기하다가 자동으로 넘어가는 방식이 아님
- 외부에서 적절한 시점에 다음 state로 넘어가도록 체인을 호출해줘야 함
- 이걸 위해서 `ALyraCharacter::SetupPlayerInputComponent`, `ALyraGameMode::SpawnDefaultPawnAtTransform_Implementation` 등을 오버라이드 해서 `ULyraPawnExtensionComponent`에게 상태가 바뀌었음을 전달해줌.
- `ULyraPawnExtensionComponent`는 initState에 참여하는 컴포넌트 중에 마스터 역할을 함. 이 컴포넌트한테 상태 변화를 공지하면 나머지 컴포넌트도 전부 깨어나서 체인을 돌림.

<br>

### 카메라

- 스프링암 없이 카메라 모드가 뷰(위치, 회전, FOV)를 직접 계산함
- 모드가 바뀌면 스택에 쌓아두고, 섞으면서 부드럽게 전환함

| 클래스 | 역할 |
|---|---|
| `PlayerCameraManager` | 컨트롤러마다 하나. 누구를 볼지(ViewTarget) 관리하고 최종 시점을 저장 |
| `LyraCameraComponent` | 캐릭터마다 하나. 모드 스택을 갖고 있고, 계산된 뷰를 반영 |
| `LyraCameraMode` | 뷰를 계산하는 방식 하나 (3인칭, 조준, 사망 등) |
| `LyraCameraModeStack` | 전환 중인 모드들을 섞어서 뷰 하나로 만듦 |

#### 모드 스택과 웨이트

- 목표 모드는 항상 1개. 스택에 여러 개가 있는 건 이전 모드의 블렌드가 아직 안 끝났기 때문
- `BlendWeight`는 화면 비율이 아니라 레이어의 불투명도.
  - `[조준 0.6, 3인칭 1.0]` = 3인칭을 깔고 그 위에 조준을 60%로 덮음 → 화면은 조준 60%, 3인칭 40%
  - 스택의 앞에서부터 계산을 해나가면 웨이트가 알아서 합이 1이 됨
  - 시간이 흘러 특정 레이어의 웨이트가 1에 도달하면, 그 뒤의 레이어는 보이지 않기 때문에 지우면 됨. (자연스럽게 에이징됨)
- 불투명도로 저장하면 각 모드가 자기 진행도만 올리면 됨. 합이 1인 방식은 하나가 바뀔 때마다 나머지도 고쳐야 함

#### 콜스택

```
UWorld::Tick                                  // 액터 틱이 끝난 뒤
└─ PlayerController::UpdateCameraManager
   └─ PlayerCameraManager::UpdateViewTarget   // 중간 단계 생략
      └─ AActor::CalcCamera                   // ViewTarget(보통 폰)
         └─ LyraCameraComponent::GetCameraView
            ├─ ① UpdateCameraModes            // 모드 결정
            │  ├─ HeroComponent::DetermineCameraMode
            │  └─ CameraModeStack::PushCameraMode
            ├─ ② CameraModeStack::EvaluateStack
            │  ├─ UpdateStack                 // 모드별 계산
            │  │  └─ CameraMode::UpdateCameraMode
            │  │     ├─ UpdateView
            │  │     └─ UpdateBlending
            │  └─ BlendStack                  // 하나로 합침
            │     └─ CameraModeView::Blend
            └─ ③ 결과 반영
```

**① 모드 결정**
- `DetermineCameraMode`: 어빌리티가 지정한 모드가 우선이고, 없으면 `PawnData`의 기본 모드를 씀. 카메라 컴포넌트가 델리게이트로 호출
- `PushCameraMode`: 항상 스택 맨 위(0번)에 넣음. 이미 스택에 있었으면 기존 기여도를 시작 웨이트로 써서 화면이 튀지 않음
  - 예: `[조준 0.6, 3인칭 1.0]`에서 조준을 풀면 3인칭의 기여도는 (1-0.6)×1.0 = 0.4 → `[3인칭 0.4, 조준 1.0]` (스택의 맨 아래는 항상 1로 설정해줌)
- 모드 인스턴스는 클래스당 하나만 만들어서 재사용함 (`CameraModeInstances`)

**② 스택 계산**
- `UpdateStack`: 위에서부터 업데이트하다가 웨이트가 1인 모드를 만나면 그 아래 모드들을 제거
- `UpdateView`: 타겟 액터를 기준으로 뷰를 계산. virtual이라 모드마다 다름 (3인칭: 오프셋 커브, 앉기 보정, 벽 뚫림 방지)
- `UpdateBlending`: 시간에 따라 `BlendAlpha`를 올리고, 블렌드 함수를 적용해서 `BlendWeight`를 계산
- `BlendStack`: 맨 아래 모드의 뷰에서 시작해 위로 올라가며 각 모드를 웨이트만큼 섞음. 실제 선형 보간은 `Blend`에서 함

**③ 결과 반영**
- PC의 `ControlRotation`, 카메라 컴포넌트 자신의 트랜스폼/FOV, 반환용 `DesiredView`
- `ControlRotation`에 다시 쓰는 이유: 모드가 회전을 고정하거나 Pitch를 제한하면 화면과 `ControlRotation`이 어긋나서, 이동 방향이나 다음 마우스 입력이 틀어짐

<br>

### GameFeatureData
- GFP가 켜질 때 뭘 할지 적어두는 에셋. GFP마다 하나씩 있음
- 클래스는 엔진의 `UGameFeatureData`이고 `UPrimaryDataAsset`을 상속함

| 프로퍼티 | 의미 | 예시 |
|---|---|---|
| `Actions` | 상태가 바뀔 때 실행할 액션 목록 | ShooterCore: 컴포넌트 추가, 입력 매핑 추가 |
| `PrimaryAssetTypesToScan` | AssetManager가 이 플러그인에서 찾을 에셋 종류 | ShooterExplorer: `LyraExperienceDefinition`, `LyraExperienceActionSet` |

<br>

### GFP와 익스피리언스가 나뉘어 있는 이유
- GFP = 코드와 에셋을 담은 기능 묶음 (부품)
- 익스피리언스 = 어떤 부품을 켜고 어떤 폰으로 플레이할지 적은 조합표 (레시피)
- 둘은 다대다 관계. 익스피리언스 하나가 GFP를 여러 개 켤 수 있고(`GameFeaturesToEnable` 배열), GFP 하나를 여러 익스피리언스가 쓸 수도 있음

| 익스피리언스 | 켜는 GFP | 폰 데이터 |
|---|---|---|
| `B_ShooterGame_Elimination` (섬멸전) | ShooterCore | `HeroData_ShooterGame` |
| `B_LyraShooterGame_ControlPoints` (거점전) | ShooterCore | `HeroData_ShooterGame` |
| `B_TestInventoryExperience` | ShooterCore | `HeroData_Explorer` |
| `B_TopDownArenaExperience` | TopDownArena | `HeroData_Arena` |

- GFP 없이 익스피리언스만 쓰는 경우도 있음 (메인 메뉴 `B_LyraFrontEnd_Experience`)

**액션을 넣는 위치**

셋 다 `UGameFeatureAction` 배열을 갖고 있지만 서로 상속 관계는 아님

| 위치 | 적용 범위 | 액션을 실행하는 쪽 |
|---|---|---|
| `UGameFeatureData` | 이 GFP를 쓰는 모든 모드 | `UGameFeaturesSubsystem` (엔진) |
| `ULyraExperienceActionSet` | 이 액션셋을 넣은 모드들 | `ULyraExperienceManagerComponent` |
| `ULyraExperienceDefinition` | 이 모드에서만 | `ULyraExperienceManagerComponent` |

- 실행 순서: GFP 활성화 (`GameFeatureData`의 액션) → 익스피리언스의 액션 → 액션셋의 액션

<br>

### GameFeatureAction
- "켜질 때 이걸 해라"를 담은 객체. 엔진의 GameFeatures 플러그인이 `UGameFeatureAction`으로 제공하고, 상속해서 만듦
- 원래는 GFP의 `GameFeatureData`에 넣어두면 엔진이 실행해주는 것
- 라이라는 이걸 모드별 설정에도 쓰고 싶어서 익스피리언스와 액션셋에도 액션 배열을 둠
  - 엔진은 익스피리언스를 모르니까 `OnExperienceFullLoadCompleted`에서 직접 `Registering → Loading → Activating`을 연달아 호출함
  - 엔진과 같은 액션을 두 번 부르는 게 아니라 서로 다른 목록을 부르는 것
- 전부 `GameFeatureData`에 넣지 않는 이유: 같은 GFP를 쓰는 모드 전체에 적용돼버림 (거점전 전용 위젯을 ShooterCore에 넣으면 섬멸전에도 뜸)

**전체 흐름**
```
StartExperienceLoad                      번들 로드
 └ OnExperienceLoadComplete              GFP 로드/활성화 → 엔진이 GameFeatureData의 액션 실행
    └ OnExperienceFullLoadCompleted      익스피리언스, 액션셋의 액션 실행
       └ OnGameFeatureActivating         (WorldActionBase) 적용할 월드 찾기
          └ AddToWorld                   (각 액션) "폰이 준비되면 알려줘" 등록
             └ HandlePawnExtension       폰이 준비되면 실제로 적용
```
- 마지막 두 단계는 입력 액션(`AddInputBinding`) 기준
- 액션이 켜지는 시점에 폰이 아직 없을 수 있어서 `GameFrameworkComponentManager`에 등록만 해둠

**Context**
- `OnGameFeatureActivating` / `OnGameFeatureDeactivating`에 딸려 오는 인자

| 타입 | 내용 |
|---|---|
| `FGameFeatureStateChangeContext` (부모) | 어느 월드에 적용할지 (`WorldContextHandle`). 비어있으면 전부 |
| `FGameFeatureActivatingContext` | 추가 멤버 없음. 나중에 확장하려고 나눠둔 것 |
| `FGameFeatureDeactivatingContext` | 비동기 종료 대기 기능 |

- 엔진은 월드를 지정하지 않고 넘기고, 라이라는 익스피리언스가 속한 월드를 지정해서 넘김

**WorldActionBase**
- 액션은 월드를 인자로 받지 않고, 게임 시작 전에 켜질 수도 있음. 그래서 월드에 뭔가 하려면 두 경우를 다 처리해야 함
  1. 이미 있는 월드: 순회하면서 바로 `AddToWorld`
  2. 나중에 시작될 게임 인스턴스: `OnStartGameInstance`에 등록해두고 그때 `AddToWorld`
- 이 공통 코드를 부모에 두고 자식은 `AddToWorld`만 구현하게 한 것 (템플릿 메서드 패턴)

**입력 관련 액션**

| 액션 | 하는 일 | 추가하는 에셋 | 저장되는 곳 |
|---|---|---|---|
| `AddInputContextMapping` | 키 → InputAction | IMC | 서브시스템 (`LocalPlayer`) |
| `AddInputBinding` | InputAction → 태그 | `LyraInputConfig` | 폰의 `InputComponent` |
| `AddAbilities` | 태그 → 어빌리티 | `AbilitySet` | `ASC` |

- 액션 하나가 한 단계만 담당함
- `AddInputConfig`는 5.3부터 deprecated. `AddInputContextMapping`으로 대체

<br>

### 익스피리언스가 URL로 전달되는 과정

URL은 `UserFacingExperienceDefinition::CreateHostingRequest()` -> `CommonSession_HostSessionRequest::ConstructTravelURL()` 를 통해 만들어짐

`GetWorld()->ServerTravel(Request->ConstructTravelURL())` 식으로 호출되는데, `ServerTravel`을 하면 맵이 로드되면서 새로운 게임모드가 만들어지고 `GameMode::InitGame()` 이 호출됨. 이때 `GameMode`의 `OptionsString`이 설정됨

`GameMode::HandleMatchAssignmentIfNotExpectingOne()`에서 `OptionsString`(URL 뒷부분) 을 가지고 로드할 익스피리언스를 정함.

<br>

### ModularGameplayActors가 별도의 플러그인으로 있는 이유
| 플러그인 | 제공하는 것 |
|---|---|
| ModularGameplay (엔진) | 컴포넌트를 붙여주는 매니저, 액터 종류별 컴포넌트 베이스 클래스 |
| ModularGameplayActors (라이라) | 그 컴포넌트를 받을 액터 베이스 클래스 |

- 액터가 직접 매니저에 등록해야 컴포넌트를 받을 수 있는데, 엔진 기본 액터는 등록을 안 함. 등록 코드를 넣은 베이스 액터를 라이라가 만든 것
- 보일러플레이트를 처리하는 얇은 레이어라 플러그인으로 만든 것 같음

**Modular 액터가 하는 일**
- 공통 (GameMode 제외): 매니저에 등록/해제, `GameActorReady` 이벤트 전송
- PC, PS, GS는 추가로 자기가 받은 훅 일부를 같은 계열 컴포넌트에 전달. 매니저와는 무관하고, 자기 컴포넌트를 순회하면서 직접 부름

| 액터 | 전달하는 훅 |
|---|---|
| `AModularPlayerController` | `ReceivedPlayer`, `PlayerTick` |
| `AModularPlayerState` | `Reset`, `CopyProperties` |
| `AModularGameState` | `HandleMatchHasStarted` (`ALyraGameState`의 부모인 `AModularGameStateBase`는 전달 안 함) |

**컴포넌트 베이스 클래스** (`UControllerComponent`, `UPlayerStateComponent` 등)
- 주인 액터의 종류를 가정하고 만든 `UActorComponent`. 덕분에 공통으로 제공할 수 있는 게 생김
  - 편의 함수: `GetPawn<T>()`, `IsLocalController()` 등
  - 훅을 받을 빈 가상 함수: `ReceivedPlayer()` 등
- 가정일 뿐 강제는 아님. 어디에 붙을지는 `AddComponentRequest`에 넘기는 액터 클래스가 정함

