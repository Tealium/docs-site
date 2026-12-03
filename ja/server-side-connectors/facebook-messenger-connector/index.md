---
title: Facebook Messengerコネクタ構成ガイド
description: この記事では、Facebook Messengerコネクタの構成方法について説明します。
url: https://docs.tealium.com/ja/server-side-connectors/facebook-messenger-connector/
---
## API情報

このコネクタでは、次のベンダーAPIを使用します。

* API名：Facebook Graph API - Messenger Platform
* APIバージョン：v26.0
* APIエンドポイント：`https://graph.facebook.com`
* ドキュメント：[Facebookページのページアクセストークン](https://developers.facebook.com/docs/facebook-login/access-tokens#pagetokens)

## 構成

コネクタマーケットプレイスに移動し、新しいコネクタを追加します。詳細については、[about-connectors](https://docs.tealium.com/about-connectors/)を参照してください。

コネクタを追加した後、次の項目を構成します。

* **ページアクセストークン**  
  * このトークンは、Messenger APIの呼び出しに使用されます。
  * 詳細については、[Facebook：ページアクセストークン](https://developers.facebook.com/docs/facebook-login/access-tokens#pagetokens)を参照してください。

コネクタを構成した後、**完了**をクリックします。

## アクション

| アクション名 | 訪問プロファイル | イベントデータ |
| --- | :---: | :---: |
| テキストのみのメッセージを送信 | ✓ | ✗ |
| メディアメッセージを送信 | ✓ | ✗ |
| 送信者アクションを送信 | ✓ | ✗ |
| テンプレートメッセージを送信（詳細構成） | ✓ | ✗ |

アクションの名前を入力し、ドロップダウンメニューからアクションタイプを選択します。

以下のセクションでは、各アクションのパラメータとオプションの構成方法について説明します。

### テキストのみのメッセージを送信

#### パラメータ

| **パラメータ** | **説明** |
| --- | --- |
| メッセージタイプ | （必須）送信するメッセージのタイプを指定します。これは、ボットが特定のメッセージタイプに関するポリシーを遵守し、ユーザーの構成を尊重するための、より明示的な方法です。詳細については、[Facebook：メッセージタイプ](https://developers.facebook.com/docs/messenger-platform/send-messages#`messaging_types`)を参照してください。 |
|受信者識別子| （必須）メッセージの送信先となる受信者を識別します。ID、電話番号、またはユーザー参照を構成する必要があります。電話番号を使用して受信者を識別する場合、ボットが[カスタマーマッチング](https://developers.facebook.com/docs/messenger-platform/customer-matching)の承認を受けている必要があります。また、国番号、市外局番、電話番号を含む数字のみを指定してください（例：`16505551212`）。電話番号を使用する場合は、名と姓も構成できます。 |
| メッセージテキスト | （必須）ユーザーに送信するメッセージの内容です。このフィールドは2,000文字に制限されています。また、このフィールドではTealiumテンプレートエンジンもサポートされます。詳細については、[about-connector-templates](https://docs.tealium.com/about-connector-templates/)を参照してください。 |
| メッセージテキストのテンプレート変数 | メッセージデータのテンプレート変数を指定します。詳細については、[connector-template-variables](https://docs.tealium.com/connector-template-variables/)を参照してください。 |
| クイック返信 | クイック返信を使用すると、タイトルと任意の画像を含む最大11個のボタンを会話内に表示できます。これらのボタンは、入力欄の上部に目立つように表示されます。また、クイック返信を使用して、ユーザーの位置情報、メールアドレス、電話番号を要求することもできます。配列属性のみがサポートされ、ここで指定する配列のサイズは同じでなければなりません。詳細については、[Facebook：クイック返信のドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies)を参照してください。 |
| メタデータ | `message_echoes`フィールドで[Facebook Messenger Webhook](https://developers.facebook.com/docs/messenger-platform/reference/webhook-events/)を通じて配信されるカスタム文字列です。上限は1,000文字です。メタデータでは、テンプレート機能とテンプレート変数が自動的にサポートされます。詳細については、[about-connector-templates](https://docs.tealium.com/about-connector-templates/)を参照してください。 |
| メタデータのテンプレート変数 | メタデータのテンプレート変数を指定します。詳細については、[connector-template-variables](https://docs.tealium.com/connector-template-variables/)を参照してください。 |
| 通知タイプ | プッシュ通知のタイプです。<ul><li>**通常：** 音／バイブレーション（未構成の場合に使用されます）。</li><li>**サイレントプッシュ：** 画面上の通知のみ。</li><li>**プッシュなし：** 通知なし</li></ul>。 |
| メッセージタグ | **メッセージタイプ**が`Message Tag`に構成されている場合に使用します。すべてのメッセージタグの一覧については、[Facebook：メッセージタグのドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/message-tags)を参照してください。 |

### メディアメッセージを送信

#### パラメータ

| **パラメータ** | **説明** |
| --- | --- |
| メッセージタイプ | （必須）送信するメッセージのタイプを指定します。これは、ボットが特定のメッセージタイプに関するポリシーを遵守し、ユーザーの構成を尊重するための、より明示的な方法です。詳細については、[Facebook：メッセージタイプ](https://developers.facebook.com/docs/messenger-platform/send-messages#`messaging_types`)を参照してください。 |
|受信者識別子| （必須）メッセージの送信先となる受信者を識別します。ID、電話番号、またはユーザー参照を構成する必要があります。電話番号を使用して受信者を識別する場合、ボットが[カスタマーマッチング](https://developers.facebook.com/docs/messenger-platform/customer-matching)の承認を受けている必要があります。また、国番号、市外局番、電話番号を含む数字のみを指定してください（例：`16505551212`）。電話番号を使用する場合は、名と姓も構成できます。 |
| メディアタイプ | （必須）受信者に送信するメディアのタイプです。サポートされる値は、`Image`、`Audio`、`Video`、または`File`です。 |
| メディアURL | （必須）送信するメディアのWeb `URL`アドレスです。 |
| 再利用可能 | コンテンツを他の受信者にも送信できる再利用可能なコンテンツとしてマークするには、このオプションを選択します。 |
| クイック返信 | クイック返信を使用すると、タイトルと任意の画像を含む最大11個のボタンを会話内に表示できます。これらのボタンは、入力欄の上部に目立つように表示されます。また、クイック返信を使用して、ユーザーの位置情報、メールアドレス、電話番号を要求することもできます。配列属性のみがサポートされ、ここで指定する配列のサイズは同じでなければなりません。詳細については、[Facebook：クイック返信のドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies)を参照してください。 |
| メタデータ | `message_echoes`フィールドで[Facebook Messenger Webhook](https://developers.facebook.com/docs/messenger-platform/reference/webhook-events/)を通じて配信されるカスタム文字列です。上限は1,000文字です。メタデータでは、テンプレート機能とテンプレート変数が自動的にサポートされます。詳細については、[about-connector-templates](https://docs.tealium.com/about-connector-templates/)を参照してください。 |
| メタデータのテンプレート変数 | メタデータのテンプレート変数を指定します。詳細については、[connector-template-variables](https://docs.tealium.com/connector-template-variables/)を参照してください。 |
| 通知タイプ | プッシュ通知のタイプです。<ul><li>**通常：** 音／バイブレーション（未構成の場合に使用されます）。</li><li>**サイレントプッシュ：** 画面上の通知のみ。</li><li>**プッシュなし：** 通知なし</li></ul>。 |
| メッセージタグ | **メッセージタイプ**が`Message Tag`に構成されている場合に使用します。すべてのメッセージタグの一覧については、[Facebook：メッセージタグのドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/message-tags)を参照してください。 |

### 送信者アクションを送信
#### パラメーター

| **パラメーター** | **説明** |
| --- | --- |
| メッセージングタイプ | （必須）送信するメッセージのメッセージングタイプを指定します。これは、ボットが特定のメッセージングタイプに関するポリシーに準拠し、ユーザー構成を尊重するための、より明示的な方法です。詳細については、[Facebook：メッセージングタイプ](https://developers.facebook.com/docs/messenger-platform/send-messages#`messaging_types`)を参照してください。 |
|受信者識別子| （必須）メッセージの送信先となる受信者を識別します。ID、電話番号、またはユーザー参照を構成する必要があります。電話番号を使用して受信者を識別する場合、ボットが[カスタマーマッチング](https://developers.facebook.com/docs/messenger-platform/customer-matching)について承認されている必要があります。また、国番号、市外局番、電話番号を数字のみで指定してください（例：`16505551212`）。電話番号を使用する場合は、名と姓も構成できます。 |
| 送信者アクション | （必須）受信者に表示する送信者アクションです。サポートされる値は、`typing_on`、`typing_off`、または`mark_seen`です。 |
| メッセージタグ | **メッセージングタイプ**が`Message Tag`に構成されている場合に使用します。すべてのメッセージタグの一覧については、[Facebook：メッセージタグのドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/message-tags)を参照してください。 |

### テンプレートメッセージの送信（高度）

#### パラメーター

| **パラメーター** | **説明** |
| --- | --- |
| メッセージングタイプ | （必須）送信するメッセージのメッセージングタイプを指定します。これは、ボットが特定のメッセージングタイプに関するポリシーに準拠し、ユーザー構成を尊重するための、より明示的な方法です。詳細については、[Facebook：メッセージングタイプ](https://developers.facebook.com/docs/messenger-platform/send-messages#`messaging_types`)を参照してください。 |
|受信者識別子| （必須）メッセージの送信先となる受信者を識別します。ID、電話番号、またはユーザー参照を構成する必要があります。電話番号を使用して受信者を識別する場合、ボットが[カスタマーマッチング](https://developers.facebook.com/docs/messenger-platform/customer-matching)について承認されている必要があります。また、国番号、市外局番、電話番号を数字のみで指定してください（例：`16505551212`）。電話番号を使用する場合は、名と姓も構成できます。 |
| テンプレートペイロード | （必須）送信するテンプレートペイロードです。ペイロードは、テンプレート機能とテンプレート変数をサポートします。JSON形式（`{ "template_type": "<TEMPLATE_TYPE>", ... }`）にする必要があります。個別のペイロードの内容については、[メッセージテンプレートのドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/templates)を参照してください。 |
| テンプレート変数 | テンプレートエンジンを使用する場合は、テンプレート変数が使用されます。これらのフィールドは、属性をテンプレートペイロード内で使用される変数名にマッピングします。詳細については、[connector-template-variables](https://docs.tealium.com/connector-template-variables/)を参照してください。 |
| クイック返信| クイック返信を使用すると、タイトルとオプションの画像を含む最大11個のボタンを会話内に表示できます。これらのボタンはコンポーザーの上に目立つように表示されます。また、クイック返信を使用して、ユーザーの位置情報、メールアドレス、電話番号を要求することもできます。配列属性のみがサポートされ、ここで指定する配列は同じサイズでなければなりません。詳細については、[Facebook：クイック返信のドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies)を参照してください。 |
| メタデータ | [Facebook Messenger Webhook](https://developers.facebook.com/docs/messenger-platform/reference/webhook-events/)を介して`message_echoes`フィールドに配信されるカスタム文字列です。上限は1,000文字です。メタデータは、テンプレート機能とテンプレート変数を自動的にサポートします。詳細については、[Trimouテンプレートエンジン](https://docs.tealium.com/about-connector-templates/)を参照してください。 |
| メタデータテンプレート変数 | テンプレートエンジンを使用する場合は、テンプレート変数が使用されます。これらのフィールドは、属性をメタデータ内で使用される変数名にマッピングします。詳細については、[connector-template-variables](https://docs.tealium.com/connector-template-variables/)を参照してください。 |
| 通知タイプ | プッシュ通知のタイプです。<ul><li>**通常：** 音／バイブレーション（未構成の場合に使用されます）。</li><li>**サイレントプッシュ：** 画面上の通知のみ。</li><li>**プッシュなし：** 通知なし</li></ul>。 |
| メッセージタグ | **メッセージングタイプ**が`Message Tag`に構成されている場合に使用します。すべてのメッセージタグの一覧については、[Facebook：メッセージタグのドキュメント](https://developers.facebook.com/docs/messenger-platform/send-messages/message-tags)を参照してください。 |

## ベンダーのドキュメント

* [ページアクセストークン](https://developers.facebook.com/docs/facebook-login/access-tokens#pagetokens)
* [メッセージングタイプ](https://developers.facebook.com/docs/messenger-platform/send-messages/#messaging_types)
* [カスタマーマッチング](https://developers.facebook.com/docs/messenger-platform/customer-matching)
* [クイック返信](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies)
* [メッセージタグ](https://developers.facebook.com/docs/messenger-platform/send-messages/message-tags)
* [メッセージテンプレート](https://developers.facebook.com/docs/messenger-platform/send-messages/templates)

##### API

* [Facebook Send HTTP API](https://developers.facebook.com/docs/messenger-platform/reference/send-api)