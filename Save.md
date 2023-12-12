# 📌 Save
## 📗SaveData.cs
- 게임에서 사용자의 진행 상태를 저장하고 불러오기 위한 데이터를 관리합니다.

- **``Serialize()``**
  - JsonUtility.ToJson을 사용하여 객체를 JSON으로 변환합니다.
  
- **``Deserialize()``**
  - JsonUtility.FromJson을 사용하여 JSON 문자열을 객체로 변환합니다.
  
- **``SaveDataWrapper 클래스``**
  - SaveData를 JSON으로 변환하거나 저장할 때 사용될 수 있도록 특정한 형태로 데이터를 가공하는 역할을 합니다.
  
- **``ToSaveData()``**
  - unlockedWeapons 리스트에 있는 각 GunType을 Enum.TryParse를 사용하여 GunType 열거형으로 변환하고, <br>이를 saveData.UnlockedWeapons 리스트에 추가하는 등의 작업을 통해 SaveDataWrapper 객체를 SaveData 객체로 변환합니다.