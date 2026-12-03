---
title: アプリトラッキングの透明性（Appleプラットフォーム）
description: Tealium Prism SDKを使用するアプリにAppleのApp Tracking Transparency（ATT）プロンプトが適用される条件について説明します。
url: https://docs.tealium.com/ja/platforms/prism-mobile/app-tracking-transparency/
---
App Tracking Transparency（ATT）はAppleの要件です。Appleプラットフォーム上のアプリにのみ適用されます。

Tealium Prism SDKは広告識別子（IDFA）を読み取りません。このSDK自体が原因で、アプリにATTプロンプトを表示する必要が生じることはありません。ただし、Tealiumアカウントがデータを送信する宛先によっては、アプリでプロンプトを表示する必要があります。

## ATTについて

iOS、iPadOS、tvOS 14.5以降では、アプリがユーザーをトラッキングしたりIDFAを読み取ったりする前に、ATTプロンプトを通じて許可を得る必要があります。ユーザーが許可しない場合、IDFAはすべてゼロになります。ATTフレームワークは、macOS 11以降およびvisionOSでも使用できます。watchOSでは使用できません。

Appleはトラッキングを、ターゲティング広告または広告効果測定を目的として、アプリのユーザーデータやデバイスデータを、他社のアプリ、Webサイト、またはオフラインのプロパティから取得したデータと関連付けることと定義しています。ユーザーデータやデバイスデータをデータブローカーと共有することもトラッキングに該当します。この定義は、IDFAに限らず、これらの目的で使用されるあらゆる識別子を対象としています。たとえば、リターゲティングのためにハッシュ化されたメールアドレスを広告ネットワークと共有することは、トラッキングに該当します。

詳細については、[Apple：ユーザーのプライバシーとデータの使用](https://developer.apple.com/app-store/user-privacy-and-data-use/)を参照してください。

## TealiumにATTが適用される条件

Prism SDKは、アプリのデータを他社のデータと関連付けません。アプリでATTプロンプトが必要かどうかは、その後のデータの送信先によって決まります。

Tealiumアカウントがアプリのデータを次のいずれかに送信する場合、アプリにはATTの許可が必要です。

* データブローカー。
* ターゲティング広告または広告効果測定に使用する広告ネットワーク。
* 広告ネットワークと連携している分析ベンダー。

Tealium内に保持されるデータについては、アプリにATTの許可は必要ありません。また、第三者のデータと関連付けない分析、不正防止、またはファーストパーティのパーソナライゼーションツールにのみ送信されるデータについても許可は必要ありません。シナリオの完全な一覧については、[Appleの同意要件](https://docs.tealium.com/platforms/getting-started-mobile/idfa/)を参照してください。

Firebaseなどのオンデバイスディスパッチャーは、デバイスからベンダーのSDKへデータを直接送信します。アプリには、組み込まれているすべてのSDKに対する責任があります。SDKがIDFAを読み取るか、またはユーザーをトラッキングするかどうかについては、ベンダーのドキュメントを確認してください。

これらは一般的なガイドラインです。アプリでATTプロンプトが必要かどうかを確認するには、法務チームに相談してください。

## ATTステータスをTealiumに渡す

アプリでATTプロンプトを表示する場合は、その結果をデータレイヤーに追加します。これにより、すべてのイベントにユーザーの選択が含まれます。[同意オーケストレーション](https://docs.tealium.com/about-consent-orchestration/)またはコネクタールールでこの属性を使用し、ユーザーが拒否した場合はトラッキングデータの送信を停止します。属性名は任意です。この例では`att_status`を使用します。

```swift
import AppTrackingTransparency

ATTrackingManager.requestTrackingAuthorization { status in
    let attStatus = status == .authorized ? "authorized" : "not_authorized"
    tealium.dataLayer.put(key: "att_status", converting: attStatus, expiry: .forever)
}
```

React Nativeアプリでは、ATTフレームワークをラップするライブラリを使用してATTステータスを読み取り、`tealium.dataLayer.put`を使用してデータレイヤーに追加します。