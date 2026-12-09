---
title: APIリファレンス
description: TealiumがJava向けに提供するクラスおよびメソッドのリファレンスガイド。
url: https://docs.tealium.com/ja/platforms/java/api/
---
## クラス：`Tealium`

Javaの`Tealium`クラスで一般的に使用されるメソッドの概要を以下に示します。

| メソッド | 説明 |
| ----- | ------ |
| `addPersistentData()` | `DataManager`を使用して、複数のアプリセッションでデータを利用できるようにします |
| `deletePersistentData()` | `DataManager`を使用し、削除するキーのリストを指定して、以前に永続化したデータを削除します |
| `getDataManager()` | 呼び出し時のデータを処理し、永続データを管理する`DataManager`オブジェクトを取得します |
| `getPersistentData()` | `DataManager`を使用して、永続化されたデータを取得します |
| `getSessionId()` | `DataManager`を使用して、現在のセッションIDを取得します |
| `resetSessionId()` | `DataManager`を使用して、セッションIDをリセットします |
| `track()` | イベントをトラッキングします |

### `addPersistentData()`

`DataManager`を使用して、複数のアプリセッションでデータを利用できるようにします。

```java
addPersistentData(data)
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `data` | `Udo` | 既存の永続データに追加する必須の`Udo`データ | `udoObject` |

```java
Udo data = new Udo();
data.put("KEY", "VALUE");
try {
    tealium.getDataManager().addPersistentData(data);
} catch (UdoSerializationException e) {
    // The library couldn't convert the persistent data to JSON
}
```

### `deletePersistentData()`

`DataManager`を使用し、削除するキーのリストを指定して、以前に永続化したデータを削除します。

```java
deletePersistentData(list)
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `list` | `List<String>` | 文字列として指定されたキーのリスト | `["key1", "key2"]` |

```java
List<String> list = new ArrayList<>();
list.add("key_to_delete");
try {
    tealium.getDataManager().deletePersistentData(list);
} catch (UdoSerializationException e) {
    // The library couldn't convert the persistent data to JSON
}
```

### `getDataManager()`

呼び出し時のデータを処理し、永続データを管理する`DataManager`オブジェクトを取得します。

```java
getDataManager()
```

| 戻り値の型 | 説明 |
| --- | --- |
| `DataManager` | Tealiumの`DataManager`オブジェクトのインスタンス |

```java
DataManager dm = tealium.getDataManager();
```


### `getPersistentData()`

`DataManager`を使用して、永続化されたデータを取得します。

```java
getPersistentData()
```

| 戻り値の型 | 説明 | 例 |
| --- | --- | --- |
| `Udo` | 永続データのユニバーサルデータオブジェクト（UDO） | `["key1", "key2"]` |

```java
Udo persistentData = tealium.getDataManager().getPersistentData();
```

### `getSessionId()`

`DataManager`を使用して、現在のセッションIDを取得します。セッションIDは、`Tealium`オブジェクトの初期化時に作成されます。

```java
getSessionId()
```

| 戻り値の型 | 説明 | 例 |
| --- | --- | --- |
| `String` | ミリ秒単位のタイムスタンプを表す文字列 | `"1473371215123"` |

```java
tealium.getDataManager().getSessionId();
```


### `resetSessionId()`

`DataManager`を使用して、セッションIDをリセットします。アプリの起動時以外に新しいセッションを開始する必要がある場合に使用します。

```java
resetSessionId()
```

| 戻り値の型 | 説明 | 例 |
| --- | --- | --- |
| `String` | ミリ秒単位のタイムスタンプを表す新しい文字列。現在のセッションの残りの期間、すべてのディスパッチに追加されます。このメソッドの呼び出し時に揮発性データストアへ自動的に追加されるため、返される文字列はモニタリング用として提供されます。 | `"1473371215123"` |

```java
tealium.getDataManager().resetSessionId();
```


### `track()`

イベントをトラッキングします。

```java
track(eventTitle)
```

データとコールバックのオプションパラメータを指定してイベントをトラッキングします。

```java
track(eventTitle, data, callback)
```

ビューなどのイベントタイプを指定してイベントをトラッキングします。

```java
track(eventType, eventTitle, data, callback)
```

