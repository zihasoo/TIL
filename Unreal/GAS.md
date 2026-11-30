# GAS

## AbilitySystemComponent (ASC)
- GAS 중앙 관리자
- 캐릭터에 하나씩 부착하여 사용

## IAbilitySystemInterface
- 액터가 GAS를 사용하게 하려면 해당 인터페이스를 구현하고 `GetAbilitySystemComponent()` 함수를 오버라이드 해야 함.
- 해당 함수는 단순히 ASC를 리턴하는 역할
- 플레이어의 경우에는 `PlayerState`에 실제 ASC를 넣어놓고, 캐릭터에는 참조를 넣어놨다가 위의 함수에서 리턴하도록 설계함
- PlayerState는 서버에서 클라로 주기적으로 배포되는 액터이고, 캐릭터가 소멸되고 리스폰될때도 살아있어서 주로 사용한다고 함

## Gameplay Attributes
- 캐릭터의 스탯
- 모든 속성은 `FGameplayAttributeData` 클래스를 사용해야 함
- BaseValue와 CurrentValue가 있음
- BaseValue는 기본값, CurrentValue는 현재 활성화된 모든 이펙트를 적용한 값
- 몇몇 매크로를 사용하면 getter와 setter를 자동 생성할 수 있음
- 모든 값은 float 고정임
- Owner Actor의 생성자에서 AttributeSet을 생성하면 ASC에 자동으로 등록된다고 함

`PostGameplayEffectExecute` 함수로 GameplayEffect 실행후에 값 Clamp및 UI업데이트 가능

AttributeSet, Character, PlayerState, PlayerController 등 수많은 클래스들이 서로의 정보가 시시각각 필요한 경우가 많음. Unity였으면 싱글톤을 사용하거나 참조 포인터를 하나하나 연결해줬겠지만, GAS에선 ASC가 확실한 중심점 역할을 해줌. ASC에는 대부분의 참조가 모두 들어있기 때문에, 일단 ASC를 얻으면 Getter로 필요한 건 대부분 얻을 수 있음.

- `GetSet` 함수로 AttributeSet 획득
- `GetAvatarActor` 함수로 아바타 액터 획득 (Character)
- `GetOwnerActor` 함수로 오너 액터 획득 (Player의 경우 PlayerState)
- AttributeSet에서는 `GetOwningAbilitySystemComponent`로 ASC획득 가능
- Gameplay Ability에서는 인자로 들어오는 `ActorInfo->AbilitySystemComponent`로 ASC를 얻을 수 있음

## Gameplay Ability
- 실제 스킬이나 행동을 정의함
- 문 열기, 점프 등 단순한 행동부터 복잡한 스킬까지 표현가능
- [Gameplay Ability 개요](https://dev.epicgames.com/documentation/ko-kr/unreal-engine/using-gameplay-abilities-in-unreal-engine)

Gameplay Ability 주요 함수들:

    CanActivateAbility()	- const function to see if ability is activatable. Callable by UI etc

    TryActivateAbility()	- Attempts to activate the ability. Calls CanActivateAbility(). Input events can call this directly.
                            - Also handles instancing-per-execution logic and replication/prediction calls.
                            - UGameplayAbility 멤버 함수가 아님. UAbilitySystemComponent 멤버임
    
    CallActivateAbility()	- Protected, non virtual function. Does some boilerplate 'pre activate' stuff, then calls ActivateAbility()

    ActivateAbility()		- What the abilities *does*. This is what child classes want to override.

    CommitAbility()			- Commits reources/cooldowns etc. ActivateAbility() must call this!
    
    CancelAbility()			- Interrupts the ability (from an outside source).

    EndAbility()			- The ability has ended. This is intended to be called by the ability to end itself.

함수 호출 구조

    TryActivateAbility (ASC)
      ↓
    CanActivateAbility 체크
        ↓
    CallActivateAbility
        ↓
    ActivateAbility (Ability 구현부)
        ↓
    CommitAbility (마나 사용, 쿨다운 처리)
        ↓
    EndAbility

> CommitAbility, EndAbility는 ActivateAbility내에서 명시적 호출 필요

Gameplay Ability의 cost 처리와 cooldown 처리
- GA의 Costs 부분과 Cooldowns 부분에 적절한 GE를 넣어주면 `CommitAbility` 실행시 알아서 처리됨
- AttributeSet.Mana / Op Add / Scalable Float -20로 설정한 GE를 넣어주면 어빌리티 시전시 마나 20을 소모함
- cooldown을 위한 GE는 Duration을 설정해주면 해당 Duration이 쿨타임이 됨.
- 이때 Components -> Grant Tags to Target Actor 부분에 태그를 하나 넣어줘야 함. (왜 필요한지는 아직 모름)

## Gameplay Effect
- 능력이 만들어내는 효과
- 로직은 거의 없고 Attributes처럼 데이터 위주임
- Duration Policy를 Instant/Infinite/Has Duration 중에 고를 수 있음
- Duration을 가지도록 설정하면 실행 기간, 주기 등을 설정하는 것이 가능 (도트뎀 디버프 구현 가능)
- Modifiers에 어떤 Attribute를 건드릴 것인지, 어떤 Operation을 할 것인지 설정하여 Effect구현
- 예를 들어 R1AttributeSet.Health를 Op Add로 -50을 넣어주면, 해당 Effect는 적용 대상의 HP 50을 감소시킴

## 기타 팁

~키를 누르면 콘솔을 열 수 있고, 콘솔에 `showdebug abilitysystem` 명령어를 입력하면 어빌리티 시스템의 현황을 화면에서 확인할 수 있다

`InitAbilityActorInfo` 함수를 반드시 호출해야 함. 인자는 OwnerActor, AvatarActor
```c++
// PossessedBy 시점에 실행할 것 (네트워크와 관련 있다고 함)
void AR1Player::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);

    if (AR1PlayerState* PS = GetPlayerState<AR1PlayerState>())
    {
        AbilitySystemComponent = Cast<UR1AbilitySystemComponent>(PS->GetAbilitySystemComponent());
        AbilitySystemComponent->InitAbilityActorInfo(PS, this);
    }
}
```
