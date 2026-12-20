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

### 할리우드 원칙
_연락하지 마세요. 제가 먼저 연락드릴게요_

<br>

- 레거시에서는 WorldSettings가 GameMode를 들고 있음 (레벨마다 게임 모드를 다르게 설정하기 위함)
- Lyra에서는 프로젝트 세팅으로 Default GameMode를 넣어버림 (익스피리언스 쓰니까)
- GameMode가 GameState, PlayerState, HUD, DefaultPawn 등을 물고 있음
- 다른 레벨들을 관장하는 중심 레벨을 퍼시스턴트 레벨, P레벨이라고 부름 

<br>

- GameMode::InitGame에서 뭔가 세팅을 한다고 함
- 이때는 엄청 초반이라 준비가 안돼있어서 아래처럼 타이머를 써서 다음 틱에 실제 처리 함수를 부름
```c++
GetWorld()->GetTimerManager().SetTimerForNextTick(this, &ThisClass::HandleMatchAssignmentIfNotExpectingOne);
```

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

- 라이라 플러그인들은 "떼어다 다른 프로젝트에 복붙해서 써라" 용도의 샘플 플러그인

**ModularGameplay**: 코드 수정 없이 외부에서 액터에 기능을 끼워넣기 위한 인프라
- 런타임 컴포넌트 주입: "이 클래스 액터가 생기면 이 컴포넌트 붙여라"를 등록함 → GFP의 `AddComponents` 액션이 이걸 씀
- Extension 이벤트: `GameActorReady` 같은 이벤트 송수신
- Init State 시스템 (`IGameFrameworkInitStateInterface`): 컴포넌트들이 `Spawned → DataAvailable → DataInitialized → GameplayReady` 단계를 서로 맞춰가며 진행
  - 라이라의 `LyraPawnExtensionComponent`, `LyraHeroComponent`가 사용
  - 엔진 초기화 순서를 못 믿어서 만든 것 (특히 클라는 리플리케이션 도착 순서가 랜덤)
- `UPawnComponent`, `UControllerComponent`, `UGameStateComponent` 같은 베이스 클래스도 여기 있음

**CommonUI**: 포트나이트에서 나온 UI 프레임워크
- Activatable Widget + Stack: 메뉴를 push/pop, 활성화된 위젯만 입력 받음
- 입력 라우팅: 게임패드 포커스/내비게이션, 어떤 위젯이 입력을 먹을지 결정 (UMG만 쓰면 제일 고통스러운 부분)
- CommonInput: 현재 입력 장치 감지해서 버튼 아이콘 자동 교체 (Xbox A ↔ PS ×)
- 라이라는 CommonGame에서 `PrimaryGameLayout`으로 Game/GameMenu/Menu/Modal 레이어 스택을 구성

<br>

### InitGame에서 한 틱 기다리는 이유
- `InitGame` 시점엔 **GameState가 아직 없음**. 엔진 `UWorld::InitializeActorsForPlay` 순서:
```
AuthorityGameMode->InitGame(...)          ← 여기서 GameState == nullptr
Level->RouteActorInitialize(...)
  └ GameMode::PreInitializeComponents()
      └ GameState = SpawnActor<AGameStateBase>(...)
```
- 그런데 나중에 부르는 `OnMatchAssignmentGiven`이 `GameState->FindComponentByClass<ULyraExperienceManagerComponent>()`를 씀 → 바로 부르면 크래시
- 한 틱은 "충분한 시간"이 아니라 **순서 보장**이 목적. 다음 틱이면 `LoadMap` 안의 동기 작업(액터 초기화, BeginPlay, StartPlay)이 전부 끝나 있음
  - 비동기 작업(에셋 로딩, 로그인)은 보장 안 되지만, 이 코드가 거기에 의존하진 않음 (익스피리언스 로딩 자체가 비동기라 콜백으로 처리)