`track(eventTitle)`および`track(eventTitle, data, callback)`メソッドは、`activity`イベントタイプを送信します。別のイベントタイプを送信するには、`track(eventType, eventTitle, data, callback)`を使用します。例については、[トラッキング](https://docs.tealium.com/platforms/java/track/)を参照してください。

| パラメータ | 型 | 説明 | 例 |
|-----------|-------------|------| --- |
| `eventType` | `String` | イベントタイプ（`tealium_event_type`イベント属性の値になります）。`DataManager.EventType`定数の`ACTIVITY`、`CONVERSION`、`DERIVED`、`INTERACTION`、または`VIEW`のいずれかを使用します。 | `DataManager.EventType.VIEW` |
| `eventTitle` | `String` | イベントのタイトル（`tealium_event`および`event_name`イベント属性の値になります） | `"Some Event"` |
| `data` | `Udo` | （オプション）イベントデータをキーと値のペアとして格納するユニバーサルデータオブジェクト（UDO）。イベントにデータがない場合は、`null`を渡します。 | `udoObject` |
| `callback` | `DispatchCallback` | （オプション）送信結果を`dispatchComplete()`メソッドで受け取るオブジェクト。結果が不要な場合は、`null`を渡します。 | `dispatchCallbackObject` |


## クラス：`Tealium.Builder`

Javaの`Tealium.Builder`クラスで一般的に使用されるメソッドの概要を以下に示します。

| メソッド | 説明 |
| ----- | ------ |
| `build()` | ビルドを実行し、`Tealium`オブジェクトを返します |
| `Builder()` | `Tealium.Builder`オブジェクトをインスタンス化するコンストラクター |
| `setConnectTimeout()` | 接続タイムアウトを構成します |
| `setDatasource()` | データソースキーを構成します |
| `setEnvironment()` | Tealium環境名を構成します |
| `setPersistentData()` | （非推奨）永続データを構成します |
| `setTimeout()` | 読み取りタイムアウトを構成します |

### `build()`

ビルドを実行し、`Tealium`オブジェクトを返します。

```java
Tealium tealium = builder.build();
```

### `Builder()`

`Tealium.Builder`オブジェクトをインスタンス化するコンストラクターです。setterメソッドを使用してビルダーを構成し、`build()`を呼び出して`Tealium`オブジェクトを作成します。

```java
new Tealium.Builder(account, profile)
```

```java
// Init Tealium
Tealium tealium = new Tealium.Builder(account, profile)
    .setEnvironment(environment)
    .setDatasource(datasource)
    .build();
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `account` | `String` | Tealiumアカウント名 | `"companyXYZ"` |
| `profile` | `String` | Tealiumプロファイル名 | `"main"` |

### `setConnectTimeout()`

接続タイムアウトをミリ秒単位で構成します。接続タイムアウトは、ライブラリがTealium Collectへの接続を開始するまで待機する時間を制限します。接続タイムアウトにデフォルト値はありません。構成しなかった場合の動作と推奨値については、[使用上の注意](https://docs.tealium.com/platforms/java/usage-notes/#connect-timeout)を参照してください。

```java
builder.setConnectTimeout(10000);
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `connectTimeout` | `int` | ミリ秒単位の接続タイムアウト。0以下の値を指定すると`IllegalArgumentException`がスローされます。 | `10000` |

### `setDatasource()`

（オプション）データソースキーを構成します。データソースがない場合は、このメソッドを呼び出さないでください。

```java
builder.setDatasource(datasource);
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `datasource` | `String` | データソースキー。`null`を指定すると`IllegalArgumentException`がスローされます。 | `"abc123"` |

### `setEnvironment()`

Tealium環境名を構成します。

```java
builder.setEnvironment(environment);
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `environment` | `String` | Tealium環境名。`null`を指定すると`IllegalArgumentException`がスローされます。 | [`"dev"`, `"qa"`, `"prod"`] |


### `setPersistentData()`


<blockquote>
`setPersistentData()`は非推奨です。将来のリリースでは、パブリックAPIから削除されます。`PersistentUdo`はパブリックな型ではないため、ライブラリ外部の呼び出し元は、効果のない`null`のみを渡すことができます。
</blockquote>


永続データを構成します。

```java
builder.setPersistentData(persistentData);
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `persistentData` | `PersistentUdo` | 永続Udoデータオブジェクト | `persistentUdoObj` |
### `setTimeout()`

読み取りタイムアウトをミリ秒単位で構成します。読み取りタイムアウトは、リクエスト全体ではなく、各読み取りが Tealium Collect からのデータを待機する時間を制限します。デフォルトは 5000 ミリ秒です。推奨値については、[使用上の注意](https://docs.tealium.com/platforms/java/usage-notes/#read-timeout)を参照してください。

```java
builder.setTimeout(30000);
```

| パラメータ | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `timeout` | `int` | 読み取りタイムアウト（ミリ秒単位）。値が 0 以下の場合は `IllegalArgumentException` をスローします。 | `30000` |