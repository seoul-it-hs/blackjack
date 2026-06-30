# C# 문법 완전 입문 (학생용)

이 문서는 C#을 처음 배우는 학생을 위한 문법 교재입니다.

중요 원칙:

1. 문법 이름만 외우지 않습니다.
2. "왜 이 문법이 필요한지"를 먼저 이해합니다.
3. "나쁜 예 / 좋은 예" 코드를 비교해서 실수를 줄입니다.

이 문서의 모든 문법은 같은 기준으로 설명합니다.

- 설명
- 왜 사용?
- 다른 개념과 차이
- 기본 예시
- 실수 예시 (나쁜 예)
- 올바른 예시 (좋은 예)

---

## 1. 네임스페이스 (namespace)

설명:

- 네임스페이스는 코드의 "주소"입니다.
- 같은 이름의 클래스가 있어도 주소가 다르면 구분할 수 있습니다.

왜 사용?

- 프로젝트가 커지면 이름 충돌이 자주 발생합니다.
- 네임스페이스는 이름 충돌을 줄여 줍니다.

다른 개념과 차이:

- 폴더: 파일 정리 기준
- 네임스페이스: 코드 이름 구분 기준

기본 예시:

```csharp
namespace School.Blackjack.Domain;

public class Player
{
}
```

실수 예시 (나쁜 예):

```csharp
// 네임스페이스 없이 클래스만 작성
public class Player
{
}
```

올바른 예시 (좋은 예):

```csharp
namespace School.Blackjack.Domain;

public class Player
{
}
```

---

## 2. 클래스 (class)와 객체 (object)

설명:

- 클래스는 설계도입니다.
- 객체는 설계도로 실제 만든 값입니다.

왜 사용?

- 같은 구조를 여러 번 재사용할 수 있습니다.

다른 개념과 차이:

- `class`: 참조형(reference type)
- `struct`: 값형(value type)

기본 예시:

```csharp
public class Player
{
    public string Name { get; set; } = string.Empty;
}

Player p = new Player();
p.Name = "민수";
```

실수 예시 (나쁜 예):

```csharp
Player p;
p.Name = "민수"; // new 없이 사용
```

올바른 예시 (좋은 예):

```csharp
Player p = new Player();
p.Name = "민수";
```

---

## 3. 변수 (variable)와 자료형 (type)

설명:

- 변수는 값을 담는 상자입니다.
- 자료형은 상자에 어떤 값을 담을지 정하는 규칙입니다.

왜 사용?

- 자료형이 정확해야 계산이 안전합니다.

다른 개념과 차이:

- `int`: 정수
- `double`: 소수
- `string`: 문자열
- `bool`: 참/거짓

기본 예시:

```csharp
int score = 21;
double ratio = 0.5;
string playerName = "지우";
bool isDealer = false;
```

실수 예시 (나쁜 예):

```csharp
string score = "21";
int next = score + 1; // 문자열과 숫자를 섞어 계산
```

올바른 예시 (좋은 예):

```csharp
int score = 21;
int next = score + 1;
```

---

## 4. 연산자 (operator)

설명:

- 연산자는 값을 계산하거나 비교하는 기호입니다.

왜 사용?

- 조건문, 반복문, 점수 계산에서 매번 사용합니다.

다른 개념과 차이:

- `=`: 대입
- `==`: 비교
- `&&`: 그리고(and)
- `||`: 또는(or)

기본 예시:

```csharp
int score = 20;
bool canHit = score < 21;
```

실수 예시 (나쁜 예):

```csharp
int score = 21;
if (score = 21) // 비교가 아니라 대입
{
    Console.WriteLine("Blackjack");
}
```

올바른 예시 (좋은 예):

```csharp
int score = 21;
if (score == 21)
{
    Console.WriteLine("Blackjack");
}
```

---

## 5. 조건문 (if / else)

설명:

- 조건에 따라 다른 코드를 실행하는 문법입니다.

왜 사용?

- 게임은 상황마다 처리 방식이 다릅니다.

다른 개념과 차이:

- `if`: 분기가 적을 때 단순
- `switch`: 경우의 수가 많을 때 읽기 쉬움

기본 예시:

```csharp
if (score > 21)
{
    Console.WriteLine("BUST");
}
else
{
    Console.WriteLine("계속 진행");
}
```

실수 예시 (나쁜 예):

```csharp
if (score > 21)
    Console.WriteLine("BUST");
    Console.WriteLine("게임 종료"); // 의도와 다르게 항상 실행
```

올바른 예시 (좋은 예):

```csharp
if (score > 21)
{
    Console.WriteLine("BUST");
    Console.WriteLine("게임 종료");
}
```

---

## 6. 반복문 (for / foreach / while)

설명:

- 같은 작업을 여러 번 실행할 때 쓰는 문법입니다.

왜 사용?

- 플레이어 목록, 카드 목록처럼 반복 데이터가 많기 때문입니다.

다른 개념과 차이:

- `for`: 인덱스가 필요할 때
- `foreach`: 목록을 순회만 할 때
- `while`: 조건이 참인 동안 반복

기본 예시:

```csharp
List<string> players = new() { "민수", "지우", "서연" };

foreach (string name in players)
{
    Console.WriteLine(name);
}
```

실수 예시 (나쁜 예):

```csharp
List<string> players = new() { "민수", "지우" };

foreach (string name in players)
{
    players.Add("새플레이어"); // 순회 중 수정
}
```

올바른 예시 (좋은 예):

```csharp
List<string> players = new() { "민수", "지우" };
List<string> toAdd = new() { "새플레이어" };

players.AddRange(toAdd);

foreach (string name in players)
{
    Console.WriteLine(name);
}
```

---

## 7. 배열 (array)과 리스트 (List)

설명:

- 둘 다 여러 값을 순서대로 담는 자료구조입니다.
- 차이는 크기 변경 가능 여부입니다.

왜 사용?

- 카드 묶음, 플레이어 목록 같은 데이터 묶음을 처리할 때 필수입니다.

다른 개념과 차이:

- 배열: 길이 고정
- 리스트: 길이 가변
- 배열 길이: `Length`
- 리스트 길이: `Count`

기본 예시:

```csharp
string[] fixedPlayers = new string[2];
fixedPlayers[0] = "민수";
fixedPlayers[1] = "지우";

List<string> dynamicPlayers = new();
dynamicPlayers.Add("민수");
dynamicPlayers.Add("지우");
dynamicPlayers.Add("서연");
```

실수 예시 (나쁜 예):

```csharp
string[] arr = { "A", "B" };
arr[2] = "C"; // 범위 초과
```

올바른 예시 (좋은 예):

```csharp
List<string> list = new() { "A", "B" };
list.Add("C");
```

---

## 8. 함수 (메서드, method)

설명:

- 반복되는 작업을 이름 붙여 묶는 실행 단위입니다.

왜 사용?

- 중복 코드를 줄이고 읽기 쉽게 만듭니다.

다른 개념과 차이:

- 함수/메서드는 거의 같은 뜻입니다.
- C# 클래스 내부 함수는 보통 메서드라고 부릅니다.

기본 예시:

```csharp
public int Add(int a, int b)
{
    return a + b;
}
```

실수 예시 (나쁜 예):

```csharp
public int Add(int a, int b)
{
    Console.WriteLine(a + b); // 반환값 없음
}
```

올바른 예시 (좋은 예):

```csharp
public int Add(int a, int b)
{
    return a + b;
}
```

---

## 9. 매개변수 (parameter)와 인자 (argument)

설명:

- 매개변수는 함수 선언부 변수입니다.
- 인자는 함수를 호출할 때 실제로 넣는 값입니다.

왜 사용?

- 같은 함수(메서드)를 다양한 값으로 재사용할 수 있습니다.

다른 개념과 차이:

- parameter: 선언 위치
- argument: 호출 위치

기본 예시:

```csharp
public void PrintName(string name) // name은 parameter
{
    Console.WriteLine(name);
}

PrintName("민수"); // "민수"는 argument
```

실수 예시 (나쁜 예):

```csharp
PrintName(); // 필요한 인자를 안 넣음
```

올바른 예시 (좋은 예):

```csharp
PrintName("민수");
```

---

## 10. 속성 (프로퍼티, property)

설명:

- 필드를 안전하게 읽고 쓰게 해 주는 문법입니다.

왜 사용?

- 잘못된 값을 막고, 접근 방식을 통제할 수 있습니다.

다른 개념과 차이:

- 필드(field): 데이터 저장 공간
- 속성(프로퍼티): 데이터 접근 통로

기본 예시:

```csharp
private int _score;

public int Score
{
    get => _score;
    set
    {
        _score = value < 0 ? 0 : value;
    }
}
```

실수 예시 (나쁜 예):

```csharp
public int Score
{
    get => Score; // 자기 자신 호출
    set => Score = value; // 자기 자신 호출
}
```

올바른 예시 (좋은 예):

```csharp
private int _score;

public int Score
{
    get => _score;
    set => _score = value;
}
```

---

## 11. 생성자 (constructor)

설명:

- 객체가 만들어질 때 한 번 자동 실행되는 함수(메서드)입니다.

왜 사용?

- 객체 생성 시 필수 값을 강제할 수 있습니다.

다른 개념과 차이:

- 일반 함수는 직접 호출
- 생성자는 `new`와 함께 자동 호출

기본 예시:

```csharp
public class Player
{
    public string Name { get; }

    public Player(string name)
    {
        Name = name;
    }
}
```

실수 예시 (나쁜 예):

```csharp
public class Player
{
    public string Name { get; }
}

Player p = new Player(); // 이름을 넣을 수 없음
```

올바른 예시 (좋은 예):

```csharp
Player p = new Player("민수");
```

---

## 12. 접근 제한자 (public / private / protected)

설명:

- 코드 접근 범위를 정하는 문법입니다.

왜 사용?

- 내부 데이터가 함부로 바뀌는 것을 막기 위해서입니다.

다른 개념과 차이:

- `public`: 어디서나 접근
- `private`: 클래스 내부에서만 접근
- `protected`: 상속 관계에서 접근

기본 예시:

```csharp
public class Player
{
    private int _score;

    public void AddScore(int value)
    {
        _score += value;
    }
}
```

실수 예시 (나쁜 예):

```csharp
public class Player
{
    public int Score; // 외부에서 마음대로 수정 가능
}
```

올바른 예시 (좋은 예):

```csharp
public class Player
{
    private int _score;

    public int Score => _score;
}
```

---

## 13. 인터페이스 (interface)

설명:

- "반드시 구현해야 하는 기능 목록"입니다.

왜 사용?

- 구현을 교체하기 쉽고 테스트가 쉬워집니다.

다른 개념과 차이:

- 클래스: 실제 코드 포함
- 인터페이스: 약속 중심

기본 예시:

```csharp
public interface INotifier
{
    void Notify(string message);
}

public class ConsoleNotifier : INotifier
{
    public void Notify(string message)
    {
        Console.WriteLine(message);
    }
}
```

실수 예시 (나쁜 예):

```csharp
public class ConsoleNotifier : INotifier
{
    // Notify 미구현
}
```

올바른 예시 (좋은 예):

```csharp
public class ConsoleNotifier : INotifier
{
    public void Notify(string message)
    {
        Console.WriteLine(message);
    }
}
```

---

## 14. 열거형 (enum)

설명:

- 정해진 선택지 중 하나만 고르게 하는 타입입니다.

왜 사용?

- 문자열 오타를 줄이고 상태를 명확히 표현할 수 있습니다.

다른 개념과 차이:

- `string` 상태값은 오타 위험
- `enum`은 컴파일 단계에서 검증 가능

기본 예시:

```csharp
public enum GamePhase
{
    Idle,
    InRound
}
```

실수 예시 (나쁜 예):

```csharp
string phase = "inround"; // 오타 가능
```

올바른 예시 (좋은 예):

```csharp
GamePhase phase = GamePhase.InRound;
```

---

## 15. 널 (null)과 널 허용 (nullable)

설명:

- `null`은 "값이 아직 없음"을 뜻합니다.

왜 사용?

- 값이 없을 수 있는 상황을 안전하게 표현하기 위해 사용합니다.

다른 개념과 차이:

- `string`: null 불허(설정에 따라)
- `string?`: null 허용

기본 예시:

```csharp
string? dealerKey = null;

if (dealerKey is null)
{
    Console.WriteLine("일반 플레이어");
}
```

실수 예시 (나쁜 예):

```csharp
string? dealerKey = null;
int len = dealerKey.Length; // null 참조 오류
```

올바른 예시 (좋은 예):

```csharp
string? dealerKey = null;
int len = dealerKey?.Length ?? 0;
```

---

## 16. 비동기 (async / await / Task)

설명:

- 오래 걸리는 작업을 기다리는 동안 프로그램이 멈추지 않게 하는 문법입니다.

왜 사용?

- 서버 연결, API 호출, 파일 읽기 같은 작업은 시간이 걸립니다.

다른 개념과 차이:

- 동기: 순서대로 기다림
- 비동기: 기다리는 동안 다른 작업 가능

기본 예시:

```csharp
public async Task ConnectServerAsync(BlackjackClient client)
{
    await client.ConnectAsync("https://localhost:5001/blackjack");
}
```

실수 예시 (나쁜 예):

```csharp
public async Task ConnectServerAsync(BlackjackClient client)
{
    client.ConnectAsync("https://localhost:5001/blackjack"); // await 누락
}
```

올바른 예시 (좋은 예):

```csharp
public async Task ConnectServerAsync(BlackjackClient client)
{
    await client.ConnectAsync("https://localhost:5001/blackjack");
}
```

---

## 17. 이벤트 (event)

설명:

- 특정 일이 발생했을 때 다른 코드에 알리는 기능입니다.

왜 사용?

- 상태가 바뀔 때 UI를 자동 갱신할 수 있습니다.

다른 개념과 차이:

- 함수 호출: 즉시 실행
- 이벤트: 구독자가 반응

기본 예시:

```csharp
public event Action<string>? MessageReceived;

public void Raise(string message)
{
    MessageReceived?.Invoke(message);
}
```

실수 예시 (나쁜 예):

```csharp
source.MessageReceived += OnMessage;
// 종료 시 해제를 안 함 -> 중복 호출 위험
```

올바른 예시 (좋은 예):

```csharp
source.MessageReceived += OnMessage;

// 화면 종료 시점
source.MessageReceived -= OnMessage;
```

---

## 18. 예외 처리 (try / catch / finally)

설명:

- 실행 중 오류가 발생해도 앱이 완전히 멈추지 않게 처리하는 문법입니다.

왜 사용?

- 네트워크 오류, 파일 오류, 입력 오류는 실제 서비스에서 자주 발생합니다.

다른 개념과 차이:

- `if`: 예상한 분기 처리
- `try/catch`: 실제 오류 처리
- `finally`: 성공/실패와 상관없이 마지막에 실행

기본 예시:

```csharp
try
{
    await client.HitAsync();
}
catch (Exception ex)
{
    Console.WriteLine($"오류: {ex.Message}");
}
finally
{
    Console.WriteLine("요청 처리 종료");
}
```

실수 예시 (나쁜 예):

```csharp
try
{
    await client.HitAsync();
}
catch
{
    // 아무 처리도 안 함
}
```

올바른 예시 (좋은 예):

```csharp
try
{
    await client.HitAsync();
}
catch (Exception ex)
{
    Console.WriteLine($"요청 실패: {ex.Message}");
}
```

---

## 19. 학생 실전 연습

1. `GamePhase` enum을 만들고 `Idle`, `InRound`를 출력해 보세요.
2. `Player` 클래스를 만들고 생성자로 이름을 받게 하세요.
3. `List<string>`에 이름 3개를 넣고 `foreach`로 출력하세요.
4. `ConnectAsync` 호출 코드를 `async/await`로 작성하세요.
5. `try/catch`로 오류 메시지를 리스트에 저장하는 코드를 작성하세요.

---

## 20. 마지막 요약

이 문서의 핵심은 단순합니다.

1. 문법은 외우는 대상이 아니라 문제를 안전하게 푸는 도구입니다.
2. 실수는 당연하므로 나쁜 예/좋은 예를 비교하며 배우면 됩니다.
3. 게임 프로젝트에서는 `비동기`, `이벤트`, `예외 처리`를 반드시 함께 익혀야 합니다.
