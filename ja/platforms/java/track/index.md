---
title: トラッキング
description: ユーザーアクティビティをトラッキングする方法について説明します。
url: https://docs.tealium.com/ja/platforms/java/track/
---
## ビューのトラッキング

次の例に示すように、[`track()`](https://docs.tealium.com/platforms/java/api/#track) メソッドと `DataManager.EventType.VIEW` イベントタイプを使用してビューをトラッキングします。

```java
// Set event attributes
Udo data = new Udo();
data.put("KEY", "VALUE");

// With optional callback
Tealium.DispatchCallback callback = new Tealium.DispatchCallback() {
    public void dispatchComplete(boolean success, Map<String, Object> info, String error) {
        // Callback handling
        System.out.println("Dispatch successful: " + success);
    }
};
tealium.track(DataManager.EventType.VIEW, "EVENT_NAME", data, callback);
```

次の例では、ページビューをトラッキングします。

```java
tealium.track(DataManager.EventType.VIEW, "SCREEN_VIEW", data, callback);
```

データ引数とコールバック引数は省略可能です。データまたはコールバックを指定せずにビューをトラッキングするには、該当する引数に `null` を渡します。

## イベントのトラッキング

次の例に示すように、イベントタイプを指定せずに [`track()`](https://docs.tealium.com/platforms/java/api/#track) メソッドを使用してイベントをトラッキングします。ライブラリは、これらのイベントを `activity` イベントタイプとして送信します。

```java
// Set event attributes
Udo data = new Udo();
data.put("KEY", "VALUE");

// With optional callback
Tealium.DispatchCallback callback = new Tealium.DispatchCallback() {
    public void dispatchComplete(boolean success, Map<String, Object> info, String error) {
        // Callback handling
        System.out.println("Dispatch successful: " + success);
    }
};
tealium.track("EVENT_NAME", data, callback);
```

次の例では、ユーザーログインをトラッキングします。

```java
// Event attributes
Udo data = new Udo();
data.put("user_id", "0123456789");
data.put("email_address", "user@example.com");

// With optional callback
Tealium.DispatchCallback callback = new Tealium.DispatchCallback() {
    public void dispatchComplete(boolean success, Map<String, Object> info, String error) {
        // Callback handling
    }
};
tealium.track("user_login", data, callback);
```

データ引数とコールバック引数は省略可能です。

## 結果の処理

ライブラリは各イベントを呼び出し元のスレッドで送信し、`track()` が戻る前に `dispatchComplete()` を呼び出します。Tealium Collect が `x-error` ヘッダーなしで 2xx レスポンスを返した場合、`success` 引数は `true` になります。

送信に失敗した場合、`error` 引数に失敗の内容が示されます。HTTP エラーにはレスポンスコードが含まれます。レスポンスに `x-error` ヘッダーまたは本文が含まれている場合、エラーにはヘッダー値と本文の先頭 256 文字も含まれます。接続エラーには原因が含まれます。例：

```nohl
com.tealium.FailedRequestException: Response code 500; x-error: <x-error header>; body: <response body>
com.tealium.FailedConnectionException: Could not get response from server: java.net.SocketTimeoutException: Read timed out
```

ライブラリは、失敗したイベントを再試行しません。詳細については、[使用上の注意](https://docs.tealium.com/platforms/java/usage-notes/)を参照してください。