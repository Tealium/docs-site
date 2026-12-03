---
title: バリア
description: Tealium Prism SDKで、バリアおよびディスパッチャーごとのバリア構成を使用してイベント配信を制御します。
url: https://docs.tealium.com/ja/platforms/prism-mobile/barriers/
---
バリアは、Tealium Prism SDKでディスパッチがディスパッチャーに送信されるタイミングを制御します。ネットワーク接続、バッチサイズの要件、カスタムビジネスロジックなどの条件に基づいてイベントの流れを遮断または許可するゲートとして機能します。

## 仕組み

バリアは、イベントディスパッチパイプライン内のゲートです。SDKがイベントをディスパッチャーに送信する前に、構成された各バリアがディスパッチを続行すべきか確認します。バリアが閉じている場合、イベントはバリアが開くまでキューに入ります。

各バリアは、**開いている**（ディスパッチが続行される）か、**閉じている**（ディスパッチがキューに入る）のいずれかです。

バリアのスコープによって、そのバリアが適用されるディスパッチャーが決まります。すべてのディスパッチャー、またはIDで指定した特定のディスパッチャーに適用できます。

バリアはフラッシュ可能として構成できます。フラッシュ可能なバリアは、イベントキューを手動でフラッシュしたときにバイパスされます。


<blockquote>
フラッシュ不可のバリアが1つでも閉じている場合、フラッシュ可能なバリアの状態にかかわらず、ディスパッチは続行されません。
</blockquote>


## UIでバリアを構成する

アプリのコードを変更せずに、モバイルプロファイルでバリアを構成できます。

UIでバリアを追加するには、次の手順を実行します。

1. モバイルプロファイルにログインし、**バリア**に移動します。
1. **バリアを追加**を選択し、バリアの種類を選択します。
1. バリアの構成を行います。
1. 変更内容を保存してパブリッシュします。

SDKは、次回のリモート構成の更新時またはアプリの起動時に、更新されたバリア構成を取得します。

## 組み込みバリア

SDKには、接続バリアとバッチ処理バリアの2つの組み込みバリアが用意されています。デフォルトでは、接続バリアのスコープはCollectディスパッチャーに構成され、バッチ処理バリアは無効になっています。

### 接続バリア

接続バリアは、ネットワーク接続が利用できない場合、または指定された要件を満たさない場合にディスパッチをブロックします。

動作：

* ネットワーク接続を利用できない場合、ディスパッチをブロックします。
* `wifi_only`が有効な場合、必要に応じてモバイルデータ通信をブロックします。
* いずれかのネットワーク接続を利用できる場合はフラッシュ可能です。
* 接続が復元されると自動的に開きます。

### バッチ処理バリア

バッチ処理バリアは、指定された数のイベントがディスパッチャーのキューに入るまでディスパッチをブロックします。

動作：

* キューのサイズが構成されたバッチサイズに達するまで、ディスパッチをブロックします。
* 構成値が`Dispatcher.dispatchLimit`を超える場合、`Dispatcher.dispatchLimit`をバッチサイズとして使用します。
* `Dispatcher.dispatchLimit`が50を超える場合でも、1回のバッチでディスパッチャーに送信されるイベントは最大50件です。
* 構成値が負の値または0の場合、バッチサイズとして1を使用します。
* フラッシュ処理中は常にフラッシュ可能です。

## 高度な構成

構成が実行時の条件に依存する場合や、リモートからの変更を防ぐ必要がある場合は、プログラムでバリアを構成します。たとえば、ディスク容量が少ないデバイスではバッチ処理バリアのキューサイズを小さくしたり、リモート構成の変更によって予期しないデータ通信が発生するのを防ぐため、本番ビルドでWi-Fiのみのディスパッチを強制したりできます。

### プログラムによる構成


<blockquote>
React Nativeでは、プログラムによるバリア構成は使用できません。Tealiumモバイルプロファイルまたは構成JSONでバリアを構成してください。
</blockquote>


#### 接続バリア

構成オプション：

* `wifi_only`：`true`の場合、Wi-FiまたはEthernet接続経由のディスパッチのみを許可します。



```kotlin
// WiFi-only, scoped to the Collect dispatcher
config.addBarrier(
    Barriers.connectivity {
        it.setScope(BarrierScope.Dispatchers(Modules.Types.COLLECT))
            .setWifiOnly(true)
    }
)

// Allow any network connection, scoped to all dispatchers
config.addBarrier(
    Barriers.connectivity { it.setScope(BarrierScope.All) }
)
```


```swift
// WiFi-only, scoped to the Collect dispatcher
config.addBarrier(
    Barriers.connectivity(forcingSettings: { enforcedSettings in
        enforcedSettings.setScope(.dispatchers([Modules.Types.collect]))
            .setWifiOnly(true)
    })
)

// Allow any network connection, scoped to all dispatchers
config.addBarrier(
    Barriers.connectivity(forcingSettings: { $0.setScope(.all) })
)
```