**그럼 InitGameState 같은 훅에서 하면 되지 않나?**
- 훅은 있음. 라이라도 `InitGameState()`에서 `OnExperienceLoaded` 콜백 등록은 이미 하고 있음
- 근데 익스피리언스 로드가 **동기로 끝나버릴 수 있음**
  - `LyraExperienceManagerComponent`: 에셋이 이미 메모리에 있으면 (PIE 두 번째 실행 등) 완료 델리게이트를 즉시 호출
  - GFP가 0개면 `OnExperienceFullLoadCompleted`까지 그 자리에서 실행 → 플레이어 스폰, 컴포넌트 추가 등이 줄줄이 일어남
  - `InitGameState`는 `RouteActorInitialize` 도중이라 다른 액터들은 초기화 중, BeginPlay도 아직 → 순서 꼬임
- `StartPlay` 등에서 해도 대부분 동작은 할 듯. next tick을 고른 건 방어적인 선택

**공식이 한 틱 타이머 쓰는 게 이상한데? 훅 설계가 잘못된 거 아님?**
- 언리얼 GameFramework 초기화 순서는 레거시라 꼬여있는건 맞음. 
- 다만 GameMode 쪽엔 훅이 있음 (`StartPlay`, `FWorldDelegates::OnWorldInitializedActors`, `UWorldSubsystem::OnWorldBeginPlay`) → 훅이 없어서 쓴 땜질이 아니라 의도적인 선택
- 의도가 대놓고 적힌 코드 (`AsyncAction_ExperienceReady.cpp`):
```c++
// The experience happened to be already loaded, but still delay a frame to
// make sure people don't write stuff that relies on this always being true
//@TODO: Maybe just inject a random 0-1s delay in the experience load itself?
```
- 이미 로드가 끝났는데도 일부러 한 프레임 늦춤 → **콜백이 어떨 땐 동기, 어떨 땐 비동기로 오는 상황을 없애려고**
  - JS에서 "Don't release Zalgo"라고 부르는 원칙
  - PIE에서 매번 즉시 호출되는 경우만 보고 짠 코드가 패키징 빌드/첫 실행에서 비동기 경로 타면 터짐

#### Zalgo 원칙
> 콜백을 받는 API는 **항상 동기 or 항상 비동기**로 호출해야 함. 섞으면 안 됨

- npm 만든 Isaac Z. Schlueter의 2013년 글 *"Designing APIs for Asynchrony"*에서 "Don't release Zalgo"라고 하면서 퍼짐
  - Zalgo = 글자 깨져서 번지는 기괴한 텍스트 밈 → "통제 불가능한 혼돈"이라는 뜻. 공식 용어는 아니고 JS/Node 커뮤니티 별명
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
- 해결: 이미 결과가 있어도 일부러 미뤄서 **항상 비동기**로 맞춤 (`process.nextTick(() => callback(...))`)
  - JS Promise는 명세상 `.then`이 항상 비동기 → 이 원칙이 언어에 박혀있는 것

| JS | 라이라 |
|---|---|
| `loadData` | 익스피리언스 로드 대기 (`AsyncAction_ExperienceReady`) |
| 캐시 hit → 즉시 호출 | PIE 두 번째 실행처럼 에셋이 이미 메모리에 있음 |
| 캐시 miss → 나중에 호출 | 패키징 빌드, 첫 실행처럼 실제로 로딩함 |
| `process.nextTick` | `SetTimerForNextTick` |

- 그래서 Epic 주석이 "make sure people don't write stuff that relies on this always being true"
- TODO의 "0~1초 랜덤 딜레이 넣을까" 고민도 같은 맥락: 타이밍에 기대는 코드를 일부러 깨뜨려서 빨리 드러나게 하려는 것
- next tick = **재진입(reentrancy)을 끊고 실행 순서를 항상 하나로 고정**하는 표준 기법 (Qt QueuedConnection, JS `setTimeout(0)`이랑 같은 역할)
- 단점
  - "다음 틱에 실행됨"이 암묵적. 같은 틱에 다른 next tick 타이머가 있으면 그 둘 사이 순서는 보장 안 됨
  - GameMode는 있는데 익스피리언스는 아직 안 정해진 어중간한 한 프레임이 생김 → 라이라는 곳곳에서 `IsExperienceLoaded()` 체크로 방어 (`HandleStartingNewPlayer`, `GetPawnDataForController` 등)
- 라이라 안에서도 next tick을 꽤 씀: `RequestPlayerRestartNextFrame`, `LyraCharacter::OnDeathFinished` → `DestroyDueToDeath` 등

<br>

