# Seoul IT Blackjack

이 저장소는 C#을 처음 배우는 학생이

- 실시간 게임 서버 구조를 이해하고
- `Seoul.It.Blackjack.Client`를 직접 사용하고
- 코드로 C# 문법을 익히는 것을 목표로 만든 학습형 프로젝트입니다.

## 문서 안내

아래 5개 문서를 순서대로 읽는 것을 권장합니다.

1. `docs/01_web_tech_basics_for_students.md` (REST API / WebSocket / SignalR 기초)
2. `docs/02_csharp_basics_for_students.md` (C# 문법 기초)
3. `docs/03_project_guide.md` (프로젝트 전체 구조)
4. `docs/04_client_guide.md` (`Seoul.It.Blackjack.Client` 실사용)
5. `docs/05_frontend_guide.md` (웹/유니티/모바일에서 `GameState`로 UI 그리는 방법)

## 빠른 실행

백엔드 실행:

```powershell
dotnet run --project src/Seoul.It.Blackjack.Backend
```

프론트엔드 실행:

```powershell
dotnet run --project src/Seoul.It.Blackjack.Frontend
```

테스트 실행:

```powershell
dotnet test src/Seoul.It.Blackjack.Backend.Tests
dotnet test src/Seoul.It.Blackjack.Frontend.Tests
```

## 한 줄 요약

블랙잭 게임을 만들면서 C# 문법과 실시간 통신(SignalR)을 함께 배우는 프로젝트입니다.
