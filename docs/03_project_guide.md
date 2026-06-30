# 프로젝트 안내서

이 문서는 C#을 처음 보는 학생이 이 프로젝트를 전체적으로 이해하도록 돕는 안내서입니다.

## 먼저 읽기

이 문서를 읽기 전에 `docs/01_web_tech_basics_for_students.md`를 먼저 읽어 주세요.
REST API, WebSocket, SignalR를 먼저 이해하면 아래 설명이 훨씬 쉬워집니다.

## 1. 먼저 어려운 단어를 쉬운 말로

- `API`: 프로그램끼리 대화하는 규칙
- `Backend`: 게임의 규칙을 계산하는 서버
- `Frontend`: 사용자가 보는 화면
- `Domain`: 게임 재료 모음(카드, 숫자, 무늬)
- `Contracts`: 서버와 클라이언트가 지키는 약속 모음
- `Core`: `Domain` + `Contracts`를 모은 공통 폴더
- `SignalR`: 서버와 클라이언트가 실시간으로 메시지를 주고받게 해주는 도구

## 2. 프로젝트 구조 한눈에 보기

```text
src/
  Seoul.It.Blackjack.Core
  Seoul.It.Blackjack.Backend
  Seoul.It.Blackjack.Client
  Seoul.It.Blackjack.Frontend
  Seoul.It.Blackjack.Backend.Tests
  Seoul.It.Blackjack.Frontend.Tests
```

## 3. 폴더별 역할

- `src/Seoul.It.Blackjack.Core`
- 모든 프로젝트가 함께 쓰는 공통 데이터와 약속이 들어 있습니다.
- 예: `Card`, `GameState`, `IBlackjackServer`

- `src/Seoul.It.Blackjack.Backend`
- 게임 심판입니다.
- 입장, 퇴장, 턴, 승패를 계산합니다.

- `src/Seoul.It.Blackjack.Client`
- C# 앱에서 서버를 쉽게 호출할 수 있게 만든 SDK입니다.
- `ConnectAsync`, `JoinAsync`, `HitAsync` 같은 함수(메서드)를 제공합니다.

- `src/Seoul.It.Blackjack.Frontend`
- 게임 화면입니다.
- Entry 화면에서 이름을 입력하고, Table 화면에서 게임을 진행합니다.

- `src/Seoul.It.Blackjack.Backend.Tests`
- 서버 규칙이 맞는지 테스트합니다.

- `src/Seoul.It.Blackjack.Frontend.Tests`
- 화면 렌더링과 UI 동작을 테스트합니다.

## 3-1. 각 프로젝트의 .NET 버전

아래 표는 이 저장소의 실제 `.csproj` 기준입니다.

| 프로젝트 | TargetFramework | 왜 이 버전을 썼을까? (초심자용 설명) |
|---|---|---|
| `Seoul.It.Blackjack.Core` | `netstandard2.0` | 공통 계약/모델 라이브러리를 넓은 환경에서 재사용하기 위해 |
| `Seoul.It.Blackjack.Client` | `netstandard2.0` | SDK를 여러 .NET 앱에서 가져다 쓰기 쉽게 하기 위해 |
| `Seoul.It.Blackjack.Backend` | `net8.0` | ASP.NET Core 최신 기능과 성능을 활용하기 위해 |
| `Seoul.It.Blackjack.Frontend` | `net8.0` | Blazor Server와 최신 .NET 기능을 사용하기 위해 |
| `Seoul.It.Blackjack.Backend.Tests` | `net8.0` | 백엔드(`net8.0`)와 같은 런타임에서 정확히 테스트하기 위해 |
| `Seoul.It.Blackjack.Frontend.Tests` | `net8.0` | 프론트엔드(`net8.0`)와 같은 런타임에서 정확히 테스트하기 위해 |

## 3-2. 왜 `netstandard2.0`을 사용했나요?

학생이 많이 헷갈리는 부분이라 쉽게 설명하면:

- `net8.0`은 "최신 스마트폰 전용 앱"에 가깝고
- `netstandard2.0`은 "여러 기기에서 공통으로 되는 규격"에 가깝습니다.

즉, `Core`와 `Client`는 **여러 프로젝트에서 공통으로 쓰는 부품**이라서
호환 범위를 넓히기 좋은 `netstandard2.0`이 잘 맞습니다.

### 한 줄 요약

- `Core`/`Client`: 재사용성과 호환성이 중요해서 `netstandard2.0`
- `Backend`/`Frontend`/`Tests`: 실제 실행 앱이라 `net8.0`

### 장점과 주의점

장점:

- 라이브러리를 더 많은 .NET 환경에서 재사용하기 쉬움

주의점:

- `net8.0` 전용 최신 API를 `Core`/`Client`에서는 바로 쓰기 어려울 수 있음
- 그래서 공통 라이브러리에는 **범용 기능** 위주로 넣는 것이 좋음

## 3-3. Microsoft Learn 인용과 해석

출처:

- https://learn.microsoft.com/ko-kr/dotnet/standard/net-standard?tabs=net-standard-2-0#net-standard-versions

원문(직접 인용):

> "Most general-purpose libraries should not need APIs outside of .NET Standard 2.0."

한국어 번역:

> "대부분의 일반 라이브러리는 .NET Standard 2.0 밖의 기능(API)을 거의 쓰지 않아도 됩니다."

추가 원문(직접 인용):