### HandleMatchAssignmentIfNotExpectingOne 이름의 뜻
- **Match Assignment** = 매치메이킹 백엔드가 데디 서버한테 "너 이 플레이리스트/모드로 게임 열어"라고 배정해주는 것
- 실서비스라면 서버는 이 배정을 기다리고, 도착하면 콜백 `OnMatchAssignmentGiven(ExperienceId, Source)`가 불리는 구조 (그래서 이름이 "Given")
- `IfNotExpectingOne`의 One = a match assignment
  - "Handle match assignment, if (we are) not expecting one"
  - → 배정을 받을 예정이 아니라면, 로컬 정보(URL, 커맨드라인, 월드 세팅 등)로 직접 배정을 만들어서 처리한다
- 라이라엔 매치메이킹 경로가 빠져있어서 항상 "안 기다리는" 경우. Epic 내부(포트나이트 계열) 코드 구조의 흔적
  - 우선순위 주석 맨 위에 `Matchmaking assignment (if present)`가 있는데 실제 코드는 없는 것도 같은 이유

<br>

### ExperienceId 결정 우선순위
- 여러 군데서 로드하는 게 아니라 **우선순위 체인**. 모든 블록이 `if (!ExperienceId.IsValid())`로 시작해서 처음 찾은 소스 하나만 채택됨
- 실제 로드는 마지막에 `SetCurrentExperience`로 **한 번만**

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
- 로그에 `Identified experience X (Source: Y)`가 찍혀서 어느 경로가 채택됐는지 확인 가능

<br>

`ExperienceId = FPrimaryAssetId();` 하면 `ExperienceId.IsValid()`는 `false`가 됨
```c++
bool IsValid() const { return PrimaryAssetType != NAME_None && PrimaryAssetName != NAME_None; }
// 기본 생성자는 둘 다 NAME_None으로 시작
```

<br>

### Experience 로드 (SetCurrentExperience → StartExperienceLoad)
- 익스피리언스는 데이터 에셋이 아니라 `ULyraExperienceDefinition`을 상속한 **BP 클래스** (`bHasBlueprintClasses=True`)
- `SetCurrentExperience`에서 `TryLoad()` → `UClass` → `GetDefault<>()`로 **CDO**를 꺼내서 `CurrentExperience`에 넣음
  - 이유: BP 클래스 에셋은 CDO가 에셋을 대표함 → [GetPrimaryAssetId 참고](에셋%20로딩.md#getprimaryassetid의-정체)
- `StartExperienceLoad`에서 `CurrentExperience->GetPrimaryAssetId()`를 다시 넘기는 건 CDO를 또 로드하려는 게 아니라 **번들 로드용 ID**가 필요해서
  - `TryLoad`는 강참조만 로드함. GameFeatureAction들(AddAbilities, AddWidget, AddInputContextMapping 등)의 약참조는 `AssetBundles` 메타로 번들에 묶여있음 → [에셋 로딩](에셋%20로딩.md#강참조만-로드-vs-번들-로드)
  - `ActionSets`도 `TObjectPtr`라 객체는 이미 있지만 안쪽 약참조 때문에 같이 넘김

<br>

왜 TryLoad랑 번들 로드를 나눴나?
- 서버와 클라가 Experience 객체를 얻는 경로가 다름
  - 서버: `SetCurrentExperience`에서 `TryLoad`
  - 클라: `CurrentExperience`가 리플리케이트되면서 엔진이 로드해줌 → `OnRep_CurrentExperience`
- 번들 로드는 양쪽 다 필요해서 공통 함수 `StartExperienceLoad`로 뺀 것

<br>

### 네이티브 게임플레이 태그 정의
C++에서 쓸 태그는 엔진에 **네이티브 태그로 등록**해야 함 (`FGameplayTag` 변수만 선언하면 이름표일 뿐, 등록은 안 됨)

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
- `RegisterInitStateFeature()`로 매니저에 등록
- `CanChangeInitState()`: 다음 단계로 넘어갈 조건 검사
- `HandleChangeInitState()`: 단계가 바뀔 때 실제 초기화 처리
- 같은 액터의 컴포넌트끼리 서로의 단계를 기다리며 순서를 맞춤 (예: HeroComponent는 PawnExtensionComponent가 DataInitialized가 될 때까지 대기)
