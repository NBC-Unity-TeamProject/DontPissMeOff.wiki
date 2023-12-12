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

* void OnRetry()
리트라이 콜백

* void SetEvent()
이벤트 데이터 셋팅

* void StartEventMode()
이벤트 시작 시 처리

* void OnClearEvent()
이벤트 클리어 콜백

* void OnFailEvent()
이벤트 실패 콜백

* void OnEnemyDied()
에너미 사망 콜백

* void EnemyClear()
모든 에너미를 지우는 메서드
</details>