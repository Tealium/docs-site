---
title: Salesforce Journey Builderコネクタ構成ガイド
description: Salesforce Marketing Cloudアカウントに接続し、イベントデータを送信してカスタマージャーニーをトリガーまたは一括トリガーします。
url: https://docs.tealium.com/ja/server-side-connectors/salesforce-journey-builder-connector/
---
## 構成

コネクタマーケットプレイスに移動し、新しいコネクタを追加します。詳細については、[about-connectors](https://docs.tealium.com/about-connectors/)を参照してください。

コネクタを追加したら、次の構成を行います。

* **クライアントID**
  * （必須）アプリのクライアントIDを指定します。
  * 詳細については、[Salesforce：OAuthクライアント認証情報の取得](https://developer.salesforce.com/docs/atlas.en-us.mc-getting-started.meta/mc-getting-started/get-api-key.htm)を参照してください。

* **クライアントシークレット**
  * （必須）アプリのクライアントシークレットを指定します。

* **アカウントID**
  * （必須）対象のビジネスユニットのアカウント識別子（MID）を指定します。

* **テナント固有のサブドメイン**
  * （必須）アプリケーションのテナント固有のサブドメインを指定します。

コネクタを構成したら、**完了**をクリックします。

## アクション

| アクション名 | 訪問プロファイル | イベントデータ |
| --- | :---: | :---: |
| イベントを送信してジャーニーを開始 | ✓ | ✓ |
| イベントを送信してジャーニーを開始（一括） | ✓ | ✓ |

### イベントを送信してジャーニーを開始

#### パラメータ

| パラメータ | 説明 |
| --- | --- |
| イベントエントリ定義 | （必須）イベントエントリ定義を選択するか、手動で入力します。ドロップダウンリストには、新しいものから古いものの順に最大2,000件のエントリが表示されます。詳細については、[Salesforce：POST /interaction/v1/events](https://developer.salesforce.com/docs/marketing/marketing-cloud/references/mc_rest_interaction/postEvent.html)を参照してください。 |
| コンタクトキー | （必須）コンタクトキーを指定します。 |
| イベントデータ | カスタムイベントで定義されている場合、またはイベントによって指定されている場合は必須です。値をコンタクトイベント属性にマッピングします。詳細については、[Salesforce：POST /interaction/v1/events](https://developer.salesforce.com/docs/marketing/marketing-cloud/references/mc_rest_interaction/postEvent.html)を参照してください。 |

### イベントを送信してジャーニーを開始（一括）

このアクションは、サブスクライバーのバッチを非同期でジャーニーに追加します。一括インポートや高頻度のイベントデータには、このアクションを使用します。

#### バッチ制限

このアクションは、ベンダーへの大容量データ転送をサポートするために、バッチリクエストを使用します。並列処理により、イベントが順不同でベンダーに到達する場合があります。順序が重要な場合は、イベントにシーケンス値を追加してください。詳細については、[バッチアクション](https://docs.tealium.com/batched-actions/)を参照してください。次のいずれかのしきい値に達するか、プロファイルが公開されるまで、リクエストはキューに格納されます。

* リクエストの最大数：100
* 最も古いリクエストからの最大経過時間：5分
* リクエストの最大サイズ：10 MB

このアクションのパラメータは、[イベントを送信してジャーニーを開始](#send-event-to-initiate-journey)と同じです。

## ベンダーのドキュメント

* [Salesforce：OAuthクライアント認証情報の取得](https://developer.salesforce.com/docs/atlas.en-us.mc-getting-started.meta/mc-getting-started/get-api-key.htm)
* [Salesforce：POST /interaction/v1/events](https://developer.salesforce.com/docs/marketing/marketing-cloud/references/mc_rest_interaction/postEvent.html)
* [Salesforce：エントリイベントとデータ定義](https://developer.salesforce.com/docs/marketing/marketing-cloud/guide/event-definition-key.html#:~:text=Event%20definitions%20define%20the%20name,the%20journey%20to%20be%20published.)
* [Salesforce：POST /interaction/v1/async/events](https://developer.salesforce.com/docs/marketing/marketing-cloud/references/mc_rest_interaction/enterContactsIntoJourneyInBatches.html)