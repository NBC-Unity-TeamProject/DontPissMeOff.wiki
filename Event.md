# 📌 Event
## 📗EventScenario.cs

### 💻 Code
<details>
<summary>Event.cs</summary>

```cs
    private void SetEvent()
    {
        _enemyCount = 0;
        isStart = false;
        _timer = eventData.timer;

        GameObject newEnemySet = Instantiate(eventData.enemySet, this.transform, false);
        enemySet = newEnemySet.transform;

        for (int i = 0; i < enemySet.childCount; i++)
        {
            _enemyCount += 1;
            enemies.Add(enemySet.GetChild(i).GetComponent<EventEnemy>());
            enemies[i].EnemyHealth.OnDie += OnEnemyDied;
        }
    }

    public void StartEventMode()
    {
        if (!PlayerPrefs.HasKey("EventModeGuide"))
            GameManager.Instance.guideController.StartGuide(Resources.Load<GuideData>("Guide/EventModeGuide"));


        GameManager.Instance.currentEvent = this;

        if (player.currentEvent != null)
        {
            player.currentEvent.gameObject.SetActive(false);
            this.gameObject.SetActive(true);
        }

        isStart = true;

        player.SetCurrentEventScenario(this);
        player.stateMachine.ChangeState(player.stateMachine.eventState);

        eventModeUI.gameObject.SetActive(true);
    }
```

- **``void OnRetry()``**
  - 리트라이 시 이벤트를 다시 셋팅하고 컷씬을 재시작 합니다.

- **``void SetEvent()``**
  - 이벤트 타이머를 설정하고 에너미셋트를 생성합니다.

- **``void StartEventMode()``**
  - 플레이어의 State를 EventState로 전환하고 GameManager에 현재이벤트를 넘겨줍니다.

- **``void OnClearEvent()``**
  - 이벤트를 클리어 했을 때 에너미셋트를 지우고, 플레이어의 State를 Idle로 전환합니다.

</details>