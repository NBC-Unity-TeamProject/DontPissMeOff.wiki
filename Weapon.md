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

## 📗WeaponStrategy.cs
- 총기마다 다른 기능을 전략패턴으로 구현합니다.

- **``SniperRifleLeft``**
  - 다른 총과 달리 Ray를 사용하는 저격총의 좌클릭을 구현합니다.
  
- **``ShotGunLeft``**
  - 샷건의 산탄 기능을 구현합니다.
  
- **``ShotGunReload``**
  - 장전 중에 끊고 사격을 할 수 있는 샷건의 장전기능을 구현합니다.
  
- **``SetAccuracy()``**
  - 각각의 상태에 대해서 총기의 명중률을 조정합니다.

- **``BaseShot``**
  - 총의 기본 사격을 구현합니다.

- **``Reload``**
  - 총의 기본 장전을 구현합니다.

## 📗GunData.cs
- 총기의 정보를 저장할 SO입니다.

대미지, 총알의 속도, 재장전시간, 연사력, 장전속도, 명중률, 장탄수, 총기타입, 사격 모드가 저장됩니다.

## 📗GunItem.cs
- 아이템화 하여 맵에서 획득할 수 있는 총기에 적용되는 스크립트입니다.

- **``Start()``**
  - 아이템 획득 시 UI에 반영할 수 있게 UISelectGun 객체를 찾아 selectGun 필드에 할당합니다.
  
- **``OnTriggerEnter(Collider other)``**
  - Player 객체가 트리거 콜라이더에 진입한 경우, 무기를 획득하는 로직을 처리합니다.
  
## 📗Pistol.cs / Rifle.cs / Shotgun.cs / SniperRifle.cs
- 아이템화 하여 맵에서 획득할 수 있는 총기에 적용되는 스크립트입니다.

- **``## 📗GunItem.cs
- 아이템화 하여 맵에서 획득할 수 있는 총기에 적용되는 스크립트입니다.

- **``Start()``**
  - IWeapon.cs에서 정의한 인터페이스에 WeaponStrategy.cs에서 구현한 기능을 각 총기마다 다르게 적용합니다.