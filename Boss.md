# 📌 Boss
## 📗BossRobot.cs
- 보스 로봇의 전반적인 상태 및 애니메이션을 담당하는 클래스입니다.

- **``Awake()``**
  - 보스의 상태 및 애니메이션 데이터를 초기화합니다.

- **``Start()``**
  - 보스의 체력 및 관련 UI를 셋팅합니다.

- **``IEnumerator ActiveBodyColliderCO()``**
  - 특정 조건때 보스 로봇의 몸체를 활성화하는 코루틴입니다.

- **``IEnumerator ActiveRepairCO()``**
  - 특정 조건때 몸체를 비활성화하고 수리하는 시간이라는 것을 알려주는 코루틴입니다.

- **``private void SetActiveBody(bool value)``**
  - 체력 UI와 콜라이더가 포함된 몸체를 활성화, 비활성화하는 기능입니다.

- **``public void DeactivateLeftArm()``**
  - 왼쪽 팔의 체력바와 관련 오브젝트들을 비활성화합니다.

- **``public void DeactivateRightArm()``**
  - 오른쪽 팔의 체력바와 관련 오브젝트들을 비활성화합니다.

- **``public void Die()``**
  - 체력 UI를 비활성화하고 엔딩 타임라인을 실행합니다.

- **``public void SetFinalPhase()``**
  - 몸체의 체력을 Max로 만드는 등의 마지막 페이즈를 설정합니다.

- **``public void InitializeBossRobot()``**
  - 준비된 코루틴을 실행하고 보스 위치를 지정하는 등의 초기화를 해주는 기능입니다.

- **``public void ActiveBothArmHealth()``**
  - 스토리 타임라인의 마지막 부분에 실행하는 메서드입니다. 양 팔의 체력을 활성화하는 기능입니다.

## 📗BossRobotHealth.cs
- 보스의 실질적인 체력을 담당하는 ``Health``클래스와 보스 체력 UI를 담당하는 ``UIHPBar``를 연결하는 클래스입니다.

- **``UpdateHealth()``**
  - 연결된 ``Health``클래스들의 체력을 체크해 전체적인 체력을 계산해 업데이트합니다.

- **``SetUIHPBar(UIHPBar uIHPBar)``**
  - ``UIHPBar``클래스를 Max체력으로 초기화합니다.

- **``SetMaxHealth(int maxHealth)``**
  - 연결된 ``Health``클래스들의 Max체력을 매개변수 maxHealth로 설정합니다.

- **``OnEnable()`` ``OnDisable()``**
  - 연결된 ``Health``클래스들의 컴퍼넌트를 Enable, Disable 하는 기능입니다.

## 📗BossRobotLeftArm.cs
- 보스의 왼쪽 팔을 담당하는 클래스입니다.

- **``ActiveLeftArm()``**
  - 왼쪽 팔이 파괴되는 애니메이션에서 망가진 왼쪽 팔 오브젝트를 활성화합니다.

- **``LeftArmSmallExplosion(int index)``**
  - SmallExplosion 파티클 배열의 특정 index을 Play 합니다. 애니메이션 도중 메서드가 실행됩니다.

- **``LeftArmBigExplosion(int index)``**
  - BigExplosion 파티클 배열의 특정 index을 Play 합니다. 애니메이션 도중 메서드가 실행됩니다.

- **``DropLeftArm()``**
  - 활성화된 망가진 왼쪽 팔 오브젝트를 독립적으로 만들고 특정 방향으로 날아가게 합니다.

- **``IEnumerator DestroyLeftArmCO()``**
  - 일정 시간 이후 망가진 왼쪽 팔 오브젝트를 비활성화합니다.

- **``PlayBeamSound()``**
  - 왼쪽 팔의 공격 애니메이션 도중 사운드를 실행합니다.

## 📗BossRobotRightArm.cs
- 보스의 오른쪽 팔을 담당하는 클래스입니다.

- **``ActiveRightArm()``**
  - 오른쪽 팔이 파괴되는 애니메이션에서 망가진 오른쪽 팔 오브젝트를 활성화합니다.

