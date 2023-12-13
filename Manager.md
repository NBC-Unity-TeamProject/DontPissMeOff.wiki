# 📌 Manager
## 📗GameManager.cs
- 게임 내에서 하나의 인스턴스만 존재하도록 싱글톤 패턴을 사용, 게임의 전반적인 상태와 이벤트를 관리하는 클래스.

- **``Update()``**
  - ESC 키를 누르면 일시 정지 팝업을 표시하는 ShowPausePopup 메서드를 호출합니다.

- **``ShowPausePopup()``**
  - 일시 정지 팝업을 보여주기 전에 해당 팝업이 이미 열려있지 않은 경우에만 팝업을 표시하고, 게임을 일시 정지 상태로 전환합니다.

- **``PauseGame()``**
  - 사용자가 메뉴를 열거나 일시적으로 중단할 때 호출되며 게임을 일시정지 시키고, 마우스 잠금 상태를 해제합니다.
  - onPause 이벤트를 호출하여 일시정지 될 때 수행해야 하는 함수들을 실행합니다.

- **``DataSetting()``**
  - PlayerPrefs에서 "NewGame" 키에 저장된 값을 문자열로 읽어와서 비교하여 이전 게임 유무를 확인하고, 저장된 데이터가 있다면 해당 데이터를 사용하여 게임을 재시작합니다.

- **``ResumeGame()``**
  -  일시 정지된 게임을 다시 시작할 때 필요한 설정을 수행하고, 게임이 다시 진행되도록 하는 역할입니다.

- **``RetryGame()``**
  - 게임 내에서 사용자가 게임을 다시 시작할 때 호출되며, 마우스 커서를 잠금으로 설정하고 onRetry이벤트에 연결된 작업을 수행합니다.
  - 현재 이벤트구간의 유무를 확인하고 currentSector와 currentEvent의 OnRetry()를 각각 실행합니다.

- **``SaveLastData()``**
  - 현재 섹터의 인덱스, 플레이어의 체력등을 저장데이터에 할당한 후 SaveData를 직렬화 합니다.
  - PlayerPrefs를 사용하여 "SaveData"라는 키로 저장합니다.

- **``LoadLastData()``**
  - PlayerPrefs에서 "SaveData" 키에 해당하는 값을 가져옵니다. 이 값이 없으면 기본값으로 "{}"를 사용합니다.
  - JSON 형식의 문자열을 이용하여 직렬화된 데이터를 역직렬화하여 saveData 객체에 복원하고 saveData 객체를 반환합니다.

## 📗GraphicsManager.cs
- Quality Level을 조절하여 그래픽의 세부 수준을 변경하고, 렌더링 파이프라인을 통해 렌더링 방식을 조절하는 클래스.

- **``SetGraphicsData()``**
  - PlayerPrefs를 사용하여 그래픽 설정을 관리하며, 저장된 설정이 없을 경우 기본값으로 설정.
  - 저장된 설정이 있으면 해당 설정으로 렌더링 파이프라인을 설정.

- **``SetPipeline(int value)``**
  - 그래픽 설정을 변경하고, 변경된 설정에 따라 품질 수준과 렌더링 파이프라인을 설정하는 메서드.

## 📗UIManager.cs
- UI 팝업의 생성, 표시, 닫기, 조회 등을 효과적으로 관리하기 위한 클래스.

- **``ShowPopup(string popupname)``**
  - 주어진 팝업 이름에 해당하는 프리팹을 로드하고 ShowPopupWithPrefab에 로드된 오브젝트를 넘겨주고 실행합니다.

- **``ShowPopupWithPrefab(GameObject prefab, string popupName)``**
  - 주어진 프리팹을 사용하여 새로운 게임 오브젝트 팝업을 생성하고 ShowPopup 메서드를 호출합니다.

- **``ShowPopup(GameObject obj, string popupname)``**
  - 주어진 게임 오브젝트를 기반으로 팝업을 표시합니다.
  - obj에서 UIPopup 컴포넌트를 가져오고, 가져온 UIPopup을 popups 리스트에 추가합니다.

- **``CloseAllPopup()``**
  - 모든 팝업을 닫고 삭제하는 메서드.

- **``ClosePopup()``**
  - 현재 화면에 표시 중인 가장 위에 있는 팝업을 닫고 삭제하는 메서드.

- **``GetPopup()``**
  - 현재 화면에 표시 중인 가장 위에 있는 팝업을 가져오는 메서드.

- **``IsOpenedPopup(string popupname)``**
  - 주어진 팝업 이름에 해당하는 팝업이 현재 열려있는지 여부를 반환하는 메서드.

- **``GetActivePopupCount()``**
  - 현재 화면에 표시 중인 팝업의 개수를 반환하는 메서드.

## 📗SoundManager.cs
- 게임 내에서 사운드를 효과적으로 관리하고, BGM과 Effect 간에 별도의 AudioSource를 사용하여 세밀한 제어가 가능하도록 하는 클래스.

- **``GetAudioSource(Sound soundType)``**
  - 지정된 사운드 유형에 대한 AudioSource를 반환합니다.

- **``SetSoundData()``**
  - PlayerPrefs를 사용하여 BGM과 Effect의 볼륨 설정을 초기화하거나 불러오는 메서드.

- **``Play(AudioClip audioClip, Sound type = Sound.Effect, float pitch = 1.0f)``**
  - 지정된 오디오 클립을 재생하는 메서드로, BGM과 Effect를 나누어 처리합니다.

- **``GetOrAddAudioClip(string path, Sound type = Sound.Effect)``**
  - 경로를 통해 오디오 클립을 가져오거나 존재하지 않을 경우 새로 로드하여 반환하는 메서드.
  - BGM은 중복 로드를 피하기 위해 Resources.Load를 사용하고, Effect는 중복된 로드를 방지하기 위해 _audioClips 딕셔너리를 사용.

## 📗TimelineManager.cs
- 타임라인 기능을 관리하는 클래스.

- **``Start()``**
  - 타임라인을 설정한 시간으로 스킵하는 버튼을 표시하는 SkipTimelineUI 프리팹을 생성합니다.

- **``Update()``**
  - Q 키를 누르고 있다면 게이지를 채우는 ChangeFillAmount 메서드를 호출합니다.

- **``OnSkipTime()`` ``OffSkipTime()``**
  - 스킵기능을 On, Off 하는 기능입니다.