> "The versions listed here represent the rules that NuGet uses to determine whether a given .NET Standard library is applicable. While NuGet considers .NET Framework 4.6.1 as supporting .NET Standard 1.5 through 2.0, there are several issues with consuming .NET Standard libraries that were built for those versions from .NET Framework 4.6.1 projects. For .NET Framework projects that need to use such libraries, we recommend that you upgrade the project to target .NET Framework 4.7.2 or higher."

한국어 번역:

> "여기 나온 버전 표는, NuGet이 '이 .NET Standard 라이브러리를 이 프로젝트에서 써도 되는지'를 판단할 때 쓰는 기준입니다. NuGet 기준으로는 .NET Framework 4.6.1도 .NET Standard 1.5~2.0을 지원하는 것처럼 보입니다. 하지만 실제로 4.6.1 프로젝트에서 그 라이브러리를 쓰면 문제가 생길 수 있습니다. 그래서 이런 라이브러리를 꼭 써야 한다면, 프로젝트 버전을 .NET Framework 4.7.2 이상으로 올리라고 권장합니다."

핵심 메시지(초심자용 정리):

**대부분의 범용 라이브러리는 .NET Standard 2.0 이외의 API가 필요하지 않으며 .NET Framework는 .NET Standard 2.1을 지원하지 않습니다. .NET Standard 2.0은 모든 최신 플랫폼에서 지원되며, 하나의 대상으로 여러 플랫폼을 지원하는 권장 방법입니다.**

쉬운 해석(학생용):

- 보통 라이브러리는 `.NET Standard 2.0`만으로도 필요한 기능을 거의 다 만들 수 있습니다.
- `.NET Framework`를 쓰는 프로젝트는 `.NET Standard 2.1`을 사용할 수 없습니다.
- 그래서 여러 플랫폼(백엔드, 클라이언트 앱 등)에서 함께 쓸 라이브러리는 `.NET Standard 2.0`으로 만드는 것이 안전하고 추천됩니다.

## 4. 왜 SignalR를 쓸까?

블랙잭은 상태가 자주 바뀝니다.

- 누가 입장했는지
- 지금 누구 턴인지
- 누가 Hit/Stand 했는지
- 라운드가 끝났는지

이 정보가 모든 사용자 화면에 즉시 반영되어야 하므로 실시간 통신이 필요합니다.
그래서 이 프로젝트는 REST API 중심이 아니라 SignalR 중심으로 통신합니다.

짧게 비교하면:

- REST API: 요청할 때마다 물어보는 방식
- WebSocket: 연결을 유지하며 실시간으로 주고받는 방식
- SignalR: WebSocket 기반 실시간 통신을 쉽게 쓰게 해 주는 도구

백엔드에서 허브를 연결하는 코드 예시:

```csharp
app.MapHub<GameSessionHub>(GameSessionHub.Endpoint); // "/blackjack"
```

## 5. 게임이 돌아가는 순서

1. Entry 화면에서 이름(선택: 딜러 키)을 입력합니다.
2. Table 화면에서 서버에 연결합니다.
3. 서버에 입장 요청을 보냅니다.
4. 딜러가 라운드를 시작합니다.
5. 플레이어가 턴마다 Hit 또는 Stand를 선택합니다.
6. 일반 플레이어 턴이 끝나면 딜러가 자동으로 진행됩니다.
7. 라운드 결과를 계산하고 상태가 `Idle`로 돌아갑니다.

## 6. 핵심 파일 지도

- `src/Seoul.It.Blackjack.Backend/Hubs/GameSessionHub.cs`
- SignalR 입구입니다.

- `src/Seoul.It.Blackjack.Backend/Services/GameRoomService.cs`
- 게임 상태를 실제로 바꾸는 핵심 서비스입니다.

- `src/Seoul.It.Blackjack.Backend/Services/Round/RoundEngine.cs`
- 카드 분배, 점수 계산, 결과 계산을 담당합니다.

- `src/Seoul.It.Blackjack.Client/BlackjackClient.cs`
- 클라이언트 SDK 핵심 클래스입니다.

- `src/Seoul.It.Blackjack.Frontend/Services/FrontendGameSession.cs`
- 화면에서 쓰기 쉬운 세션 래퍼입니다.

## 7. 실행 방법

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

## 8. 처음 읽는 학생을 위한 추천 순서

1. `src/Seoul.It.Blackjack.Core/Domain`
2. `src/Seoul.It.Blackjack.Core/Contracts`
3. `src/Seoul.It.Blackjack.Client/BlackjackClient.cs`
4. `src/Seoul.It.Blackjack.Backend/Services/GameRoomService.cs`
5. `src/Seoul.It.Blackjack.Backend/Services/Round/RoundEngine.cs`
6. `src/Seoul.It.Blackjack.Frontend/Pages/Entry.razor`
7. `src/Seoul.It.Blackjack.Frontend/Pages/Table.razor`

## 9. 자주 막히는 질문

Q. REST API도 있는데 왜 SignalR를 써요?

A. REST는 요청할 때마다 한 번씩 물어보는 방식입니다. 게임은 계속 바뀌는 상태를 즉시 보내야 해서 SignalR가 더 적합합니다.

Q. Domain, Contracts가 꼭 분리되어야 하나요?

A. 네. 공통 규칙과 약속을 한 곳에 모아두면 서버/클라이언트/프론트엔드가 같은 기준으로 동작합니다.