- **``RightArmSmallExplosion(int index)``**
  - SmallExplosion 파티클 배열의 특정 index을 Play 합니다. 애니메이션 도중 메서드가 실행됩니다.

- **``RightArmBigExplosion(int index)``**
  - BigExplosion 파티클 배열의 특정 index을 Play 합니다. 애니메이션 도중 메서드가 실행됩니다.

- **``DropRightArm()``**
  - 활성화된 망가진 오른쪽 팔 오브젝트를 독립적으로 만들고 특정 방향으로 날아가게 합니다.

- **``IEnumerator DestroyRightArmCO()``**
  - 일정 시간 이후 망가진 오른쪽 팔 오브젝트를 비활성화합니다.

## 📗BossRobotBody.cs
- 보스의 몸통을 담당하는 클래스입니다.

- **``BodySmallExplosion(int index)``**
  - SmallExplosion 파티클 배열의 특정 index을 Play 합니다. 애니메이션 도중 메서드가 실행됩니다.

- **``BodyBigExplosion(int index)``**
  - BigExplosion 파티클 배열의 특정 index을 Play 합니다. 애니메이션 도중 메서드가 실행됩니다.

- **``PlayRepairTimeLine()``**
  - 보스 로봇을 수리하러 도망치는 타임라인을 실행합니다. 도망가는 애니메이션 마지막에 실행됩니다.

- **``PlayWalkingSound()``**
  - 보스 로봇이 걷는 사운드를 실행합니다. 걷는 애니메이션이 시작할 때 실행됩니다.

## 📗BossShoulderMissileController.cs
- 보스 로봇의 숄더 미사일을 컨트롤하는 클래스입니다. 

- **``Start()``**
  - 양쪽 숄더 미사일 배열을 가져와 월드 포지션과 로컬 포지션을 저장합니다.
  - 미사일이 날아갈 경로인 2차 베지어 커브의 중간점 P1오브젝트를 배열의 각 미사일 월드 포지션을 중심으로 계산해서 생성합니다.

- **``FireMissile()``**
  - FireMissileCO 코루틴 함수를 실행합니다.

- **``IEnumerator FireMissileCO()``**
  - 모든 미사일의 현재 위치를 저장합니다.
  - 저장한 위치와 Start()에서 생성한 P1의 위치, 플레이어의 위치를 가지고 베지어 커브를 계산해서 미사일 위치를 업데이트합니다.
  - 미사일의 방향도 플레이어를 향하도록 업데이트합니다.
  - 베지어 커브 계산 시 업데이트는 한 프레임당 0.3퍼센트씩 늘어나게 하였고 110퍼센트 이상인 경우 미사일의 위치가 리셋되면서 업데이트가 안 되게 하였습니다.

- **``ResetMissilePos()``**
  - 만약에 미사일발사 코루틴이 실행되고있다면 그것을 멈춥니다.
  - 모든 미사일은 처음에 저장했던 로컬 포지션으로 이동시키고 회전도 원래대로 바꿉니다.

- **``ExploseAll()``**
  - 즉시 모든 미사일이 폭발하는 메서드입니다.

## 📗BossRightArmCannonController.cs
- 보스 로봇의 오른쪽 팔 캐넌을 컨트롤하는 클래스입니다.

- **``Start()``**
  - 발사할 총알과 탄피를 생성하고 초기화합니다.

- **``Fire()``**
  - 총알 위치를 리셋 후 발사 코루틴 함수를 실행합니다.

- **``IEnumerator FireCO()``**
  - 총알과 탄피를 합친 모양을 앞 뒤로 왔다갔다 하면서 발사하는 듯한 모습을 연출합니다.
  - 특정 위치에서 실제 발사하는 코루틴 함수를 실행합니다.

- **``IEnumerator FireBulletCO(int index)``**
  - 총알 배열의 인덱스를 특정해서 실제로 위치를 변경하면서 발사합니다.

## 📗BossRobotStompController.cs
- 보스 로봇의 발로 내려찍는 공격을 컨트롤 하는 클래스입니다.

- **``Stomp()``**
  - 파티클 위치를 현재 위치로 옮기고 실행합니다.
  - 내려찍는 공격 애니메이션 도중 실행됩니다.

