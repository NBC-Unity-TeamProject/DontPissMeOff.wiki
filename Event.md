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
</details>