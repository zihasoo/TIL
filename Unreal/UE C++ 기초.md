# UE C++ 기초

## UObject
- 모든 언리얼 객체의 베이스 클래스
- `UCLASS()` 메크로를 붙여서 UObject 처리 시스템이 인식하도록 해야함.
- 메크로를 붙여주면 해당 오브젝트의 메타데이터 역할을 하는 `UCLASS` 객체가 생성되고, CDO를 하나 가지게 됨
- 이 `UCLASS` 객체를 통해 언리얼 에디터에서 클래스 정보를 조회할 수 있고, 런타임 cast를 빠르게 할 수 있음
- Intermediate 폴더에 `XX.gen.cpp`, `XX.generated.h` 파일로 생성됨
- `UR1Object* Obj1 = NewObject<UR1Object>();` 방식으로 생성 (`new`로 할당하면 안됨)
- `UPROPERTY()` 라는 메크로를 멤버 변수에 붙여서 리플렉션, 직렬화, GC등 제공되는 기능에 포함 가능
- `UPROPERTY()` 메크로의 지정자를 수정해 유니티처럼 에디터에서 변수 값을 편하게 지정 가능 (최소/최대값 설정 등)
- 언리얼 GC의 콜렉션 기준은 `UPROPERTY()` 메크로가 붙은 멤버 변수에 의한 참조임. 해당 메크로가 붙지 않은 일반 포인터로 참조하게 되면 GC 싸이클에 콜렉션됨
- 가비지 콜렉션 된다고 해서 해당 멤버 변수가 nullptr를 가리키지는 않음. 그냥 쓰레기 값을 가리키게 됨 (유니티도 똑같은데 유니티는 `==`을 오버로딩해서 해결함)
- `TWeakObjectPtr`로 이 문제를 어느 정도 해결 가능함

<br>

## UBlueprintGeneratedClass
- 블루프린트를 컴파일하면 나오는 `UClass`. C++ 클래스의 UClass는 UHT가, BP 클래스의 UClass는 BP 컴파일러가 만듦
- BP 에셋 하나에 객체가 두 개 들어 있음
  - `BP_Hero` (`UBlueprint`): 노드 그래프 같은 에디터용 원본. 쿠킹하면 빠짐
  - `BP_Hero_C` (`UBlueprintGeneratedClass`): 실제 런타임 클래스
  - 그래서 클래스를 경로로 로드할 때는 `_C`를 붙여야 함 ([에셋 로딩](에셋%20로딩.md) 참고)
- 안에 들어 있는 것
  - BP 변수: `FProperty`, BP 함수: 바이트코드가 담긴 `UFunction`
  - 이벤트 그래프: 거대한 함수 하나로 합쳐짐 (`ExecuteUbergraph_XX`)
  - 컴포넌트 패널: `SimpleConstructionScript`
  - 디테일 패널 기본값: 생성자 코드가 아니라 CDO에 저장됨

<br>

## CreateDefaultSubobject vs NewObject vs SpawnActor
UObject를 생성하는 방법. 디스크에서 에셋을 불러오는 건 [에셋 로딩](에셋%20로딩.md) 참고

| | `CreateDefaultSubobject` | `NewObject` | `SpawnActor` |
|---|---|---|---|
| 대상 | 서브오브젝트 (주로 컴포넌트) | 액터가 아닌 UObject, 런타임 컴포넌트 | 액터 |
| 쓰는 곳 | 생성자 안에서만 (밖에서 쓰면 assert) | 생성자 밖, 런타임 | 생성자 밖, 런타임 (`GetWorld()->SpawnActor<T>()`) |
| Outer | 자동으로 `this`, 이름 필수 | 직접 지정 (생략하면 TransientPackage → `GetWorld()` null) | 레벨 (기본 PersistentLevel, `OverrideLevel`로 변경) |
| 특징 | CDO에도 실제 객체로 존재, 기본값의 원본 역할. 스폰/로드 시 값을 복사해 옴 | 템플릿 없이 인스턴스 하나 | 월드에 등록되고 초기화 흐름(컴포넌트 등록, Construction Script, BeginPlay)을 탐 |
| 컴포넌트일 때 | 액터 등록 시 자동 등록 | `RegisterComponent()`, Attach 직접 | - |
| 제거 | 소유 액터 따라감 | 참조 끊기면 GC | `Destroy()` 명시적으로 |

