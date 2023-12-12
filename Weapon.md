# 📌 Weapon
## 📗IWeapon.cs

### 💻 Code
<details>
<summary>IWeapon.cs</summary>

```cs
public interface ILeftClick
{
    public void OnLeftClicked();
}

public interface IRightClick
{
    public void OnRightClicked();
}

public interface IRClick
{
    public void OnRClicked();
}
```
</details>
총기 조작의 각각의 입력을 처리하는 인터페이스를 정의