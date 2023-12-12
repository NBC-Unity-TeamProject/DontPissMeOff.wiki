# 📌 Weapon
## 📗IWeapon.cs
- 총기 조작에 사용할 인터페이스를 정의하는 부분입니다

- **``ILeftClick``**
  -  왼쪽 클릭을 처리하는 메서드인 OnLeftClicked()를 정의합니다.
  
- **``IRightClick``**
  - 오른쪽 클릭을 처리하는 메서드인 OnRightClicked()를 정의합니다.
  
- **``IRClick``**
  - R 키를 눌렀을 때의 동작을 처리하는 메서드인 OnRClicked()를 정의합니다.
  
## 📗WeaponBase.cs
- 총기의 SO 데이터와 애니메이션 및 사운드, 그 외의 총기에 필요한 정보를 연결합니다.

- **``Start()``**
  - 총기의 장탄수와 명중률을 gundata의 값으로 초기화합니다.
  
- **``OnEnable()``**
  - 총기 장착 시의 애니메이션을 코루틴으로 호출합니다.
  
- **``Update()``**
  - 좌클릭, 우클릭, r버튼 입력을 받을 때 각각의 입력에 대응하는 메서드를 호출합니다.
  
- **``SetAccuracy()``**
  - 각각의 상태에 대해서 총기의 명중률을 조정합니다.

- **``OnScope()``/``OnUnScope()``**
  - 총의 조준/조준 해제 시 호출됩니다.

- **``FireBullet(GameObject bulletObject, Vector3 targetDirection)``**
  - 입력된 총알 객체와 타겟 방향을 사용해 총알을 발사합니다.