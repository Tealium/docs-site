---
title: モジュール
description: Kotlin、Swift、React Native 向け Tealium Prism SDK で利用可能なモジュールの一覧。
url: https://docs.tealium.com/ja/platforms/prism-mobile/modules/
---
Tealium Prism ライブラリはモジュール式アーキテクチャを採用しています。リソース使用量を抑えるため、必要なモジュールのみをインストールしてください。すべてのモジュールは Core モジュールに依存します。

## 利用可能なモジュール



| モジュール | パッケージ | 説明 |
| :--- | :--- | :--- |
| Core | `prism-core` | 必須。Tealium インスタンス、構成、トラッキング、データレイヤーを提供します。 |
| [Lifecycle](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/lifecycle/) | `prism-lifecycle` | 起動、ウェイク、スリープなど、アプリのライフサイクルイベントをトラッキングします。 |
| [Context API](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/context-api/) | `prism-context-api` | リアルタイムの訪問プロファイルへのアクセスを提供します。 |
| [Extensions](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules) | `prism-extensions` | モバイルプロファイルの Lower-Casing、Persist Data Value、Set Data Values 拡張機能を実行します。 |
| [JavaScript Transformer](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules) | `prism-js-transformer-rhino` | モバイルプロファイルの JavaScript Code 拡張機能を実行します。 |
| [AppData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/appdata/) | `prism-core` | アプリ名、バージョン、ビルド番号など、アプリレベルのデータを収集します。 |
| [Collect](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/collect/) | `prism-core` | イベントを Tealium Collect エンドポイントに送信します。 |
| [ConnectivityData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/connectivitydata/) | `prism-core` | ネットワークタイプなど、デバイスの接続情報を収集します。 |
| [DeepLink](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/deep-link/) | `prism-core` | ディープリンク URL を処理し、ディープリンクデータをデータレイヤーに渡します。 |
| [DeviceData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/devicedata/) | `prism-core` | モデル、OS バージョン、画面解像度など、デバイス情報を収集します。 |
| [TimeData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/timedata/) | `prism-core` | トラッキングコールにタイムスタンプデータを追加します。 |
| Trace | `prism-core` | デバッグと検証に使用するトレースセッションを有効にします。 |


