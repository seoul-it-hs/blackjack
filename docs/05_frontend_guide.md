# 프론트엔드 가이드 (초심자용, 신규 프로젝트 기준)

이 문서는 **새로 만든 프론트엔드 프로젝트**에서 `GameState`로 UI를 표시하는 방법을 설명합니다.

핵심 목표:

1. `GameState`를 UI로 옮기는 공통 규칙 이해
2. 웹(브라우저 JS), Blazor(C#), 유니티에서 구현 방식 구분
3. 초심자가 헷갈리는 포인트(`_errors`, `ConcurrentQueue`)까지 이해

---

## 1. 먼저 꼭 구분할 것: 웹 종류

같은 "웹 프론트엔드"라도 실행 환경이 다르면 도구가 달라집니다.

| 환경 | 주 실행 언어 | Client SDK(`Seoul.It.Blackjack.Client`) 직접 사용 |
|---|---|---|
| 브라우저 웹 (React/Vue/순수 JS) | JavaScript/TypeScript | 불가 |
| Blazor 웹 | C# | 가능 |

핵심:

- 브라우저 JS 웹은 SignalR JS 라이브러리 사용
- Blazor는 C# Client SDK 사용 가능

---

## 2. `GameState`를 쉬운 말로

`GameState`는 "지금 게임이 어떤 상태인지 한 장으로 보여 주는 상태 카드"입니다.

| 필드 | 의미 | UI에서 하는 일 |
|---|---|---|
| `Phase` | 라운드 단계 (`Idle`, `InRound`) | 버튼 활성/비활성 |
| `Players` | 플레이어 목록 | 카드/점수/결과 표시 |
| `DealerPlayerId` | 딜러 ID | 딜러 배지 표시 |
| `CurrentTurnPlayerId` | 현재 턴 ID | 현재 턴 강조 표시 |
| `StatusMessage` | 안내 문구 | 상단 상태 텍스트 표시 |

중요:

- 화면의 정답은 항상 서버가 보낸 `GameState`
- 로컬 변수는 화면 표시용 복사본

---

## 3. 플랫폼 공통 공식

1. 최신 상태 변수 1개 준비 (`latestState` 또는 `_state`)
2. 상태 이벤트 수신 (`OnStateChanged`)
3. 상태가 오면 변수 교체
4. `RenderUI/ApplyUI` 한 함수(메서드)에서 화면 반영
5. 버튼은 서버 명령만 전송 (`Hit`, `Stand`)
6. 오류 이벤트(`OnError`)는 별도 목록으로 표시

---

## 4. 웹 섹션

### 4-1. 브라우저 JS 웹 (React/Vue/순수 JS)

#### 개념 코드

```typescript
import * as signalR from "@microsoft/signalr";

type GameState = {
  phase: "Idle" | "InRound";
  statusMessage: string;
  dealerPlayerId: string;
  currentTurnPlayerId: string;
  players: Array<{
    playerId: string;
    name: string;
    isDealer: boolean;
    score: number;
    turnState: "Playing" | "Standing" | "Busted";
    outcome: "None" | "Win" | "Lose" | "Tie";
    cards: Array<{ suit: string; rank: string }>;
  }>;
};

let latestState: GameState | null = null;
const errors: string[] = [];

const connection = new signalR.HubConnectionBuilder()
  .withUrl("https://localhost:5001/blackjack")
  .withAutomaticReconnect()
  .build();

connection.on("OnStateChanged", (state: GameState) => {
  latestState = state;
  renderUI(state);
});

connection.on("OnError", (code: string, message: string) => {
  errors.unshift(`${code}: ${message}`);
  if (errors.length > 10) errors.pop();
  renderErrors(errors);
});

async function connectAndJoin() {
  await connection.start();
  await connection.invoke("Join", "학생1", null);
}

function renderUI(state: GameState) {
  phaseText.textContent = state.phase;
  statusText.textContent = state.statusMessage;

  const canHitOrStand = state.phase === "InRound";
  hitButton.disabled = !canHitOrStand;
  standButton.disabled = !canHitOrStand;

  renderPlayers(state.players, state.dealerPlayerId);
}

async function onHitClick() {
  await connection.invoke("Hit");
}

async function onStandClick() {
  await connection.invoke("Stand");
}
```

#### 왜 Client SDK를 안 쓰나?

- `Seoul.It.Blackjack.Client`는 C# 라이브러리(DLL)입니다.
- 브라우저는 JS/TS를 실행합니다.
- 그래서 브라우저 웹은 JS SignalR 클라이언트를 사용해야 합니다.

---

### 4-2. Blazor (C# 웹, Client SDK 사용)

#### 개념 코드

```razor
@page "/table"
@implements IAsyncDisposable
@using Seoul.It.Blackjack.Client
@using Seoul.It.Blackjack.Core.Contracts
@inject NavigationManager Navigation

<h3>Blackjack Table</h3>

@if (_state is null)
{
    <p>연결 중...</p>
}
else
{
    <p>단계: @_state.Phase</p>
    <p>상태: @_state.StatusMessage</p>
    <button @onclick="HitAsync" disabled="@(!CanHitOrStand)">Hit</button>
    <button @onclick="StandAsync" disabled="@(!CanHitOrStand)">Stand</button>
}

@if (_errors.Count > 0)
{
    <ul>
        @foreach (string e in _errors)
        {
            <li>@e</li>
        }
    </ul>
}

@code {
    private readonly BlackjackClient _client = new();
    private GameState? _state;

    // 화면에 보여줄 오류 기록(최신순)
    private readonly List<string> _errors = new();

    private bool CanHitOrStand =>
        _state is not null &&
        _state.Phase == GamePhase.InRound;

    protected override async Task OnInitializedAsync()
    {
        _client.StateChanged += OnStateChanged;
        _client.Error += OnError;

        string hubUrl = Navigation.ToAbsoluteUri("/blackjack").ToString();
        await _client.ConnectAsync(hubUrl);
        await _client.JoinAsync("학생1", dealerKey: null);
    }

    private Task HitAsync() => _client.HitAsync();
    private Task StandAsync() => _client.StandAsync();

    private void OnStateChanged(GameState state)
    {
        _state = state;
        _ = InvokeAsync(StateHasChanged);
    }

    private void OnError(string code, string message)
    {

        // 최신 오류를 맨 위에 추가
        _errors.Insert(0, $"{code}: {message}");

        // 화면이 너무 길어지지 않게 최근 10개만 유지
        if (_errors.Count > 10)
        {
            _errors.RemoveAt(_errors.Count - 1);
        }

        _ = InvokeAsync(StateHasChanged);
    }

    public async ValueTask DisposeAsync()
    {
        _client.StateChanged -= OnStateChanged;
        _client.Error -= OnError;
        await _client.DisposeAsync();
    }
}
```

#### `_errors`는 왜 필요한가?

- 버튼이 실패했을 때 이유를 바로 확인하려고 필요합니다.
- 예: `NOT_YOUR_TURN`, `GAME_NOT_INROUND`
- 오류를 저장하면 "왜 안 됐는지"를 학생이 스스로 확인할 수 있습니다.

정리:

1. 최신 오류를 위로 올려서 보기 쉽게 함
2. 10개 제한으로 화면 과밀 방지
3. 디버깅 학습 자료로 활용 가능

---

## 5. 유니티 섹션

### 5-1. 유니티 개념 코드 (Client SDK 사용)

```csharp
using System.Collections.Concurrent;
using System.Collections.Generic;
using Seoul.It.Blackjack.Client;
using Seoul.It.Blackjack.Core.Contracts;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public sealed class TableUIController : MonoBehaviour
{
    [SerializeField] private TMP_Text phaseText = default!;
    [SerializeField] private TMP_Text statusText = default!;
    [SerializeField] private Button hitButton = default!;
    [SerializeField] private Button standButton = default!;

    private readonly BlackjackClient _client = new();

    // 서버에서 들어온 상태를 잠깐 모아 두는 대기 줄(큐)
    private readonly ConcurrentQueue<GameState> _pendingStates = new();

    private GameState? _state;

    private async void Start()
    {
        hitButton.onClick.AddListener(OnHitClicked);
        standButton.onClick.AddListener(OnStandClicked);

        _client.StateChanged += OnStateChanged;
        _client.Error += OnError;

        await _client.ConnectAsync("https://localhost:5001/blackjack");
        await _client.JoinAsync("학생1", dealerKey: null);
    }

    private void Update()
    {

        // 메인 루프에서 상태를 하나 꺼내 UI에 반영
        if (_pendingStates.TryDequeue(out var next))
        {
            _state = next;
            ApplyUI(next);
        }
    }

    private void OnStateChanged(GameState state)
    {
        _pendingStates.Enqueue(state);
    }

    private void ApplyUI(GameState state)
    {
        phaseText.text = state.Phase.ToString();
        statusText.text = state.StatusMessage;

        bool canHitOrStand = state.Phase == GamePhase.InRound;
        hitButton.interactable = canHitOrStand;
        standButton.interactable = canHitOrStand;

        RenderPlayers(state.Players, state.DealerPlayerId);
    }

    private async void OnHitClicked()
    {
        await _client.HitAsync();
    }

    private async void OnStandClicked()
    {
        await _client.StandAsync();
    }

    private void OnError(string code, string message)
    {
        Debug.LogWarning($"{code}: {message}");
    }

    private void RenderPlayers(IReadOnlyList<PlayerState> players, string dealerPlayerId)
    {
    }

    private void OnDestroy()
    {
        hitButton.onClick.RemoveListener(OnHitClicked);
        standButton.onClick.RemoveListener(OnStandClicked);
        _client.StateChanged -= OnStateChanged;
        _client.Error -= OnError;
        _ = _client.DisposeAsync();
    }
}
```

### 5-2. `ConcurrentQueue<GameState>`는 왜 필요한가?

`ConcurrentQueue`는 "상태를 잠깐 줄 세워 두는 자료구조"입니다.

왜 필요할까?

- 상태 이벤트는 비동기적으로 들어옵니다.
- UI 변경은 `Update` 흐름에서 한 번에 처리하는 게 안전합니다.
- 그래서 `OnStateChanged`에서는 큐에 넣고, `Update`에서 꺼내 그립니다.

핵심 흐름:

1. `OnStateChanged` -> `Enqueue`
2. `Update` -> `TryDequeue`
3. `ApplyUI` -> 실제 화면 반영

---

## 6. 자주 하는 실수

실수 1:

- 버튼 클릭 시 로컬 점수부터 바꿈

올바른 방법:

- 버튼은 서버 명령만 보내고, 상태는 `OnStateChanged`로만 갱신

실수 2:

- JS 웹에서 C# Client SDK를 직접 사용하려고 함

올바른 방법:

- JS 웹: JS SignalR
- Blazor/유니티: C# Client SDK

실수 3:

- 오류를 화면에 안 보여 줌

올바른 방법:

- `_errors` 또는 로그 영역을 둬서 실패 이유를 학생이 볼 수 있게 함

---

## 7. 모바일 섹션 (참고)

모바일(안드로이드/iOS/Flutter/React Native)도 원리는 같습니다.

- 최신 상태 변수 1개 유지
- 상태 이벤트 수신 시 상태 교체
- `render` 함수(메서드)에서만 UI 반영
- 버튼은 서버 명령만 전송
- 오류는 목록으로 저장해 표시

모바일에서도 핵심은 동일합니다.

- 로컬 점수/턴을 임의로 바꾸지 않기
- 서버가 보낸 `GameState`만 기준으로 화면 그리기

---

## 8. 플랫폼 공통 UI 규칙

웹/Blazor/유니티/모바일 모두 아래 규칙을 같이 씁니다.

1. `Phase != InRound`이면 Hit/Stand 비활성
2. `Players` 목록을 기준으로 카드/점수/결과 렌더링
3. `DealerPlayerId`와 `PlayerId` 비교로 딜러 표식 표시
4. `CurrentTurnPlayerId`는 현재 턴 강조 표시용으로 사용
5. `StatusMessage`는 안내 문구, 로직은 구조 필드 기준으로 판단

---

## 9. 학생 체크리스트

1. 내 코드에서 최신 상태 변수 이름을 말할 수 있는가?
2. 상태 수신 함수(메서드)와 화면 렌더 함수(메서드)를 구분할 수 있는가?
3. Hit/Stand 활성 조건을 `Phase` 기준으로 설명할 수 있는가?
4. 오류를 숨기지 않고 목록으로 표시하고 있는가?
5. 종료 시 이벤트 해제를 하고 있는가?

---

## 10. 최종 요약

플랫폼이 달라도 원리는 같습니다.

- **서버가 보낸 `GameState`만 믿고 UI를 그린다.**
- **버튼은 서버 명령만 보낸다.**
- **오류는 숨기지 말고 보여 준다.**
