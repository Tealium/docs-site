---
title: トランスフォーメーション
description: デバイス上のイベントトランスフォーメーションを使用して、Tealium Prism SDKのディスパッチを変更、拡充、またはフィルタリングします。
url: https://docs.tealium.com/ja/platforms/prism-mobile/transformations/
---
トランスフォーメーションを使用すると、ディスパッチャーに送信される前にディスパッチを変更、拡充、またはフィルタリングできます。特定の条件とスコープに基づいてデータを変換するカスタムビジネスロジックを実装するには、トランスフォーメーションを使用します。

## 仕組み

トランスフォーメーションは、ディスパッチパイプライン内の定義された時点で実行され、イベントがディスパッチャーに到達する前に、そのイベントを変更、拡充、または破棄できます。

トランスフォーメーションのスコープによって、実行されるタイミングが決まります。

* **コレクターの後**：データ収集後、いずれかのディスパッチャーがイベントを受信する前に実行されます。すべてのディスパッチャーに適用するデータ拡充に使用します。
* **すべてのディスパッチャー**：各ディスパッチャーに対して実行されます。
* **特定のディスパッチャー**：指定したディスパッチャーに対してのみ実行されます。送信先固有のフィルタリングやデータマスキングに使用します。

各トランスフォーメーションには条件を構成できるため、ディスパッチペイロードに特定のデータが存在する場合にのみ適用できます。

## 一般的なトランスフォーメーションパターン