- `CreateDefaultSubobject` 보충
  - 서브오브젝트의 기본값은 서브오브젝트 클래스가 아니라 소유 클래스(A)의 기본값 일부로 관리됨
  - 생성자에서 만든 서브오브젝트는 생성 직후 아키타입(액터의 CDO, BP면 BP CDO) 안의 같은 이름 서브오브젝트 값으로 초기화됨. BP에서 바꾼 컴포넌트 기본값이 이렇게 적용됨
  - 서브오브젝트는 인스턴스마다 따로 생성되고, 서브오브젝트가 참조하는 에셋은 공유됨
  - 자식 클래스에서 기본 서브오브젝트를 교체하려면 `FObjectInitializer`의 `SetDefaultSubobjectClass<T>(Name)` 사용 (`DoNotCreateDefaultSubobject`로 아예 생략도 가능)
- 생성자에서 `NewObject` 쓰면 안 됨 → 서브오브젝트로 인스턴싱되지 않아서 인스턴스끼리 공유되거나 저장/GC 문제 생김
- 액터를 `NewObject`로 만들면 안 됨 → 월드/레벨에 등록이 안 돼서 BeginPlay, Tick, 리플리케이션 등 아무것도 안 돌아감
- `SpawnActor` 보충
  - 옵션은 `FActorSpawnParameters`로 (Owner, Instigator, 이름, 충돌 시 처리 `SpawnCollisionHandlingOverride` 등)
  - BeginPlay 전에 값을 넣고 싶으면 `SpawnActorDeferred` → 값 세팅 → `FinishSpawning(Transform)`. Construction Script와 BeginPlay가 `FinishSpawning` 때 돌아감
  - 리플리케이트되는 액터는 서버에서 스폰해야 클라에 복제됨

<br>

## Outer
- 모든 UObject가 가지는 "소속" 포인터 (`GetOuter()`). 따라 올라가면 맨 위는 항상 `UPackage`
  - 예: 컴포넌트 → 액터 → ULevel → UWorld → UPackage
- 오브젝트 경로(`/Game/Maps/MyMap.MyMap:PersistentLevel.MyActor_0.Mesh`), 이름 고유성, 패키지 저장 범위가 Outer 기준으로 정해짐
- `GetWorld()`는 Outer를 타고 올라가서 World를 찾음 → `NewObject`에서 Outer 생략하면 TransientPackage 소속이라 `GetWorld()`가 null
- GC: 자식 → Outer 참조는 강참조지만, Outer가 자식을 살려주진 않음 (`UPROPERTY` 필요)
- 액터의 `Owner`(네트워크 소유권)와는 별개 개념

<br>

## 블루프린트 지정자

| 지정자 | 하는 일 | 주의 |
|---|---|---|
| `BlueprintCallable` | BP에서 호출하는 C++ 함수 (실행 핀 O) | 출력 있는 const 함수에 붙이면 자동으로 Pure가 됨 (`BlueprintPure=false`로 끔) |
| `BlueprintPure` | BP에서 호출하는 C++ 함수 (실행 핀 X). getter/계산용 | 인자는 있어도 됨. 반환값/out 파라미터가 없으면 컴파일 에러<br>캐싱 안 되고 연결된 곳마다 다시 실행됨 → 무거운 연산 X |
| `BlueprintImplementableEvent` | C++이 선언/호출, 구현은 BP만 | cpp에 본문 정의 X<br>BP가 구현 안 했으면 호출해도 아무 일 없음 |
| `BlueprintNativeEvent` | C++ 기본 구현 + BP에서 override 가능 | cpp에는 `Foo_Implementation`만 정의 (`Foo()` 본문은 UHT가 생성)<br>호출은 항상 `Foo()`로. `Foo`에는 virtual 불가<br>자식 C++ override는 `_Implementation`에, 인터페이스는 `Execute_Foo(Obj)`로 호출 |

- RPC(`Server`/`Client`/`NetMulticast`)도 같은 `_Implementation` 규칙

```cpp
UFUNCTION(BlueprintNativeEvent)
void OnDeath();                         // 정의 X (UHT가 생성)
virtual void OnDeath_Implementation();  // 이걸 cpp에 정의
```

<br>

## 문자열 타입

- Name: 해쉬값으로 빠른 비교 가능 (자주 바뀌는 값에는 사용 X)
- String: 기본적인 문자열
- Text: 다국어 지원 가능한 문자열

<br>

## 컨테이너

- `TArray`의 `Empty()`함수는 비어있는지 확인하는 함수가 아니라 clear처럼 내용물을 비우는 함수임. 비어있는지 확인하고 싶다면 `Num()`함수를 사용해 요소의 개수를 체크할 것

<br>

## 로그
- UE_LOG로 로깅 가능
- `UE_LOG(LogTemp, Warning, TEXT("Hello World"));`
- 로그 카테고리 / 로그 레벨 설정 가능
- 자체 로그 카테고리 정의 가능
- `UE_LOGFMT` 라는 최신 함수를 사용해 현대식 포메팅으로 로깅가능
