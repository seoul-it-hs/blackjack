# Seoul.It.Blackjack.Client 사용 가이드 (학생용)

이 문서는 `Seoul.It.Blackjack.Client`를 처음 쓰는 학생을 위한 실전 안내서입니다.

핵심 목표:

1. Client SDK가 무엇을 해 주는지 이해하기
2. 연결 -> 입장 -> 플레이 흐름을 코드로 익히기
3. `dealerKey`와 `PlayerId`를 확실히 구분하기
4. `GameState`를 읽고 UI/로직에 반영하기

---

## 1. Client SDK가 무엇인가?

`Seoul.It.Blackjack.Client`는 서버와의 SignalR 통신을 쉽게 쓰게 해 주는 C# 라이브러리입니다.

쉽게 말하면:

- 서버 연결
- 게임 입장
- Hit/Stand 요청
- 상태/오류 이벤트 수신

을 복잡한 네트워크 코드 대신 함수(메서드) 호출로 처리하게 해 줍니다.

---

## 2. 가장 먼저 알아야 할 점

이 SDK는 자동으로 입장하지 않습니다.

반드시 아래 순서를 지켜야 합니다.

1. `ConnectAsync(url)`
2. `JoinAsync(name, dealerKey)`
3. 게임 명령 호출 (`StartRoundAsync`, `HitAsync`, `StandAsync`)

---

## 3. 기본 사용 코드

```csharp
using Seoul.It.Blackjack.Client;
using Seoul.It.Blackjack.Core.Contracts;

BlackjackClient client = new();

client.StateChanged += OnStateChanged;
client.Error += OnError;

await client.ConnectAsync("https://localhost:5001/blackjack");
await client.JoinAsync("학생1", dealerKey: null);

await client.HitAsync();

await client.DisposeAsync();

void OnStateChanged(GameState state)
{
    Console.WriteLine($"Phase={state.Phase}, Status={state.StatusMessage}");
}

void OnError(string code, string message)
{
    Console.WriteLine($"ERROR {code}: {message}");
}
```

---

## 4. 함수 (메서드) 빠른 표

| 함수 (메서드) | 설명 |
|---|---|
| `ConnectAsync(url)` | 서버 허브에 연결 |
| `JoinAsync(name, dealerKey)` | 게임 방 입장 |
| `LeaveAsync()` | 게임 방 퇴장 |
| `StartRoundAsync()` | 라운드 시작 요청 |
| `HitAsync()` | 카드 한 장 더 받기 요청 |
| `StandAsync()` | 턴 종료 요청 |
| `DisposeAsync()` | 연결/자원 정리 |

이벤트:

| 이벤트 | 설명 |
|---|---|
| `StateChanged` | 서버가 최신 `GameState`를 보낼 때 호출 |
| `Error` | 서버가 오류 코드/메시지를 보낼 때 호출 |

---

## 5. `dealerKey`와 `PlayerId`는 완전히 다르다

학생이 가장 많이 헷갈리는 핵심입니다.

### 5-1. 차이 한눈에 보기

| 항목 | `dealerKey` | `PlayerId` |
|---|---|---|
| 역할 | "딜러로 입장할 권한 확인"용 입력값 | 서버가 플레이어를 구분하는 고유 ID |
| 누가 정함 | 사용자(입력) | 서버(내부 생성/관리) |
| 언제 쓰나 | `JoinAsync` 호출 시 | 상태 판별(딜러/현재 턴/플레이어 매칭) |
| 중복 가능? | 가능(같은 키를 여러 명이 시도 가능) | 불가능(고유) |
| 보안 의미 | 인증 시도 값 | 식별자 값 |

### 5-2. 꼭 기억할 문장

- `dealerKey`는 "딜러 시도 키"입니다.
- `PlayerId`는 "진짜 플레이어 신분증"입니다.
- 둘은 같은 역할이 아닙니다.

---

## 6. `GameState` 완전 분석 (핵심)

`GameState`는 "지금 게임의 전체 상태 스냅샷"입니다.

### 6-1. 필드별 의미

