---
title: Google AI Commerce Searchコネクタ構成ガイド
description: 以前はVertex AI Search for Commerceと呼ばれていたAI Commerce Searchは、eコマース体験向けにGoogle品質の検索、ブラウジング、レコメンデーションを提供します。
url: https://docs.tealium.com/ja/server-side-connectors/google-ai-commerce-search-connector/
---
## API情報

このコネクタは、次のベンダーAPIを使用します。

* API名：Google API
* APIバージョン：v2
* APIエンドポイント：`https://retail.googleapis.com`
* ドキュメント：[AI Commerce Search](https://docs.cloud.google.com/gemini-enterprise-cx/ai-commerce-search/reference/rest)

## 構成

コネクタマーケットプレイスに移動し、新しいコネクタを追加します。詳細については、[about-connectors](https://docs.tealium.com/about-connectors/)を参照してください。

コネクタを追加した後、次の構成を構成します。

* **Google Cloud PlatformプロジェクトID**：（必須）AI Commerce Searchが有効になっているGoogle CloudプロジェクトID。
* **秘密鍵JSONファイル**：（必須）サービスアカウント用に生成したJSONキーを貼り付けます。サービスアカウントには、`retail.userEvents.create`権限と`retail.catalogs.list`権限が必要です。Googleでは、両方の権限を含むRetail Editorロールの使用を推奨しています。

コネクタを構成した後、**完了**をクリックします。

## アクション

| アクション名 | 訪問プロファイル | イベントデータ |
| --- | :---: | :---: |
| ユーザーイベントの書き込み | ✗ | ✓ |

アクションの名前を入力し、アクションタイプを選択します。

次のセクションでは、各アクションのパラメータとオプションを構成する方法について説明します。

### ユーザーイベントの書き込み

#### パラメータ

| パラメータ | 説明 |
| --- | --- |
| カタログ | ユーザーイベントを記録するAI Commerce Searchカタログを選択します。 |
| イベントタイプ | AI Commerce Searchに送信するユーザーイベントのタイプを選択します。これにより、イベントの解釈方法とペイロードで必須となるフィールドが決まります。<ul><li>`add-to-cart`</li><li>`remove-from-cart`</li><li>`category-page-view`</li><li>`detail-page-view`</li><li>`home-page-view`</li><li>`purchase-complete`</li><li>`search`</li><li>`shopping-cart-page-view`</li></ul>|

#### イベントデータ

| パラメータ | 説明 |
| --- | --- |
| 属性 | レコメンデーションモデルに含める追加のユーザーイベント特性をマッピングします。 |
| テンプレート変数 | <ul><li>（任意）テンプレートへのデータ入力としてテンプレート変数を指定します。詳細については、[connector-template-variables](https://docs.tealium.com/connector-template-variables/)を参照してください。</li><li>ネストされたテンプレート変数には、ドット表記で名前を付けます。例：`items.name`</li><li>ネストされたテンプレート変数は通常、データレイヤーのリスト属性から作成されます。</li></ul> |
| テンプレート | <ul><li>（任意）ユーザー情報、商品詳細、パネルなど、マッピングされた任意のイベントデータフィールドから参照するテンプレートを指定します。詳細については、[about-connector-templates](https://docs.tealium.com/about-connector-templates/)を参照してください。</li><li>テンプレートは、サポートされているフィールドに二重波括弧を使用して名前で挿入されます。例：`{{SomeTemplateName}}`。</li></ul> |