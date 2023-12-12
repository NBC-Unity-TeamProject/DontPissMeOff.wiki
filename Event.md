# 📌 Event
## 📗EventScenario.cs

- **``void OnRetry()``**
  - 리트라이 시 이벤트를 다시 셋팅하고 컷씬을 재시작 합니다.

- **``void SetEvent()``**
  - 이벤트 타이머를 설정하고 에너미셋트를 생성합니다.

- **``void StartEventMode()``**
  - 플레이어의 State를 EventState로 전환하고 GameManager에 현재이벤트를 넘겨줍니다.

- **``void OnClearEvent()``**
  - 이벤트를 클리어 했을 때 에너미셋트를 지우고, 플레이어의 State를 Idle로 전환합니다.

</details>