#### バッチ処理バリア

構成オプション：

* `batch_size`：バリアを開くために必要な、キューに入れられたイベントの数。




```kotlin
// Batch 10 events before dispatching, scoped to all dispatchers
config.addBarrier(
    Barriers.batching {
        it.setScope(BarrierScope.All)
            .setBatchSize(10)
    }
)

// Use default batch size, scoped to the Collect dispatcher
config.addBarrier(Barriers.batching())
```


```swift
// Batch 10 events before dispatching, scoped to all dispatchers
config.addBarrier(
    Barriers.batching(forcingSettings: { enforcedSettings in
        enforcedSettings.setScope(.all)
            .setBatchSize(10)
    })
)

// Use default batch size, scoped to the Collect dispatcher
config.addBarrier(Barriers.batching())
```



### JSON構成

バリアの構成は、リモート構成またはローカルJSONファイルを通じて処理されます。バリアは、ファクトリによって作成されたときに構成を受け取ります。

```json
{
  "barriers": {
    "ConnectivityBarrier": {
      "barrier_id": "ConnectivityBarrier",
      "scope": "all",
      "configuration": {
        "wifi_only": true
      }
    },
    "BatchingBarrier": {
      "barrier_id": "BatchingBarrier",
      "scope": ["analytics_dispatcher", "Collect"],
      "configuration": {
        "batch_size": 10
      }
    }
  }
}
```

構成が変更されると、バリアは自動的に`updateConfiguration()`の呼び出しを受け取ります。

## カスタムバリアを作成する

### 構成可能なバリア

リモート構成またはローカル構成で構成できるバリアを作成します。




```kotlin
class CustomBusinessLogicBarrier(configuration: DataObject) : ConfigurableBarrier {
    companion object {
        const val ID = "CustomBusinessLogicBarrier"
    }

    override val id: String = ID

    private var settings = BusinessLogicSettings(configuration)
    private val stateSubject = Observables.stateSubject(BarrierState.Open)

    override fun onState(dispatcherId: String): Observable<BarrierState> = stateSubject

    override fun updateConfiguration(configuration: DataObject) {
        settings = BusinessLogicSettings(configuration)
        updateBarrierState()
    }

    override val isFlushable: Observable<Boolean> = Observables.just(false)

    private fun updateBarrierState() {
        val shouldBlock = settings.maintenanceMode
        stateSubject.onNext(if (shouldBlock) BarrierState.Closed else BarrierState.Open)
    }
}
```


```swift
class CustomBusinessLogicBarrier: ConfigurableBarrier {
    static let id: String = "CustomBusinessLogicBarrier"

    @StateSubject(.open)
    private var state: ObservableState<BarrierState>

    private var settings: BusinessLogicSettings

    init(configuration: DataObject) {
        self.settings = BusinessLogicSettings(dataObject: configuration)
        updateBarrierState()
    }

    func onState(for dispatcherId: String) -> Observable<BarrierState> {
        state
    }

    func updateConfiguration(_ configuration: DataObject) {
        settings = BusinessLogicSettings(dataObject: configuration)
        updateBarrierState()
    }

    var isFlushable: Observable<Bool> {
        Observables.just(false)
    }

    private func updateBarrierState() {
        let shouldBlock = settings.maintenanceMode
        _state.value = shouldBlock ? .closed : .open
    }
}
```


### バリアを登録する

SDK の初期化時にカスタムバリアを登録します。




```kotlin
config.addBarrier(
    CustomBusinessLogicBarrier.Factory(defaultScope = BarrierScope.All)
)
```


```swift
config.addBarrier(
    CustomBusinessLogicBarrier.Factory(defaultScope: .all)
)
```



### 実行時のバリア管理

モジュールの実装で実行時にバリアを登録する必要がある場合は、`BarrierRegistrar` を使用します。

```swift
// Get the barrier registrar from TealiumContext
let barrierRegistrar = context.barrierRegistrar

// Create and register a custom barrier
let customBarrier = CustomTimerBarrier(interval: 30.0)
barrierRegistrar.registerScopedBarrier(
    customBarrier,
    scope: .dispatchers(["my_dispatcher"])
)

// Unregister when no longer needed
barrierRegistrar.unregisterScopedBarrier(customBarrier)
```

## API リファレンス

クラスおよびメソッドの詳細なシグネチャについては、API リファレンスドキュメントを参照してください。

* [バリア（Swift）](https://docs.tealium.com/tealium-prism-swift/Barriers.html)
* [Barrier（Swift）](https://docs.tealium.com/tealium-prism-swift/TealiumPrismCore/Protocols/Barrier.html)
* [ConfigurableBarrier（Swift）](https://docs.tealium.com/tealium-prism-swift/TealiumPrismCore/Protocols/ConfigurableBarrier.html)
* [バリア（Kotlin）](https://docs.tealium.com/tealium-prism-kotlin/)