これらのパターンをモバイルプロファイル拡張機能として構成するには、各拡張機能タイプに対応するトランスフォーマーモジュールをアプリに含める必要があります。詳細については、[トランスフォーマーモジュールのインストール](#install-transformer-modules)を参照してください。

### データの拡充

既存の値に基づいて、ディスパッチに追加データをエンリッチメントします。たとえば、購入金額に基づいてユーザーセグメントを追加します。

### データのフィルタリング

機密データや不要なデータを、ディスパッチャーに到達する前にディスパッチから削除します。ペイロードから除去する機密キーのリストを構成します。

### 条件に基づくディスパッチの破棄

特定の条件に基づいてディスパッチを破棄します。ディスパッチ全体を破棄するには、`applyTransformation`メソッドから`nil`（Swift）または`null`（Kotlin）を返します。たとえば、本番環境でテストイベントを破棄します。

### スコープ固有のトランスフォーメーション

パイプラインのステージごとに異なるトランスフォーメーションを適用します。すべてのディスパッチャーに適用するデータ拡充には「コレクターの後」スコープを使用し、単一の送信先に固有のフィルタリングにはディスパッチャースコープを使用します。

## UIでのトランスフォーメーションの構成

トランスフォーメーションは、モバイルプロファイル内で拡張機能として構成します。タグ管理の拡張機能と同様に動作しますが、モバイル固有のスコープが含まれます。

### トランスフォーマーモジュールのインストール

Coreモジュールには、モバイルプロファイル拡張機能を実行するトランスフォーマーは含まれていません。拡張機能の各タイプに応じて、次のいずれかのモジュールをアプリに含める必要があります。

| 拡張機能タイプ | モジュール |
| :--- | :--- |
| [小文字化](https://docs.tealium.com/lower-casing-extension/) | Extensions |
| [データ値の永続化](https://docs.tealium.com/persist-data-value-extension/) | Extensions |
| [データ値の構成](https://docs.tealium.com/set-data-values-extension/) | Extensions |
| [JavaScriptコード](https://docs.tealium.com/javascript-code-extension/) | JavaScript Transformer |

アプリにモジュールが含まれていない場合、SDKはエラーを出さずにその拡張機能をスキップし、イベントを変更せずに送信します。該当するモジュールを含めずにすでにリリースしたアプリバージョンでは、その拡張機能は無視されます。そのアプリで拡張機能を使用するには、モジュールを含む新しいアプリバージョンをリリースしてください。

各モジュールは、対応するトランスフォーマーを自動的に登録します。アプリのコードを変更する必要はありません。



Prism BOMの横にある`build.gradle`ファイルにパッケージを追加します。

```kotlin
implementation("com.tealium.prism:prism-extensions")
implementation("com.tealium.prism:prism-js-transformer-rhino")
```

`prism-js-transformer-rhino`パッケージには、Rhino JavaScriptエンジンが含まれています。


Swift Package Managerを使用する場合は、アプリのターゲットに対して`TealiumPrismExtensions`および`TealiumPrismJavaScriptTransformer`プロダクトを選択します。

CocoaPodsでは、`pod 'tealium-prism'`を実行すると、両方のトランスフォーマーモジュールを含むすべてのモジュールがインストールされます。CocoaPodsで個別のモジュールをインストールする場合は、次のトランスフォーマーモジュールを追加します。

```ruby
pod 'tealium-prism/Extensions'
pod 'tealium-prism/JavaScriptTransformer'
```

JavaScript TransformerモジュールはJavaScriptCoreを使用するため、watchOSでは利用できません。


npmを使用してパッケージをインストールします。

```bash
npm install @tealium/prism-react-native-extensions
npm install @tealium/prism-react-native-js-transformer
```

ネイティブiOS依存関係をインストールします。

```bash
cd ios && pod install
```



### 拡張機能の追加

UIで拡張機能を追加するには、次の手順を実行します。

1. モバイルプロファイルにログインし、**拡張機能**に移動します。
1. **拡張機能を追加**を選択し、拡張機能のタイプを選択します。
1. 拡張機能を構成し、そのスコープを指定します。
1. 変更を保存してパブリッシュします。

UIで利用できるモバイル固有のスコープは次のとおりです。

| スコープ | 説明 |
| :--- | :--- |
| コレクターの後 | データ収集後、いずれかのディスパッチャーに渡される前に適用されます。 |
| すべてのディスパッチャー | すべてのディスパッチャーに適用されます。 |

### JavaScriptコード拡張機能の作成

Prism上の[JavaScriptコード](https://docs.tealium.com/javascript-code-extension/)拡張機能スクリプトでは、タグ管理の変数の代わりに、次のオブジェクトと関数を使用します。

| スクリプト内 | 説明 |
| :--- | :--- |
| `payload` | イベントデータです。`payload`への変更がイベントに適用されます。 |
| `scope` | スクリプトが実行されるスコープです。`aftercollectors`またはディスパッチャーIDです。 |
| `track(event)`<br>`track(event, data)`<br>`track(event, type)`<br>`track(event, type, data)` | 新しいイベントをトラッキングします。`type`を`"event"`または`"view"`に構成します。新しいイベントには`js_tracking: true`が含まれます。Prism 0.7.0以降が必要です。 |
| `drop()` | イベントを破棄します。 |
| `dataLayer.get(key)`<br>`dataLayer.getAll()`<br>`dataLayer.put(key, value, expiry)`<br>`dataLayer.remove(key)`<br>`dataLayer.clear()` | 保存された[データレイヤー](https://docs.tealium.com/data-layer/)を読み書きします。`expiry`を`Expiry.forever`、`Expiry.session`、または`Expiry.untilRestart`に構成します。 |
| `console.log()`<br>`console.debug()`<br>`console.info()`<br>`console.warn()`<br>`console.error()` | SDKログに書き込みます。 |

SDKは、スクリプトによってトラッキングされたイベント内の`track()`を無視するため、スクリプトによってループが発生することはありません。

スクリプトが`track()`を呼び出す場合は、「コレクターの後」スコープを使用してください。ディスパッチャースコープではディスパッチャーごとにスクリプトが実行されるため、SDKは新しいイベントを複数回トラッキングします。

## 高度な構成

ロジックが実行時にのみ判明する値に依存する場合や、リモート構成に関係なくトランスフォーメーションを確実に実行する必要がある場合は、プログラムからトランスフォーメーションを構成します。たとえば、ユーザーの同意状態に基づいて、特定のディスパッチャーをスコープとするPII除去トランスフォーマーを動的に登録できます。また、プラットフォームにパブリッシュする前に動作をテストするため、開発中にデータ拡充トランスフォーメーションを固定して適用することもできます。
### プログラムによる構成


<blockquote>
React Native では、プログラムによる変換構成は利用できません。Tealium モバイルプロファイルで変換を構成してください。
</blockquote>


参照用のスコープ定数：



```kotlin
TransformationScope.AfterCollectors
TransformationScope.AllDispatchers
TransformationScope.Dispatchers("my_dispatcher")
```


```swift
TransformationScope.afterCollectors
TransformationScope.allDispatchers
TransformationScope.dispatchers(["my_dispatcher"])
```



例：コードで変換を構成します。




```kotlin
class DataEnrichmentSettingsBuilder(transformationId: String) :
    TransformationSettingsBuilder<DataEnrichmentSettingsBuilder>(
        transformationId,
        "DataEnrichmentTransformer"
    ) {
    override fun onBuildConfiguration(): DataObject = DataObject.create {
        put("enable_enrichment", true)
        put("enrichment_type", "user_data")
    }
}

val enrichmentTransformation = DataEnrichmentSettingsBuilder("user_enrichment")
    .setScope(TransformationScope.AfterCollectors)
    .setCondition(Rule.just(Condition.isDefined("user_id")))

config.addTransformation(enrichmentTransformation)
```


```swift
class DataEnrichmentSettingsBuilder: TransformationSettingsBuilder {
    init(id: String) {
        super.init(id: id, transformerId: "DataEnrichmentTransformer")
    }

    override func build() -> DataObject {
        var settings = super.build()
        let configuration: DataObject = [
            "enable_enrichment": true,
            "enrichment_type": "user_data",
            "source": "user_profile"
        ]
        settings.set(converting: configuration, key: "configuration")
        return settings
    }
}

let enrichmentTransformation = DataEnrichmentSettingsBuilder(id: "user_enrichment")
    .setScope(.afterCollectors)
    .setConditions(.just(Condition.isDefined(variable: "user_id")))

config.setTransformation(enrichmentTransformation)
```



### JSON 構成

リモート構成またはローカル構成では、変換を JSON 形式で定義することもできます。

```json
{
  "transformation_id": "user_enrichment",
  "transformer_id": "MyCustomTransformer",
  "scope": "aftercollectors",
  "configuration": {
    "enable_enrichment": true,
    "enrichment_type": "user_data",
    "source": "user_profile"
  },
  "conditions": {
    "operator": "defined",
    "variable": {"key": "user_id"}
  }
}
```

## カスタムトランスフォーマーの作成

カスタムトランスフォーマーを作成するには、`Transformer` プロトコルを実装します。




```kotlin
class MyCustomTransformer : Transformer {
    override val id: String = "MyCustomTransformer"
    override val version: String = "1.0.0"

    override fun applyTransformation(
        transformation: TransformationSettings,
        dispatch: Dispatch,
        scope: DispatchScope,
        completion: Callback<Dispatch?>
    ): Disposable {
        val enableEnrichment: Boolean =
            transformation.configuration.getBoolean("enable_enrichment") ?: true

        if (enableEnrichment) {
            dispatch.addAll(DataObject.create { put("transformed", "true") })
        }

        // Return the modified dispatch
        completion.onComplete(dispatch)

        // Or return null to drop the dispatch entirely
        // completion.onComplete(null)

        return Disposables.disposed()
    }
}
```


```swift
class MyCustomTransformer: Transformer {
    static let moduleType = "MyCustomTransformer"
    var id: String { Self.moduleType }
    let version: String = "1.0.0"

    func applyTransformation(_ transformation: TransformationSettings,
                           to dispatch: Dispatch,
                           scope: DispatchScope,
                           completion: @escaping (Dispatch?) -> Void) -> any Disposable {
        let enableEnrichment: Bool =
            transformation.configuration.get(key: "enable_enrichment") ?? true

        var modifiedDispatch = dispatch

        if enableEnrichment {
            modifiedDispatch.enrich(data: ["transformed": "true"])
        }

        // Return the modified dispatch
        completion(modifiedDispatch)

        // Or return nil to drop the dispatch entirely
        // completion(nil)

        return Disposables.disposed()
    }
```

