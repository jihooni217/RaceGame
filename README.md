# 🐢 RaceGame: 토끼와 거북이

화면을 누를 때마다 거북이가 달려 나가는 2D 경주 게임입니다. 깃발까지 남은 거리를 화면에 보여 줍니다. Unity 2D 수업 실습으로 만들었습니다.

<p>
  <img src="Assets/%ED%86%A0%EB%81%BC.png" height="80" alt="토끼">
  <img src="Assets/%EA%B1%B0%EB%B6%81%EC%9D%B4.png" height="80" alt="거북이">
  <img src="Assets/flag.png" height="80" alt="깃발">
</p>

| | |
|---|---|
| **종류** | 대학 수업 실습 (Unity 2D) |
| **올린 때** | 2025.9 |
| **도구** | Unity 2021.3 LTS, C#, TextMeshPro |

## 규칙

- 화면을 누르면 거북이가 앞으로 튀어 나가고, 그 뒤로 매 프레임 속도가 2%씩 줄어 점점 멈춥니다. 계속 눌러야 계속 달립니다.
- 토끼는 처음 누른 순간부터 같은 속도로 꾸준히 달립니다.
- 화면 위에 거북이와 깃발 사이 남은 거리가 `12.34m`처럼 나오고, 거북이가 깃발을 지나면 `GameOver`가 나옵니다.

## 구현한 것

| 스크립트 | 하는 일 |
|---|---|
| [`truttle.cs`](Assets/Scripts/truttle.cs) | 거북이. 누르면 속도를 0.25로 올리고 매 프레임 0.98을 곱해 줄임 |
| [`rabbit.cs`](Assets/Scripts/rabbit.cs) | 토끼. 처음 누른 뒤 0.2의 같은 속도로 이동 |
| [`GameDirector.cs`](Assets/Scripts/GameDirector.cs) | 깃발과 거북이의 x 좌표 차이를 TextMeshPro 글자로 표시, 지나면 `GameOver` |

화면 빠르기는 60프레임으로 고정했습니다(`Application.targetFrameRate`).

## 실행

1. Unity Hub에서 Unity 2021.3.38f1로 이 폴더를 엽니다.
2. `Assets/Scenes/SampleScene.unity`를 열고 Play를 누릅니다.
