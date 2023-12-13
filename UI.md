# 📌 UI
## 📗GameUIController.cs

- 조준선, 무기선택UI, 플레이어 상태 등을 게임 중에 표시 및 관리합니다.

- **``Start()``**
  - UI를 초기화하고, 플레이어와 관련된 이벤트 리스너를 설정합니다.
  
- **``PlayerOnDeath()``**
  - 플레이어가 죽었을 때 호출되는 메서드입니다. 마우스 커서의 상태를 변경하고, 일부 UI 컴포넌트를 비활성화하며, 게임 오버 UI를 활성화합니다.

- **``PlayerOnRetry()``**
  - 플레이어가 다시 시도할 때 호출되는 메서드입니다. 일부 UI 컴포넌트를 활성화하는 작업을 수행합니다.

- **``InitUISet()``**
  - UI 설정을 초기화하는 메서드입니다. 일부 UI 컴포넌트를 비활성화하는 작업을 수행합니다.

## 📗StartSceneManager.cs

- 게임의 시작 씬을 관리합니다

- **``Start()``**
  - UI 요소, 버튼 및 타이틀의 페이드 인 효과를 설정합니다.

- **``OnResetBtnClicked()``**
  - PlayerPrefs의 데이터를 삭제하고 LoadGame을 비활성화합니다.

- **``FadeInTitle()``**
  - 타이틀 텍스트를 서서히 나타내는 효과를 위한 코루틴입니다.

- **``OnOptionBtnClicked()``**
  - 설정 팝업이 이미 열려 있지 않은 경우 설정 팝업을 엽니다.

- **``OnLoadGameBtnClicked()``**
  - 진행 사항이 저장된 게임 씬을 로드하고 로딩 바를 시작합니다.

- **``OnNewGameBtnClicked()``**
  - 새로운 게임을 로드하고 로딩 바를 시작합니다.

- **``OnQuitGameBtnClicked()``**
  - UI를 초기화하고, 플레이어와 관련된 이벤트 리스너를 설정합니다.

- **``OnQuitGameBtnClicked()``**
  - 애플리케이션을 종료합니다.

- **``Update()``**
  - 초기 터치 또는 클릭을 확인하여 버튼을 표시하고 터치 스크린 텍스트 깜박임 효과를 처리합니다.

- **``LoadOpeningScene()``**
  - 버튼을 숨기면서 오프닝 컷씬을 로드합니다.

- **``LoadGameScene()``**
  - 버튼을 숨기면서 게임 씬을 로드합니다.

- **``WaitLoading()``**
  - 씬 로딩 진행률이 0.9 이상이 되고 로딩 바가 완료될 때까지 대기한 후 씬 활성화를 허용합니다.

- **``ShowButtons(bool show)``**
  - show 매개변수에 따라 버튼 모음을 나타내거나 숨기는 애니메이션을 처리합니다.

## 📗UICrossHair.cs

- 게임 내에서 조준선을 관리하는 클래스입니다.

- **``Awake()``**
  - 부모 객체에서 GameUIController 컴포넌트를 가져옵니다.

- **``Start()``**
  - 초기화를 위해 Init 메서드를 호출합니다.

- **``Init()``**
  - 모든 자식 오브젝트를 비활성화하고, 현재 무기 유형에 따라 크로스헤어를 변경하는 Init 메서드입니다.

- **``ChangeCrossHair(GunType gunType)``**
  - 주어진 총기 유형에 따라 크로스헤어를 변경합니다.

- **``OnScope(GunType gunType, bool isScope)``**
  - 스코프 사용 여부에 따라 저격소총의 크로스헤어를 업데이트하고, 플레이어 상태 UI의 가시성을 조절합니다.

## 📗UIDamage.cs

- 대미지 표시 UI를 관리합니다.

- **``Start()``**
  - 페이드 아웃 코루틴 사전을 초기화합니다.

- **``ShowDamageText(int damage, Vector3 position, DamageType damagetype)``**
  - 데미지 텍스트를 표시하는 메서드입니다. 데미지 텍스트를 객체 풀에서 가져와 설정하고, 페이드 아웃 효과를 적용합니다.

- **``FadeOutText(TextMeshProUGUI text)``**
  - 텍스트를 서서히 사라지게 하는 코루틴입니다. 설정된 시간 동안 텍스트의 알파 값을 줄여서 페이드 아웃 효과를 만듭니다.

## 📗UIEventMode.cs

- 이벤트 모드에서의 UI를 관리합니다.

- **``ChangeTimerValue(float time)``**
  - 타이머 값을 변경하는 메서드입니다. 입력된 시간 값을 문자열로 변환하여 타이머 텍스트에 할당합니다.

