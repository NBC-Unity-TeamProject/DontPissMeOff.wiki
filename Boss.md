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

## 📗BossRightArmCannonController.cs
- 클래스입니다.


## 📗BossRobotStompController.cs
- 클래스입니다.


## 📗BossRobotShoulderMissile.cs
- 클래스입니다.


## 📗BossRobotLeftArmBeam.cs
- 클래스입니다.


## 📗BossRobotRightArmCannon.cs
- 클래스입니다.


## 📗BossRobotOpening.cs
- 클래스입니다.


## 📗BossRobotGate.cs
- 클래스입니다.


## 📗BossSpawnEnemy.cs
- 클래스입니다.


## 📗BossAnimationData.cs
- 클래스입니다.


## 📗BossRobotStateMachine.cs
- 클래스입니다.


## 📗BossRobotBaseState.cs
- 클래스입니다.


## 📗BossRobotIdleState.cs
- 클래스입니다.


## 📗BossRobotChasingState.cs
- 클래스입니다.


## 📗BossRobotBaseState.cs
- 클래스입니다.
