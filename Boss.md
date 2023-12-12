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

- **````**