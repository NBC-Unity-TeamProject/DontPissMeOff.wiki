# 📌 Other
## 📗Health.cs
- 플레이어 캐릭터,적 캐릭터 또는 다른 게임 오브젝트의 체력을 추적하고, 데미지를 처리하며, 사망 이벤트와 체력 변경 이벤트를 처리하는 클래스.

- **``ChangeHealth(int health)``**
  - 체력을 변경하는 메서드로 변경폭이 최대체력을 초과하지 않도록 제한합니다.

- **``TakeDamage(int damage)``**
  - 무적 상태이면 데미지를 받지 않고 아니라면 0을 넘지 않는 선에서 체력을 깎으며, 만약 체력이 0이라면 OnDie 이벤트에 연결된 작업을 수행합니다.

## 📗Bullet.cs
- 총알이 이동하면서 화면 밖으로 나가거나, 특정 레이어와 충돌할 때 일정한 처리를 수행합니다.
- **``OnEnable()``**
  -  총알이 활성화될 때 호출되며,Invoke로 일정 시간이 지난 후에 자동으로 비활성화 되도록 설정합니다.

- **``SetBullet(float speed, Vector3 direction)``**
  - 총알의 초기 속도와 방향을 설정하는 메서드.

- **``Update()``**
  - 매 프레임마다 총알의 이동, 충돌 검사, 효과 표현 등을 처리합니다.

- **``Deactivate()``**
  - 총알을 비활성화하고 Object Pool에 반환하는 메서드.

- **``ReturnHitEffectToPool()``**
  - 히트 효과를 Object Pool에 반환하는 메서드.

## 📗SlowMotion.cs
- **``IEnumerator SlowMotionCoroutine()``**
  - 셋팅된 _timer 동안 타임스케일을 slowFactor만큼 DOTween을 통해 전환시킵니다.

## 📗ObjectPool.cs
- **``GameObject SpawnFromPool(string tag, Vector3 position, Quaternion rotation)``**
  - poolDictionary에 저장해둔 오브젝트 큐 에서 스폰하기위한 오브젝트를 하나 꺼내 반환을 합니다.

- **``void ReturnToPool(string tag, GameObject obj)``**
  - 사용이 끝난 오브젝트를 다시 poolDictionary에 저장해둔 오브젝트 큐로 돌려 보냅니다.

