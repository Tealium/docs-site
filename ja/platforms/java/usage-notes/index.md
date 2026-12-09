---
title: 使用上の注意
description: Tealium for Java がイベントを送信する仕組みと、タイムアウトを構成する方法について説明します。
url: https://docs.tealium.com/ja/platforms/java/usage-notes/
---
## 送信と再試行

[`track()`](https://docs.tealium.com/platforms/java/api/#track) メソッドは、呼び出し元のスレッドでイベントを送信し、リクエストが完了または失敗した後に戻ります。ライブラリは、`track()` が戻る前に結果を `DispatchCallback` に渡します。ライブラリはイベントのキューイングや再試行を行いません。

送信に失敗しても、Tealium Collect がイベントを受信しなかったとは限りません。ライブラリがリクエストを送信した後に読み取りタイムアウトが発生した場合、Tealium Collect がすでにイベントを受け付けている可能性があります。その場合にイベントを再試行すると、重複が発生することがあります。

## タイムアウト

`Tealium` インスタンスを構築するときに、タイムアウトをミリ秒単位で構成します。どちらのメソッドも、値がゼロ以下の場合は `IllegalArgumentException` をスローします。

```java
Tealium tealium = new Tealium.Builder("ACCOUNT", "PROFILE")
    .setEnvironment("ENVIRONMENT")
    .setTimeout(30000)          // read timeout, in milliseconds
    .setConnectTimeout(10000)   // connect timeout, in milliseconds
    .build();
```

### 読み取りタイムアウト

[`setTimeout()`](https://docs.tealium.com/platforms/java/api/#settimeout) は読み取りタイムアウトを構成します。デフォルトは 5000 ミリ秒です。読み取りタイムアウトは、リクエスト全体ではなく、各読み取り処理がデータを待機する時間を制限します。

レスポンスのステータスとヘッダーが読み取りタイムアウト内に到着しない場合、送信は `Could not get response from server` で失敗します。このとき、Tealium Collect がイベントを受信している場合も、受信していない場合もあります。ライブラリがレスポンス本文を読み取っている間にタイムアウトが発生しても、結果は変わりません。

大量のイベントを送信する場合や、負荷がかかった状態で `Could not get response from server` が表示される場合は、読み取りタイムアウトを、たとえば `setTimeout(30000)` に引き上げてください。読み取りタイムアウトは 60 秒未満に構成してください。タイムアウトを長くすると呼び出し元のスレッドが長時間占有されるため、より多くの並列ワーカーを用意してください。

### 接続タイムアウト

[`setConnectTimeout()`](https://docs.tealium.com/platforms/java/api/#setconnecttimeout) は接続タイムアウトを構成します。これは、ライブラリが Tealium Collect への接続を確立するまで待機する時間を制限します。接続タイムアウトにデフォルト値はありません。接続タイムアウトを構成しない場合は、JVM システムプロパティ `sun.net.client.defaultConnectTimeout` が適用されます。このプロパティも構成されていない場合は、オペレーティングシステムの制限が適用されます。多くの場合、この制限は 1 分を超えます。

接続タイムアウトを、たとえば `setConnectTimeout(10000)` に構成することを推奨します。

## 訪問 ID

ライブラリは訪問 ID を生成しません。すべてのイベントに `tealium_visitor_id` 属性を構成してください。

## スレッドセーフ

ライブラリはスレッドセーフではありません。アクセスを同期せずに、複数のスレッド間で `Tealium` インスタンスを共有しないでください。