---
layout: page
title: ロングポーリングで待ち受ける
permalink: /networking/long-polling/
---

# ロングポーリングで待ち受ける

[ポーリングで追いつく](/unity-csharp-learning/networking/polling/) では、クライアントが一定の間隔で取得して、サーバーの更新に追いつきました。しかし、間隔を短くすると遅れは減りますが、リクエストが増えます。このページでは、サーバーが更新のあるまで応答を返さずに待たせておく**ロングポーリング**（long polling）を作り、遅れとリクエストの数を両方減らします。

## 学習目標

このページを読み終えると、以下のことができるようになります。

- ハンドラーが応答を返さずに待っている間、クライアントとサーバーがどうなっているかを説明できる
- `TaskCompletionSource<TResult>` で、更新があるまで応答を待たせるハンドラーを書ける
- 待たせる時間に制限を付け、時間切れのときは `204 No Content` を返せる
- Unity で、応答を受け取るたびに次のリクエストを送り、更新を待ち受けられる
- 受け取れない間の更新が失われることを説明できる

## 前提知識

- [ポーリングで追いつく](/unity-csharp-learning/networking/polling/) を読んでいること
- [スレッドを使わずに待つ](/unity-csharp-learning/csharp/async-without-threads/) で、`TaskCompletionSource<TResult>` を学んでいること
- [失敗に備える](/unity-csharp-learning/networking/failure-handling/) で、時間の制限、`destroyCancellationToken`、送り直しを学んでいること

---

## 1. ポーリングの遅れとリクエスト数

ポーリングでは、更新があってもなくても、クライアントが決まった間隔でリクエストを送ります。更新があっても、次のリクエストを送るまで、クライアントには届きません。

```mermaid
sequenceDiagram
    participant C as クライアント
    participant S as サーバー
    C->>S: GET
    S-->>C: 更新なし
    Note over C: 間隔だけ待つ
    C->>S: GET
    S-->>C: 更新なし
    Note over C: 間隔だけ待つ
    Note over S: 更新
    Note over C,S: 次の GET まで届かない
    C->>S: GET
    S-->>C: 更新
```

| 間隔 | 遅れ | 更新がないときのリクエスト（1 分間） |
|---|---|---|
| 1 秒 | 最大 1 秒 | 60 回 |
| 10 秒 | 最大 10 秒 | 6 回 |

遅れを減らそうとするとリクエストが増え、リクエストを減らそうとすると遅れが増えます。[変化がなければ本文を返さない（補足）](/unity-csharp-learning/networking/conditional-get/) でも、減らせたのは本文だけで、リクエストの数は減りませんでした。

ロングポーリングでは、サーバーは、リクエストを受け取っても、更新があるまで応答を返しません。クライアントは、応答を受け取ったら、すぐに次のリクエストを送ります。

```mermaid
sequenceDiagram
    participant C as クライアント
    participant S as サーバー
    C->>S: GET
    Note over S: 更新があるまで<br/>応答を返さない
    Note over S: 更新
    S-->>C: 更新（すぐに届く）
    C->>S: GET（すぐに次を送る）
    Note over S: 次の更新があるまで<br/>応答を返さない
```

更新があった時点で、待たせていたリクエストに応答が返るので、更新はすぐに届きます。更新がない間は、リクエストが 1 つ届いたまま待っているだけで、新しいリクエストは送られません。

---

## 2. 応答を返さずに待つ

サーバーのコンソールに 1 行入力すると、それを通知としてクライアントに届けるサーバーを作ります。

作業用のフォルダーで、新しいプロジェクトを作ります。

```powershell
dotnet new web -n SampleNotificationServer
cd SampleNotificationServer
```

`Program.cs` を次のように書き換えます。

```csharp
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);
WebApplication app = builder.Build();

TaskCompletionSource<string> next = new TaskCompletionSource<string>();

app.MapGet("/notification", async () =>
{
    string text = await next.Task;
    return text;
});

_ = Task.Run(() =>
{
    string? text;
    while ((text = Console.ReadLine()) != null)
    {
        TaskCompletionSource<string> current = next;
        next = new TaskCompletionSource<string>();
        current.SetResult(text);
    }
});

app.Run("http://localhost:8080");
```

### 次の通知を表す Task

`next` は、次に入力される通知を表す `TaskCompletionSource<string>` です。[スレッドを使わずに待つ](/unity-csharp-learning/csharp/async-without-threads/) で学んだとおり、`next.Task` は、`SetResult` を呼ぶまで完了しません。