- **``AddForceToPlayer()``**
  - 보스 로봇 발에서 Ray를 쏴서 플레이어가 확인이 되면 ``ForceReceiver``로 밀치고 데미지를 줍니다.

## 📗BossRobotShoulderMissile.cs
- 보스 로봇 숄더 미사일의 클래스입니다.
- 충돌 시 해당 오브젝트에 ``Health``컴퍼넌트가 있다면 데미지를 주고 폭발합니다.

- **``Explose()``**
  - 파티클 효과를 현재 위치로 가져와 실행하고 폭발 사운드도 실행합니다.

## 📗BossRobotLeftArmBeam.cs
- 보스 로봇 왼쪽 팔 레이저 빔의 클래스입니다.

- **``Beam()``**
  - Ray를 쏴서 충돌하는 지점에 파티클을 실행하고 ``Health``컴퍼넌트가 있다면 데미지를 줍니다.

## 📗BossRobotRightArmCannon.cs
- 보스 로봇 오른쪽 팔 캐넌의 클래스입니다.
- 충돌 시 해당 오브젝트에 ``Health``컴퍼넌트가 있다면 데미지를 줍니다.

## 📗BossRobotOpening.cs
- 보스전의 오프닝을 담당하는 클래스입니다.
- 충돌 시 보스전 BGM을 실행하고 보스전 오프닝 타임라인을 실행합니다.

## 📗BossRobotGate.cs
- 보스 로봇이 나타나는 게이트관련 클래스입니다.

- **``EventCleared()``**
  - 보스전 이벤트 개수를 가지고 있다가 전부 클리어 시 다음 스토리 타임라인을 실행합니다.

- **``PlayFireMissileToGateTimeline()``**
  - 게이트에 미사일을 발사하는 타임라인을 실행합니다.
  - 특정 이벤트에서 실행됩니다.

- **``ExplodeGate1()`` ``ExplodeGate2()``**
  - 관련 애니메이션의 특정 시간대에 코루틴을 사용하기 위한 메서드입니다.

- **``IEnumerator ExplodeGate1CO()`` ``IEnumerator ExplodeGate2CO()``**
  - 게이트 폭발 파티클을 일정 시간 딜레이를 주면서 실행합니다.

## 📗BossSpawnEnemy.cs
- 보스전에서 적들을 정해진 위치와 수만큼 생성하는 클래스입니다.


## 📗BossAnimationData.cs
- 보스 로봇의 상태머신에서 사용할 애니메이션 데이터를 모아둔 클래스입니다.


## 📗BossRobotStateMachine.cs
- 보스 로봇의 상태들을 저장한 상태머신 클래스입니다.


## 📗BossRobotBaseState.cs
- 보스 로봇의 상태를 관리하는 기반 클래스입니다.

- **``UpdatePosition()`` ``Rotate()``**
  - 보스 로봇의 움직임과 회전을 제어합니다.

- **``UpdateDirZ()``**
  - 플레이어 위치를 확인하면서 보스 로봇 애니메이션의 블렌드 트리 변수값을 업데이트 합니다.

- **``DestroyLeftArm()`` ``DestroyRightArm()`` ``Repair()``**
  - ``BossRobot``클래스의 조건들을 확인하면서 ``BossRobotDestroyedLeftArmState``나 ``BossRobotRepairState``등으로 상태 전환을 합니다.

- **``IsInChaseRange()`` ``IsInStompAttackRange()``**
  - 플레이어와의 거리를 계산하면서 특정 조건일 때 상태 전환을 합니다.

### 📃BossRobotIdleState.cs
- 플레이어를 공격하는 패턴을 정하는 상태 클래스입니다.

### 📃BossRobotChasingState.cs
- 플레이어를 쫓아가는 상태 클래스입니다.

### 📃BossRobotAttackMissileState.cs, BossRobotAttackBeamState.cs, BossRobotAttackCannonState.cs, BossRobotAttackStompState.cs
- 플레이어를 공격하는 상태 클래스입니다.

### 📃BossRobotDestroyedLeftArmState.cs, BossRobotDestroyedRightArmState.cs, BossRobotRepairState.cs
- 보스 로봇의 파괴 및 수리 상태 클래스입니다.

