---
title: Functions ライター AI アシスタント
description: Functions ライター AI アシスタントを使用して、データ変換関数、イベント関数、訪問関数の JavaScript コードを生成、編集、デバッグします。
url: https://docs.tealium.com/ja/server-side/functions/ai-assistant/
---
Functions ライターは、関数コードエディター専用に構築された AI アシスタントの機能です。

Functions AI アシスタントでは、次のことができます。

* 関数コードを作成および編集する。
* テストペイロードを生成する。
* 既存の関数コードをデバッグし、説明する。
* パフォーマンス、個人を特定できる情報（PII）の処理、エラー処理に関するベストプラクティスを提案する。

AI アシスタントを開くには、関数コードエディターで **AI に質問**をクリックします。

![](https://docs.tealium.com/images/server-side/functions-ai-assistant.png)

## 要件

この機能を使用するには、次の要件を満たす必要があります。

* アカウント管理者が **AI 構成**で **Productivity Agents** を有効にし、使用可能にするプロファイルを選択する必要があります。Functions ライターは Productivity Agents の一部です。詳細については、[Tealium AI の機能](https://docs.tealium.com/ai-features/)を参照してください。

## 仕組み

Functions AI アシスタントは、現在開いている関数専用のチャットセッションを提供します。AI アシスタントを開き、必要な内容を平易な英語で説明します。Functions AI アシスタントは、現在の関数に対応する JavaScript コード、トリガールール、またはテストペイロードを生成して応答します。

AI アシスタントは、関数の構成を変更する前に、必ず操作の確認を求めます。

![](https://docs.tealium.com/images/server-side/functions-ai-assistant-response.png)

### セッションコンテキスト

AI アシスタントには、現在の関数のコンテキストが自動的に含まれます。このコンテキストには、関数コード、有効なトリガールール、テストペイロード、アカウントとプロファイルの詳細、および定義済み属性が含まれます。関数が開いている間は、チャットウィンドウを閉じて再度開いた場合でも、AI アシスタントによってコンテキストが維持されます。

セッションは、操作がない状態が 30 分間続いた場合、または関数ウィンドウを閉じた場合に期限切れになります。関数を開くたびに、新しい AI チャットセッションが開始されます。

### データ変換関数

AI アシスタントは、有効なランタイムを読み取り、それに応じてコードを生成します。データ変換関数を開いている場合は、次の制約が適用されます。

* AI アシスタントは同期コードのみを生成します。`fetch`、`async`、`await`、Promise、およびネットワーク I/O の呼び出しは除外されます。
* 生成されたコードは `event.data.udo` を直接変更し、`event` を再代入しません。
* 生成されたコードは、`tealium_` プレフィックスを持つ属性に書き込むことができません。

詳細については、[データ変換関数について](https://docs.tealium.com/about-data-transformation-functions/)を参照してください。

### イベント関数と訪問関数

イベント関数と訪問関数は、非同期操作と外部 HTTP 呼び出しをサポートするランタイムで実行されます。イベント関数または訪問関数を開いている場合、AI アシスタントは次の処理を行うコードを生成できます。

* 外部 HTTP 呼び出しを行う。
* `helper.getAuth()` を使用して、保存されている認証資格情報にアクセスする。
* `track()` を使用してイベントを再送信する。

詳細については、[イベント関数と訪問関数](https://docs.tealium.com/event-visitor-functions-v3/)を参照してください。

## Functions AI アシスタントを使用する

Functions AI アシスタントを使用するには、次の手順に従います。

1. **サーバーサイド > 関数**に移動します。
1. 関数を開くか、新しい関数を作成します。
1. コードエディターで **AI に質問**をクリックし、AI アシスタントパネルを開きます。
1. 関数に実行させる処理を説明するか、関数について質問します。説明が具体的であるほど、結果の精度が高くなります。例については、[プロンプトの例](#example-prompts)を参照してください。
1. 応答を確認して変更を適用するか、チャットを続けて調整します。

### 変更を適用する

AI アシスタントがコードまたはテストペイロードを生成すると、現在の関数またはペイロードを生成された内容で置き換えることを確認するボタンが表示されます。

**このコードを関数で使用**または**このテストペイロードを使用**をクリックすると、既存のコードまたはテストペイロードがすべて置き換えられます。

## プロンプトの例

次の例は、関数タイプごとにタスクを説明する方法を示しています。

**データ変換関数**

```wrap
Trim whitespace and lowercase the customer_email field.
```

```wrap
Hash customer_email with SHA-256 and store the result in customer_email_hashed. Lowercase the email before hashing. Keep the original field.
```

```wrap
Set customer_segment to high_value if order_total is greater than 500, otherwise set it to standard.
```

**イベント関数と訪問関数**

```wrap
When tealium_event equals purchase, POST order_id, order_total, and customer_email from event.data.udo to https://api.example.com/orders as JSON. Use a Bearer token from auth key "orders_token". Skip the call if order_id is missing.
```

```wrap
Using customer_id from event.data.udo, call GET https://api.example.com/customers/{customer_id} with a Bearer token from auth key "crm_token". Extract loyalty_tier from the response and re-track it with track() alongside the original tealium_event.
```

**テストペイロード**

```wrap
Generate a test payload for a purchase event with two products.
```

```wrap
Create a test payload where customer_email is missing, to test the null guard.
```

```wrap
Give me a test payload that satisfies the trigger rule you just created.
```

**既存コードのデバッグと説明**

```wrap
Review my current code and identify any edge cases I have not handled.
```

```wrap
Explain how my current trigger rule works.
```

## レート制限

Tealium は、複数の AI 機能にわたるトークン使用量をアカウントレベルで追跡します。アカウントレベルの上限を超えた場合、上限がリセットされるまで AI 機能を使用できません。上限に達すると、AI アシスタントにリセット時刻が表示されます。