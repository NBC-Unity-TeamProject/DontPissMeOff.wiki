# 📌 Guide

## 📗GuideData.cs

- **``class GuideData : ScriptableObject``**
  - 가이드 콘텐츠 리스트를 포함한 데이터 컨테이너 입니다.

- **``class GuideContent``**
  - 가이드의 내용과, 가이드 타입 토글을 담은 클래스 입니다.
  - Odin Inspector Asset을 위해 각 타입은 클래스로 구현이 되어 있습니다.

- **``class WaitInput``**
  - 특정 인풋을 받아야 하는 타입의 가이드 속성들을 담은 클래스 입니다.

- **``class WaitTime``**
  - 일반적인 타입의 가이드 속성들을 담은 클래스 입니다.


## 📗GuideController.cs

- **``void SetGuideContent(GuideData guideData)``**
  - 가이드 데이터를 큐에 담습니다.

- **``void StartGuide(GuideData guideData, bool withPause = true)``**
  - 가이드를 셋팅하고 StartGuideCoroutine을 시작시킵니다.

- **``IEnumerator StartGuideCoroutine(bool withPause)``**
  - 셋팅된 가이드를 재생하는 코루틴입니다.
  - 큐의 데이터를 차례대로 Dequeue 하여 UI를 업데이트 합니다.
  - 매개변수로 withPause를 True로 전달 할 시 게임 일시정지와 함께 가이드가 재생됩니다.

- **``IEnumerator WaitForInput(KeyCode keyCode, float afterWaitTime)``**
  - 특정 인풋 입력이 필요한 가이드일 시, 해당 인풋이 들어오기 전 까지 대기를 하는 코루틴 입니다.
  - 인풋 입력 이후 afterWaitTime 만큼 대기를 합니다.

- **``IEnumerator WaitForTime(float waitTime)``**
  - 가이드 재생 후 waitTime 만큼 대기를 걸어주는 코루틴 입니다.