| モジュール | パッケージ | 説明 |
| :--- | :--- | :--- |
| Core | `TealiumPrismCore` | 必須。Tealium インスタンス、構成、トラッキング、データレイヤーを提供します。 |
| [Lifecycle](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/lifecycle/) | `TealiumPrismLifecycle` | 起動、ウェイク、スリープなど、アプリのライフサイクルイベントをトラッキングします。 |
| [Context API](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/context-api/) | `TealiumPrismContextAPI` | リアルタイムの訪問プロファイルへのアクセスを提供します。 |
| [Extensions](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules) | `TealiumPrismExtensions` | モバイルプロファイルの Lower-Casing、Persist Data Value、Set Data Values 拡張機能を実行します。 |
| [JavaScript Transformer](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules) | `TealiumPrismJavaScriptTransformer` | モバイルプロファイルの JavaScript Code 拡張機能を実行します。watchOS では利用できません。 |
| [AppData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/appdata/) | `TealiumPrismCore` | アプリ名、バージョン、ビルド番号など、アプリレベルのデータを収集します。 |
| [Collect](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/collect/) | `TealiumPrismCore` | イベントを Tealium Collect エンドポイントに送信します。 |
| [ConnectivityData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/connectivitydata/) | `TealiumPrismCore` | ネットワークタイプなど、デバイスの接続情報を収集します。 |
| [DeepLink](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/deep-link/) | `TealiumPrismCore` | ディープリンク URL を処理し、ディープリンクデータをデータレイヤーに渡します。 |
| [DeviceData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/devicedata/) | `TealiumPrismCore` | モデル、OS バージョン、画面解像度など、デバイス情報を収集します。 |
| DataLayer | `TealiumPrismCore` | 拡張データレイヤー操作と永続化を提供します。 |
| [TimeData](https://docs.tealium.com/ja/platforms/prism-mobile/module-list/timedata/) | `TealiumPrismCore` | トラッキングコールにタイムスタンプデータを追加します。 |
| Trace | `TealiumPrismCore` | デバッグと検証に使用するトレースセッションを有効にします。 |


React Native モジュールは npm パッケージです。アプリに必要なパッケージのみをインストールしてください。

| モジュール | パッケージ | 説明 |
| :--- | :--- | :--- |
| Core | `@tealium/prism-react-native` | 必須。ネイティブの iOS および Android Prism SDK をラップし、Tealium インスタンス、トラッキング、データレイヤーを提供します。 |
| Lifecycle | `@tealium/prism-react-native-lifecycle` | 起動、ウェイク、スリープなど、アプリのライフサイクルイベントをトラッキングします。 |
| [Extensions](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules) | `@tealium/prism-react-native-extensions` | モバイルプロファイルの Lower-Casing、Persist Data Value、Set Data Values 拡張機能を実行します。 |
| [JavaScript Transformer](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules) | `@tealium/prism-react-native-js-transformer` | モバイルプロファイルの JavaScript Code 拡張機能を実行します。 |

モジュールを有効にするかどうかは、個々のパッケージではなく、Tealium 構成 JSON によって制御されます。



## モジュールのインストール



Prism BOM と必要なモジュールを `build.gradle` ファイルに追加します。

```kotlin
implementation(platform("com.tealium.prism:prism-bom:0.8.0"))
implementation("com.tealium.prism:prism-core")
implementation("com.tealium.prism:prism-lifecycle")
```


Swift パッケージの依存関係を追加するときに必要なモジュールを選択するか、CocoaPods の Podfile でモジュールを指定します。


npm を使用してコアパッケージをインストールします。

```bash
npm install @tealium/prism-react-native
```

Lifecycle モジュールを追加するには、次のコマンドを実行します。

```bash
npm install @tealium/prism-react-native-lifecycle
```

モバイルプロファイルの拡張機能を実行するには、Transformer モジュールを追加します。

```bash
npm install @tealium/prism-react-native-extensions
npm install @tealium/prism-react-native-js-transformer
```

ネイティブ iOS の依存関係をインストールします。

```bash
cd ios && pod install
```



## UI でのモジュールの構成

SDK モジュールは、タグと同様に、Tealium モバイルプロファイル内でマーケットプレイスとして利用できます。アプリコードを変更することなく、UI からモジュールを追加、構成、管理できます。


<blockquote>
UI で指定したモジュール構成は、アプリに含まれているモジュールにのみ適用されます。アプリにまだ含まれていないモジュールを使用するには、そのモジュールをインストールして新しいアプリバージョンをリリースしてください。拡張機能に必要なモジュールについては、[Transformer モジュールのインストール](https://docs.tealium.com/ja/platforms/prism-mobile/transformations/#install-transformer-modules)を参照してください。
</blockquote>


UI でモジュールを追加するには、次の手順を実行します。

1. Tealium モバイルプロファイルに移動します。
1. **Modules** に移動します。
1. **Add Module** を選択し、マーケットプレイスからモジュールを選択します。
1. モジュール構成を構成します。
1. 変更を保存してパブリッシュします。

SDK は、次回のリモート構成の更新時またはアプリの起動時に、更新されたモジュール構成を取得します。
## 高度な構成：プログラムによるモジュールの有効化

プログラムでモジュールを有効化するには、SDK の初期化時に `TealiumConfig` でモジュールを指定します。


<blockquote>
React Native では、プログラムによるモジュールの有効化はサポートされていません。Tealium のモバイルプロファイルまたは構成 JSON でモジュールを有効化し、構成してください。
</blockquote>




```kotlin
val config = TealiumConfig.Builder(
    application = application,
    accountName = "my_account",
    profileName = "my_profile",
    environment = Environment.PROD,
    modules = listOf(
        Modules.appData(),
        Modules.collect(),
        Modules.lifecycle(),
    )
).build()
```


```swift
#if COCOAPODS
import TealiumPrism
#else
import TealiumPrismCore
import TealiumPrismLifecycle
#endif

let config = TealiumConfig(account: "my_account",
                           profile: "my_profile",
                           environment: "prod",
                           modules: [
                            Modules.appData(),
                            Modules.collect(),
                            Modules.lifecycle(),
                           ],
                           settingsUrl: "https://tags.tiqcdn.com/dle/my_account/my_profile/settings.json")
```

