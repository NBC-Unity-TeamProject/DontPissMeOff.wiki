# 📌 Enemy
## 📗Enemy.cs
- 적 캐릭터(Enemy)의 SO 데이터와 애니메이션등의 기본적으로 적이 가져야 할 정보들을 생성 및 연결합니다.

- **``Awake()``**
  - 애니메이션과 컨트롤러 등의 컴포넌트를 참조합니다. 
  
- **``Start()``**
  - 상태를 기본 상태로 변경하고 OnDie함수를 사망 이벤트에 연결합니다.
  
- **``OnDie()``**
  - 적이 죽었을 때 네비메쉬나 컨트롤러를 비활성화 시키고 Die애니메이션을 실행합니다.
  
- **``DisableCoroutine(float time)``**
  - time 이후 게임 오브젝트를 비활성화 하는 코루틴입니다.

## 📗EnemyAnimationData.cs
- 적 캐릭터(Enemy)의 애니메이션 관련 데이터를 정의하고 초기화하는 클래스

- **``Initialize()``**
  - 파라미터들의 이름을 해시값으로 변환하여 변수에 설정하는 메서드

## 📗EnemyStateMachine.cs
- 적 캐릭터(Enemy)의 여러 상태와 그에 필요한 속성들을 정의하고 초기화하는 역할을 수행합니다.

- **``생성자``**
  - 적이 추적하는 대상을 설정.
  - ComboIndex, MovementInput, MovementSpeedModifier 등 상태 기계의 동작을 제어하는 데 사용되는 기타 속성을 설정.

- **``상태(State) 속성들``**
  - IdlingState, ChasingState, RifleAttackState, 등 각각의 상태를 나타냅니다.
  <br>예를 들어, IdlingState는 대기 상태를 처리하고, ChasingState는 대상을 추적하는 상태를 처리.

## 📗EnemyBaseState.cs
- IState 인터페이스를 구현하며 적 캐릭터의 상태를 관리하는 기반 클래스.

- **``가상 메서드``**
  - Enter(), Exit(), HandleInput(), Update(), FixedUpdate()등 각 상태에 따른 특정 동작을 수행하는 메서드.

- **``애니메이션 제어 메서드``**
  - StartAnimation, StopAnimation으로메이션을 시작하거나 중지시키는 메서드.

- **``이동 및 회전 제어 메서드``**
  - MoveTo, ForceMove, Move, Rotate 등 적의 이동과 회전을 제어하는 메서드.

- **``GetNormalizedTime(Animator animator, string tag)``**
  - 애니메이션의 정규화된 시간을 반환하는 메서드.

- **``범위 체크 메서드``**
  - IsInChaseRange, IsInAttackRange 등 적이 추적 범위 또는 공격 범위에 있는지를 체크하는 메서드.

- **``RaycastToTag(Vector3 origin, Vector3 direction, float distance, string targetTag)``**
  - 방향과 거리를 매개변수로 받아서 지정된 태그의 오브젝트에 레이가 충돌했는지 검사하는 메서드.

## 📗EliteStatus.cs
- Health클래스를 상속받으며 특수한 적 캐릭터(Elite Enemy)만의 체력을 구성하고 체력별 상태변화를 위한 클래스.

- **``TakeDamage(int damage)``**
  - 기존 TakeDamage 메서드를 호출한 후에 health값이 특정 값 이하이면 PhaseIndex를 증가시키고 UpdatePhase메서드를 호출합니다.

- **``UpdatePhase()``**
  - PhaseIndex 값을 Animator의 "Phase" 파라미터로 설정하는 역할을 합니다.

## 📗EnemySO.cs
- 적의 추적 사거리 공격 사거리 데미지, 땅 관련 데이터, 공격 관련 데이터 등을 담고있는 ScriptableObject.

## 📗EnemySpawnData.cs
- 적이 생성되는 구간의 번호, 적 타입, 적이 생성되는 위치를 담고있는 ScriptableObject.
