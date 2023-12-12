# 📌 Player
## 📗Player.cs
- 적 캐릭터(Player)의 SO 데이터와 애니메이션등의 기본적으로 플레이어가 가져야 할 정보들을 생성 및 연결합니다.
  
- **``void ChangeWeapon(GunType gunType)``**
  - 총을 변경 했을 때, 변경 전과 후의 총 오브젝트의 Active를 조절하고 에니메이터를 다시 셋팅합니다.

- **``void SetParameters()``**
  - 현재무기의 에니메이터 파라미터 정보를 변경될 애니메이터에 그대로 적용합니다.

- **``void SetCurrentEventScenario(EventScenario eventScenario)``**
  - 플레이어가 진행중인 이벤트를 할당합니다.

- **``void OnRetry()``**
  - 게임이 리트라이가 되었을 때 마지막으로 저장된 데이터를 통해 플레이어의 체력을 조절하고 트윈과 카메라 필터를 조정합니다.

- **``void OnDie()``**
  - 플레이어가 죽었을 때 상태머신을 Death State로 전환합니다.

- **``void AddObserverEvent()``**
  - 무기들의 옵저버 데리자에 메서드를 등록합니다.

- **``void InitWeaponSet()``**
  - 무기들의 초기 Active를 조절하고 기본무기를 Pistol로 셋팅합니다.

- **``void OnPause()``**
  - 게임이 일시정지가 됐을 때 시네머신의 셋팅을 조절하고 무기 애니메이션 업데이트모드를 변경합니다.

- **``void OnResume()``**
  - 게임이 재개됐을 때 시네머신의 셋팅을 조절하고 무기 애니메이션 업데이트모드를 변경합니다.

- **``IEnumerator WaitForEvadeTutorial()``**
  - 회피 튜토리얼 중, 플레이어의 인풋이 들어오면 상태머신을 Evade State로 전환합니다.

- **``OnTrigger()``**
  - 적의 공격 궤적이 플레이어와 닿아있을 때, isEvadable을 조절합니다.

- **``void ChangeCameraView(bool isThird)``**
  - 플레이어가 1인칭에서 3인칭 또는 역으로 전환 될 때 오브젝트의 Active를 조정하고 카메라의 뷰를 바꿉니다.

## 📗PlayerAnimationData.cs
- 플레이어의 애니메이션 관련 데이터를 정의하고 초기화하는 클래스

- **``Initialize()``**
  - 파라미터들의 이름을 해시값으로 변환하여 변수에 설정합니다.
  - 애니메이션 파라미터를 관리하는 Dictionary를 설정합니다.

## 📗PlayerStateMachine.cs
- 플레이어의 여러 상태와 그에 필요한 속성들을 정의하고 초기화하는 역할을 수행합니다.

- **``상태(State) 속성들``**
  - IdleState, RunState, EventState, 등 각각의 상태를 나타냅니다.

## 📗BaseState.cs
- IState 인터페이스를 구현하며 플레이 상태를 관리하는 기반 클래스.

- **``가상 메서드``**
  - Enter(), Exit(), HandleInput(), Update(), FixedUpdate()등 각 상태에 따른 특정 동작을 수행하는 메서드.

- **``애니메이션 제어 메서드``**
  - SetAnimationBool, SetAnimationFloat으로 애니메이션의 파라미터를 조정합니다.

- **``이동 및 회전 제어 메서드``**
  - MoveTo, ForceMove, Move, Rotate 등 플레이어의 이동과 회전을 제어하는 메서드.

- **``GetNormalizedTime(Animator animator, string tag)``**
  - 애니메이션의 정규화된 시간을 반환하는 메서드.

- **``범위 체크 메서드``**
  - IsInChaseRange, IsInAttackRange 등 적이 추적 범위 또는 공격 범위에 있는지를 체크하는 메서드.

- **``RaycastToTag(Vector3 origin, Vector3 direction, float distance, string targetTag)``**
  - 방향과 거리를 매개변수로 받아서 지정된 태그의 오브젝트에 레이가 충돌했는지 검사하는 메서드.


## 📗PlayerStatus.cs
- Health클래스를 상속받으며 플레이어만의 체력을 구성하고 체력별 상태변화를 위한 클래스.

- **``TakeDamage(int damage)``**
  - 플레이어의 체력이 감소했을 때 시각적 효과를 재생합니다.


## 📗PlayerSO.cs
- 플레이어의 무브 관련 데이터와 스테이터스 관련 데이터를 담고있는 ScriptableObject.