`GET /notification` のハンドラーは、`next.Task` を `await` で待ちます。通知が入力されるまで、ハンドラーは終わらず、応答も返りません。これまでのハンドラーは、リクエストを受け取るとすぐに応答を返していました。このハンドラーは、リクエストを受け取ったまま、応答を返さずに待ちます。

### 入力を待つ

**書式：[Console.ReadLine メソッド](https://learn.microsoft.com/dotnet/api/system.console.readline)**
```csharp
public static string? ReadLine();
```

`Console.ReadLine` は、コンソールに 1 行入力されるまで待ち、入力された文字列を返します。入力の終わり（ファイルの終わりなど）に達すると、`null` を返します。

`app.Run` は、サーバーを止めるまで戻ってきません。そのため、`app.Run` の前に、`Task.Run` で入力を待つ繰り返しを始めておきます。サーバーは、リクエストを処理しながら、別のスレッドで入力を待ちます。

`Task.Run` の結果を `_ =` で受けているのは、返された `Task` を待たないことを示すためです。`_` は、値を捨てるための書き方です。これがないと、コンパイラーが「この呼び出しを待たない」という警告（CS4014）を出します。

1 行入力されると、次の順に処理します。

1. 今の `next` を `current` に取っておく
2. `next` を新しい `TaskCompletionSource<string>` に入れ替える。これからのリクエストは、次の通知を待つ
3. `current.SetResult(text)` で、取っておいた `Task` を完了させる。この `Task` を待っていたハンドラーが再開し、入力された文字列を応答として返す

ハンドラーは文字列を返すので、応答は `text/plain` になります。

---

## 3. 待っているリクエストを見る

サーバーを起動します。

```powershell
dotnet run
```

別のターミナルを開き、curl を `-v` 付きで送ります。

```powershell
curl.exe -v http://localhost:8080/notification
```

実行結果の例です。ポート番号やバージョンは、環境によって変わります。

```
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Established connection to localhost (::1 port 8080) from ::1 port 54779
* using HTTP/1.x
> GET /notification HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.22.0
> Accept: */*
>
* Request completely sent off
```

`* Request completely sent off` で、リクエストを送り終えています。しかし、応答が届かないので、curl はここで止まったままです。[TCP で送る](/unity-csharp-learning/networking/tcp-send/) で見たとおり、クライアントは、応答が届くまで待つしかありません。接続はつながったままです。

サーバーのターミナルに、次の 1 行を入力して Enter を押します。

```
テスト
```

curl に、すぐに応答が届きます。

```
< HTTP/1.1 200 OK
< Content-Type: text/plain; charset=utf-8
< Date: Wed, 02 Dec 2026 17:30:04 GMT
< Server: Kestrel
< Transfer-Encoding: chunked
<
テスト* Connection #0 to host localhost:8080 left intact
```

### 複数のクライアントを待たせる

ターミナルをもう 1 つ開き、2 つのターミナルで同じ curl を送ります。どちらも応答を待って止まります。

```powershell
curl.exe http://localhost:8080/notification
```

サーバーのターミナルに 1 行入力すると、2 つの curl の両方に同じ通知が届きます。2 つのハンドラーが、同じ `next.Task` を待っていたからです。

ハンドラーは `await` で待っているので、待っている間はスレッドを使っていません。[スレッドを使わずに待つ](/unity-csharp-learning/csharp/async-without-threads/) の `TaskCompletionSource<TResult>` と同じく、待っているクライアントが増えても、スレッドは増えません。

---

## 4. 永遠には待たせない

このサーバーは、通知が入力されるまで、いつまでも応答を返しません。これには問題があります。

curl を 1 つ待たせたまま、サーバーのターミナルで Ctrl+C を押してみます。

```
info: Microsoft.Hosting.Lifetime[0]
      Application is shutting down...
```

と表示されますが、サーバーはすぐには終了しません。ASP.NET Core は、処理中のリクエストが終わるのを待ってから終了するからです。待っていたハンドラーは終わらないので、既定の 30 秒が過ぎてから、接続を切って終了します。curl は、次のエラーで終わります。

```
curl: (56) Recv failure: Connection was reset
```

ほかにも、次のような問題があります。

- クライアントとサーバーの間にある機器（プロキシなど）が、長い間何も流れない接続を切ることがある
- クライアントは、サーバーが待たせているのか、サーバーが応答できなくなっているのかを区別できない

そこで、待たせる時間に制限を付けます。時間が過ぎても通知がなければ、「通知はなかった」という応答を返し、クライアントに送り直してもらいます。

### 時間切れのときは 204 を返す

`app.MapGet("/notification", ...)` を、次のように書き換えます。全体は「7. 完成したコード」を見てください。

```csharp
app.MapGet("/notification", async () =>
{
    try
    {
        string text = await next.Task.WaitAsync(TimeSpan.FromSeconds(20));
        return Results.Text(text);
    }
    catch (TimeoutException)
    {
        return Results.NoContent();
    }
});
```

**書式：[Task\<TResult\>.WaitAsync メソッド](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1.waitasync)**
```csharp
public Task<TResult> WaitAsync(TimeSpan timeout);
```

`WaitAsync` は、元の `Task` が完了するまで待つ `Task` を返します。`timeout` が過ぎても元の `Task` が完了しなければ、`TimeoutException` がスローされます。ここでは、20 秒待っても通知が入力されなければ、`catch` に進みます。

**書式：[Results.NoContent メソッド](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.http.results.nocontent)**
```csharp
public static IResult NoContent();
```

`Results.NoContent` は、**`204 No Content`** の応答を返します。「処理は成功したが、返す本文はない」という意味のステータスコードです。ここでは「待っている間に通知はなかった」ことを表します。

`204` を返す分岐と、通知を返す分岐があるので、通知のほうも、文字列をそのまま返すのではなく、`Results.Text` で返しています。どちらも同じ `IResult` 型になり、1 つのハンドラーから返せます。

### 確かめる

サーバーを Ctrl+C で止めて、起動し直します。`-i` を付けて送り、何も入力せずに待ちます。

```powershell
curl.exe -i http://localhost:8080/notification
```

20 秒たつと、本文のない `204` が返ります。実行結果の例です。

```
HTTP/1.1 204 No Content
Date: Wed, 02 Dec 2026 17:22:07 GMT
Server: Kestrel

```

もう一度送り、20 秒以内に `テスト` と入力すると、これまでどおり、すぐに通知が返ります。

```
HTTP/1.1 200 OK
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 02 Dec 2026 17:22:09 GMT
Server: Kestrel

テスト
```

`Content-Length` が `9` なのは、`テスト` の 3 文字が、UTF-8 でそれぞれ 3 バイトになるからです。

curl を待たせたまま Ctrl+C を押すと、今度は、待っていたリクエストが `204` を返した時点で、サーバーが終了します。待つのは最大 20 秒です。

---

## 5. Unity から待ち受ける

Unity で、通知を受け取るたびに Console に表示し、すぐに次の通知を待つスクリプトを作ります。

Unity の **File → New Scene** で新しいシーンを作り、`NotificationSample` として保存します。**GameObject → Create Empty** で空のゲームオブジェクトを作り、名前を `NotificationReceiver` に変更します。Inspector ビューの **Add Component → New script** から `NotificationReceiver` という名前のスクリプトを作成してアタッチし、次のように書き換えます。

```csharp
using System;
using System.Threading;
using UnityEngine;
using UnityEngine.Networking;

public class NotificationReceiver : MonoBehaviour
{
    [SerializeField] private string _url = "http://localhost:8080/notification";
    [SerializeField] private int _timeoutSeconds = 30;
    [SerializeField] private float _retryDelaySeconds = 3f;

    private async void Start()
    {
        CancellationToken token = destroyCancellationToken;
        try
        {
            while (true)
            {
                using UnityWebRequest request = UnityWebRequest.Get(_url);
                request.timeout = _timeoutSeconds;
                using CancellationTokenRegistration registration = token.Register(request.Abort);

                Debug.Log("通知を待っています");
                await request.SendWebRequest();

                if (request.result != UnityWebRequest.Result.Success)
                {
                    Debug.LogError($"失敗しました: {request.error}");
                    await Awaitable.WaitForSecondsAsync(_retryDelaySeconds, token);
                }
                else if (request.responseCode == 204)
                {
                    Debug.Log("通知はありませんでした");
                }
                else
                {
                    Debug.Log($"通知: {request.downloadHandler.text}");
                }
            }
        }
        catch (OperationCanceledException)
        {
        }
    }
}
```

`Start` は、コンポーネントが破棄されるまで、リクエストを送っては応答を待つことを繰り返します。応答によって、次のように扱います。

| 応答 | 処理 | 次のリクエスト |
|---|---|---|
| `200`（通知） | 通知を Console に表示する | すぐに送る |
| `204`（時間切れ） | 「通知はありませんでした」と表示する | すぐに送る |
| 失敗 | エラーを表示する | `_retryDelaySeconds` 秒待ってから送る |

[ポーリングで追いつく](/unity-csharp-learning/networking/polling/) では、応答を受け取った後、決まった時間だけ待ってから次のリクエストを送りました。ロングポーリングでは、待つのはサーバーの役目なので、クライアントは応答を受け取ったらすぐに次を送ります。ただし、失敗したときは、サーバーが待たせてくれていないので、自分で待ちます（理由は「[よくあるミス](#よくあるミス)」で説明します）。

`204` は `4xx` や `5xx` ではないので、`result` は `Success` になります。通知との区別は、`responseCode` で行っています。

`request.timeout` は 30 秒にしています。サーバーが待たせる 20 秒より長くしないと、サーバーが `204` を返す前に、クライアントのほうが時間切れになってしまうからです。

コンポーネントが破棄されたときにリクエストを中止する仕組み（`destroyCancellationToken` と `Register`）は、[失敗に備える](/unity-csharp-learning/networking/failure-handling/) と同じです。`using` で宣言した `request` と `registration` は、繰り返しの 1 回分が終わるたびに破棄されます。

### 確かめる

Console ビューの右上のメニューで **Show Timestamp** をオンにすると、ログに時刻が付き、いつ届いたかがわかりやすくなります。

ポーリングのページの「[ウィンドウがアクティブでないと止まる](/unity-csharp-learning/networking/polling/#ウィンドウがアクティブでないと止まる)」と同じく、サーバーのターミナルに入力している間は、Unity Editor のウィンドウがアクティブではありません。**Run In Background** をオンにしておくと、確かめやすくなります。

サーバーを起動したまま、Play モードに入ります。Console ビューに、次のように表示されます。

```
通知を待っています
```

サーバーのターミナルに `テスト` と入力すると、すぐに次のように表示されます。

```
通知: テスト
通知を待っています
```

何も入力しないでいると、20 秒ごとに次の 2 行が表示されます。

```
通知はありませんでした
通知を待っています
```

通知がない間、リクエストは 20 秒に 1 回だけです。1 秒間隔のポーリングでは 20 回送っていたところです。それでいて、通知は入力した瞬間に届きます。

### サーバーを止めたとき

Play モードのまま、サーバーを Ctrl+C で止めます。サーバーは、待たせていたリクエストに `204` を返してから終了します。その後、Console ビューには次のように表示され、後の 2 行が 3 秒ごとに繰り返されます。

```
通知はありませんでした
通知を待っています
失敗しました: Cannot connect to destination host
通知を待っています
失敗しました: Cannot connect to destination host
```

サーバーを起動し直すと、次のリクエストから、また通知を待ち受けます。

---

## 6. 受け取れない間の通知は失われる

このサーバーには、弱点があります。

Play モードのまま、次の 2 行をコピーして、サーバーのターミナルに貼り付けます。2 行が続けて入力されます。

```
1 件目
2 件目
```

Console ビューに表示されるのは、`1 件目` だけです。

```
通知: 1 件目
通知を待っています
```

`2 件目` は失われました。次の図のように、クライアントが `1 件目` を受け取ってから、次のリクエストが届くまでの間に、`2 件目` が入力されたからです。そのとき、`2 件目` を待っているリクエストは 1 つもありませんでした。サーバーは、入力された通知をどこにも残していないので、後から届いたリクエストは、その次の通知を待ちます。

```mermaid
sequenceDiagram
    participant C as クライアント
    participant S as サーバー
    C->>S: GET /notification
    Note over S: 「1 件目」が入力される
    S-->>C: 1 件目
    Note over S: 「2 件目」が入力される<br/>待っているリクエストがない
    C->>S: GET /notification
    Note over S: 次の通知を待つ<br/>（2 件目は届かない）
```

このページのように、同じコンピューターの中で通信しているときは、この隙間はほんの一瞬です。しかし、インターネット越しなら往復の時間がかかり、失敗した後は 3 秒待ちます。ウィンドウがアクティブでなくて、Unity が止まっていることもあります。実際の環境では、隙間はもっと広がります。

この問題は、ロングポーリングに限りません。クライアントが受け取れない時間は、どの方式にもあります。どこまで受け取ったかをクライアントが伝え、サーバーが続きから送る仕組みが必要です。これは、後の回で、まとめて扱います。

---

## 7. 完成したコード

`SampleNotificationServer` の `Program.cs` です。

```csharp
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);
WebApplication app = builder.Build();

TaskCompletionSource<string> next = new TaskCompletionSource<string>();

app.MapGet("/notification", async () =>
{
    try
    {
        string text = await next.Task.WaitAsync(TimeSpan.FromSeconds(20));
        return Results.Text(text);
    }
    catch (TimeoutException)
    {
        return Results.NoContent();
    }
});

_ = Task.Run(() =>
{
    string? text;
    while ((text = Console.ReadLine()) != null)
    {
        TaskCompletionSource<string> current = next;
        next = new TaskCompletionSource<string>();
        current.SetResult(text);
    }
});

app.Run("http://localhost:8080");
```

Unity の `NotificationReceiver` は、「5. Unity から待ち受ける」のコードのままです。

---

## よくあるミス

### クライアントの時間の制限を、サーバーが待たせる時間より短くする

`NotificationReceiver` の Inspector で、`Timeout Seconds` を `10` にすると、何も入力していないとき、Console ビューには次のように表示され続けます。

```
通知を待っています
失敗しました: Request timeout
```

サーバーは 20 秒待ってから `204` を返すつもりですが、クライアントは 10 秒で時間切れにしてしまいます。通知がないだけなのに、毎回失敗として扱われます。さらに、失敗した後は 3 秒待つので、その間に入力された通知は失われます。クライアントの時間の制限は、サーバーが待たせる時間より長くします。

### 失敗したときに、待たずに送り直す

`204` のときと同じように、失敗したときもすぐに送り直すと、次のようになります。

```csharp
if (request.result != UnityWebRequest.Result.Success)
{
    // ❌ NG: 待たずに、すぐ次のリクエストを送る
    Debug.LogError($"失敗しました: {request.error}");
}
```

サーバーが止まっているとき、接続できないという失敗はすぐに返ってきます。そのため、送っては失敗することが、ものすごい速さで繰り返されます。試したところ、1 秒間に 500 回以上の失敗が Console ビューに表示されました。サーバーが動いていても、応答できない状態のときに、大量のリクエストを送り付けることになります。

`204` のときにすぐ送り直してよいのは、サーバーが 20 秒待たせてくれた後だからです。失敗のときは、サーバーが待たせてくれていないので、クライアントが自分で待ちます。

---

## まとめ

- ロングポーリングでは、サーバーは更新があるまで応答を返さずにリクエストを待たせ、クライアントは応答を受け取るとすぐに次のリクエストを送る
- ハンドラーが応答を返さない間、クライアントは接続をつないだまま待つ。ハンドラーは `await` で待つので、待っている間スレッドを使わない
- `TaskCompletionSource<TResult>` の `Task` をハンドラーで待ち、`SetResult` で完了させると、待っていたリクエストに応答が返る
- 待たせる時間に制限を付け、時間切れのときは `204 No Content` を返す。制限がないと、サーバーをすぐに止められず、途中で接続が切られることもある
- クライアントの時間の制限は、サーバーが待たせる時間より長くする。失敗したときは、待ってから送り直す
- 受け取ってから次のリクエストが届くまでの間に入力された通知は、失われる

---

## 理解度チェック

1. 通知がまったくないとき、1 秒間隔のポーリングと、このページのロングポーリング（20 秒で時間切れ）では、1 分間にそれぞれ何回のリクエストが届きますか？
2. このページの最初のサーバー（時間の制限がないもの）で、curl を待たせたまま Ctrl+C を押すと、サーバーがすぐに終了しないのはなぜですか？
3. `NotificationReceiver` で、`204` を受け取ったときはすぐに送り直し、失敗したときは 3 秒待ってから送り直しています。この違いの理由を説明してください。
4. サーバーのターミナルに 2 行を続けて貼り付けると、クライアントに 1 行目しか届かないのはなぜですか？

<details markdown="1">
<summary>解答を見る</summary>

1. ポーリングは 60 回、ロングポーリングは 3 回です。ロングポーリングでは、1 つのリクエストを 20 秒待たせてから `204` を返し、クライアントはすぐに次を送るので、20 秒に 1 回になります。
2. ASP.NET Core は、処理中のリクエストが終わるのを待ってから終了するからです。ハンドラーは通知が入力されるまで終わらないので、既定の 30 秒が過ぎるまで終了しません。
3. `204` は、サーバーが 20 秒待たせた後に返す応答なので、すぐに送り直してもリクエストは増えません。失敗は、サーバーが止まっているときなどにすぐ返ってくるので、待たずに送り直すと、ものすごい速さでリクエストを繰り返すことになるからです。
4. クライアントが 1 行目の通知を受け取ってから、次のリクエストが届くまでの間に、2 行目が入力されたからです。そのとき、2 行目を待っているリクエストがなく、サーバーは通知を残していないので、2 行目は誰にも届きません。

</details>

---

## 次のステップ

ロングポーリングでは、1 回の応答で 1 つの通知を返して、応答を終えていました。通知を受け取るたびに、クライアントはリクエストを送り直します。次の回では、1 つの応答を終わらせずに、サーバーが通知を次々と送り続ける Server-Sent Events を扱います。
