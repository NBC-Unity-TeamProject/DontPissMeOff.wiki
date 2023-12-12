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
- **``public void DeactivateRightArm()``**
- **``public void Die()``**
- **``public void SetFinalPhase()``**
- **``public void InitializeBossRobot()``**
- **``public void ActiveBothArmHealth()``**


## 📗BossRobotHealth.cs

- **````**