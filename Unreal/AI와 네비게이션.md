# AI와 네비게이션

## Behavior Tree와 BlackBoard

- BlackBoard
    - Behavior Tree가 결정을 내리는데 사용하는 정보(상태)를 저장함
    - Key - Value 구조로 되어있음
    - BlackBoard의 정보를 관찰하고 있다가 변경되는 순간 실행되도록 관찰자 패턴으로 만드는 것이 가능

- BlackBoard Decorator 관련 프로퍼티
    | Notify Observer | |
    |---------------------------|----------------------------|
    | On Result Change | 조건이 변경될 때만 재평가 |
    | On Value Change | 관찰된 블랙보드 키가 변경될 때 재평가 |

    | Observer Aborts |    |
    |---|---|
    | None | 아무것도 중단하지 않음  |
    | Self | 자신 및 이 노드 아래에서 실행 중인 모든 서브트리를 중단  |
    | Lower Priority | 이 노드의 오른쪽에 있는 모든 노드를 중단  |
    | Both | 자신, 이 노드 아래에서 실행 중인 모든 서브트리, 이 노드의 오른쪽에 있는 모든 노드를 중단 |

- Behavior Tree
    | 노드 | 설명 |
    |---|---|
    | Task | 실행할 수 있는 액션을 나타내며, 출력 연결을 갖지 않음 |
    | Service | Composite 노드에 부착되며, 자신의 분기가 실행되는 동안에 한해 정의된 주기로 실행됨 |
    | Decorator | 다른 노드에 부착되어 트리의 분기나 단일 노드의 실행 여부를 결정함 |
    | Composite | 자손들의 실행 흐름을 결정함 |

- Composite 노드 종류
    | 노드 | 설명 |
    |---|---|
    | Selector | 자식들 중에 하나라도 성공하면 성공으로 처리되고 실행 중단 |
    | Sequence | 자식들 중에 하나라도 실패하면 실패로 처리되고 실행 중단 |
    | Simple Parallel | - Main Task와 Background Branch 2개의 분기만 연결 가능<br>- Main Task가 실행되는 동안 Background Branch가 병렬 실행됨<br>- Main Task에는 Task 노드만 할당 가능 |

<br>

## 네비게이션

- 네비게이션이 작동하게 하고 싶은 구간에 `NavMeshBoundsVolume`을 설치해줘야 한다
- `NavLinkProxy`라는 것을 설치해주면 내비메시에서 단절된 구간을 이동하게 할 수 있다.
- 단차가 있는 곳을 돌아가는 것이 아닌 뛰어내리게 하는 것이 가능
- 에디터에서 `P`를 누르면 네비게이션 범위가 시각화됨
- [NavLinkProxy 설명](https://dev.epicgames.com/documentation/ko-kr/unreal-engine/1.2---nav-link-proxy?application_version=4.27)