- **``InitEventUI()``**
  - 이벤트 UI를 초기화하는 메서드입니다. 타이머 텍스트를 0으로 설정합니다.

## 📗UIGameOver.cs

- 게임 오버 화면의 UI를 관리합니다.

- **``Update()``**
  - 카운트 다운을 시작하며, 제한 시간 내에 R 입력시 게임을 재시작합니다.

- **``StartCounting()``**
  - 카운트다운 상태를 true로 설정하고, 카운트다운 시간을 10초로 설정합니다.

- **``RetryButtonDown()``**
  - 카운트다운 상태를 false로 설정하고, 게임 오버 화면을 비활성화합니다. 그리고 게임 재시작을 위해 씬을 로드합니다.

## 📗UISelectGun.cs

- 무기 선택 UI를 관리합니다.

- **``Awake()``**
  - 부모 객체에서 GameUIController 컴포넌트 및 RectTransform을 가져옵니다.

- **``Start()``**
  - 초기화를 위해 필요한 메서드들을 호출하고, 초기 선택된 무기를 활성화합니다.

- **``Update()``**
  - 무기 선택 UI가 표시되어 있고 게임이 일시정지 상태가 아닌 경우, 마우스 휠 값에 따라 무기를 변경합니다.

- **``AddToggleEvents()``**
  - 무기 토글들에 대한 이벤트를 추가합니다. 각 토글에 대해 크로스헤어와 이미지 크기를 변경하는 애니메이션을 처리합니다.

- **``DisableAllWeaponToggles()``**
  - 모든 무기 토글을 비활성화합니다.

- **``ChangeWeapon(float wheelValue)``**
  - 마우스 휠 값에 따라 무기를 변경합니다.

- **``GetCurrentSelectedWeapon()``**
  - 현재 선택된 무기를 반환합니다.

- **``GetRightWeapon()``**
  - 마우스 휠을 오른쪽으로 돌렸을 때의 무기를 반환합니다.

- **``GetLeftWeapon()``**
  - 마우스 휠을 왼쪽으로 돌렸을 때의 무기를 반환합니다.

- **``OnShowGunButtonDown(InputAction.CallbackContext context)``**
  - 무기 선택 버튼을 눌렀을 때의 동작을 처리합니다.

- **``OnShowGunButtonUp(InputAction.CallbackContext context)``**
  - 무기 선택 버튼을 뗐을 때의 동작을 처리하고, 변경된 무기를 적용합니다.

- **``OnShowGunNumberButtonDown(InputAction.CallbackContext context)()``**
  - 숫자 키로 무기를 직접 선택했을 때의 동작을 처리합니다.

- **``SetChangedWeapon()``**
  - 변경된 무기를 게임에 적용하고 UI를 업데이트합니다.

- **``UnlockWeapon(GunType gunType)()``**
  - 새로운 무기를 언락하고 UI를 업데이트합니다.

- **``OnRetry()``**
  - 게임을 다시 시작할 때 언락된 무기 정보를 로드하여 UI를 업데이트합니다.

## 📗UISetting.cs

- 게임 설정을 관리합니다.

- **``Awake()``**
  - 버튼 클릭 이벤트를 설정합니다.

- **``Start()``**
  - 저장된 사용자 설정을 불러와 UI에 반영합니다.

- **``OnMouseSensitivityValueChanged(float value)``**
  - 마우스 감도 슬라이더 값이 변경될 때 호출되는 메서드로, 값을 반올림하여 표시하고 UI에 업데이트합니다.

- **``OnCancelBtnClicked()``**
  - 설정 취소 버튼이 클릭될 때 호출되는 메서드로, 변경된 설정을 저장하고 팝업을 닫습니다.

- **``SavePrefs()``**
  - 변경된 설정을 PlayerPrefs에 저장하는 메서드입니다.

- **``OnBgmValueChanged(float value)``**
  - BGM 볼륨 슬라이더 값이 변경될 때 호출되는 메서드로, BGM의 볼륨을 조절합니다.

- **``OnEffectValueChanged(float value)``**
  - 효과음 볼륨 슬라이더 값이 변경될 때 호출되는 메서드로, 효과음의 볼륨을 조절합니다.

- **``OnLowGraphicClicked(bool value), OnMideumGraphicClicked(bool value), OnHighGraphicClicked(bool value)``**
  - 그래픽 설정 토글이 변경될 때 호출되는 메서드로, 그래픽 설정을 변경하고 GraphicsManager.Instance.SetPipeline 메서드를 호출하여 씬의 그래픽을 업데이트합니다.