| 필드 | 의미 | 화면에서 주로 하는 일 |
|---|---|---|
| `Phase` | 게임 단계 (`Idle`, `InRound`) | 버튼 활성/비활성, 라운드 상태 표시 |
| `Players` | 플레이어 상태 목록 | 카드/점수/결과 렌더링 |
| `DealerPlayerId` | 딜러의 `PlayerId` | 딜러 배지 표시 |
| `CurrentTurnPlayerId` | 현재 턴 플레이어의 `PlayerId` | 현재 턴 강조 |
| `StatusMessage` | 안내 문구 | 상단 상태 텍스트 표시 |

### 6-2. `Players` 안의 각 필드

| 필드 | 의미 |
|---|---|
| `PlayerId` | 고유 식별자 |
| `Name` | 화면 표시용 이름 |
| `IsDealer` | 딜러 여부 |
| `Cards` | 손패 카드 목록 |
| `Score` | 현재 점수 |
| `TurnState` | `Playing`, `Standing`, `Busted` |
| `Outcome` | `None`, `Win`, `Lose`, `Tie` |

### 6-3. 상태 흐름 이해

1. 입장 후 대기: `Phase = Idle`
2. 딜러가 시작: `Phase = InRound`
3. 턴 이동: `CurrentTurnPlayerId`가 바뀜
4. 라운드 종료: 결과 계산 후 다시 `Idle`

핵심:

- UI/로직의 기준은 `StatusMessage` 문장보다 구조화된 필드(`Phase`, `CurrentTurnPlayerId`)입니다.

---

## 7. 오류 처리 패턴

오류는 정상입니다. 게임 규칙 위반이나 순서 오류에서 자주 발생합니다.

예:

- `NOT_JOINED`
- `NOT_YOUR_TURN`
- `GAME_NOT_INROUND`

추천 패턴:

```csharp
private readonly List<string> _errors = new();

void OnError(string code, string message)
{
    _errors.Insert(0, $"{code}: {message}");
    if (_errors.Count > 10)
    {
        _errors.RemoveAt(_errors.Count - 1);
    }
}
```

---

## 8. DI(의존성 주입) 초심자 설명: 싱글톤/스코프

DI(의존성 주입)는 필요한 객체를 직접 `new`하지 않고, 등록된 객체를 받아 쓰는 방식입니다.

### 8-1. 생명 주기 쉬운 비유

- 싱글톤 (Singleton): 반 전체가 함께 쓰는 공용 사물함 (앱 전체 1개)
- 스코프 (Scoped): 수업 시간마다 새로 받는 활동지 (요청/회차 단위)
- 트랜지언트 (Transient): 필요할 때마다 새 연필 하나 (호출마다 새 객체)

### 8-2. 언제 무엇을 쓰나?

- 상태를 공유해야 하면 싱글톤
- 요청 단위로 분리해야 하면 스코프
- 가볍고 매번 새로 써도 되면 트랜지언트

주의:

- 게임 세션 상태를 무심코 싱글톤으로 두면 사용자 간 상태가 섞일 수 있습니다.

---

## 9. 초심자 실수 모음

실수 1:

- `ConnectAsync` 없이 `JoinAsync`부터 호출

해결:

- 항상 연결 후 입장 순서를 지킵니다.

실수 2:

- 이름(`Name`)으로 플레이어를 식별

해결:

- 식별은 `PlayerId` 기준으로 합니다.

실수 3:

- 로컬 UI 값만 바꾸고 서버 상태가 바뀌었다고 착각

해결:

- 서버 명령 함수(메서드)를 호출하고 `StateChanged`로 갱신된 상태를 받습니다.

---

## 10. 체크리스트

1. `ConnectAsync -> JoinAsync` 순서를 설명할 수 있는가?
2. `dealerKey`와 `PlayerId` 차이를 표 없이 말할 수 있는가?
3. `GameState` 5개 핵심 필드를 설명할 수 있는가?
4. 오류 이벤트를 저장/표시하는 코드를 직접 쓸 수 있는가?
5. `StatusMessage` 대신 구조 필드로 로직 판단하는 이유를 설명할 수 있는가?

---

## 11. 한 줄 요약

Client SDK는 "서버 통신을 쉽게 해 주는 도구"이고,  
게임 판단의 기준은 항상 서버가 보낸 `GameState`입니다.
