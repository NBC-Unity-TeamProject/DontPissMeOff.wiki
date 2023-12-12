# 📌 Sector
## 📗SectorController.cs
- 게임의 섹터를 관리하고, 섹터별로 적을 생성하며, 섹터가 클리어되었을 때의 동작을 처리합니다.

- **``InitializeSectorData()``**
  - 벽, 아이템, 생성된 적들의 수 등 섹터의 상태를 초기화 합니다.
  
- **``StartNextSector()``**
  - 섹터 번호에 따라 적 캐릭터(Enemy)들의 포지션을 가져와서 소환합니다.

- **``SpawnEnemie(EnemySpawnData spawnData)``**
  - spawnData.statsChangeType에 따라 어떤 종류의 적을 생성할지 결정하고 각 적 유형의 프리팹 배열에서 랜덤으로 하나를 선택합니다.
  - 선택된 적 프리팹에 속한 Enemy 컴포넌트의 Data 속성에, 해당 적 유형에 맞는 속성 데이터를 할당합니다.
  - 선택된 적 프리팹을 Instantiate를 사용하여 실제로 생성하며 OnDie 이벤트 처리를 등록하고 생성된 적을 _spawnedEnemies 리스트에 추가하여 추적합니다.
 
- **``OnEnemyDied()``**
  - 적이 사망했을 때 호출되며, 남은 적의 수를 확인하고 섹터 클리어 여부를 판단합니다.
  - 섹터 내 모든 적이 사망하면 OnSectorClear 메서드를 호출합니다.

- **``OnSectorClear()``**
  - 섹터에 이벤트가 있는 경우 해당 이벤트가 클리어되었는지 확인하고, 모든 이벤트가 클리어되면 섹터 클리어를 수행합니다.
  - 섹터 클리어 후 SetNextSector 메서드를 호출하여 다음 섹터를 설정하고 시작합니다.

- **``SetNextSector()``**
  - 현재섹터의 정보를 저장하고 생성된 적 캐릭터(Enemy)들을 파괴합니다.
  - 다음 섹터의 정보로 초기화하고 StartNextSector로 다음 구간의 적들을 소환합니다.

- **``OnRetry()``**
  - 플레이어가 게임을 다시 시작할 때 호출되며, 마지막으로 저장된 데이터를 로드하여 해당 섹터로 플레이어 위치 및 상태를 복원합니다.