---
title: Context API エンドポイント
description: この記事では、Context API エンドポイントについて説明します。
url: https://docs.tealium.com/ja/server-side/context-api/endpoint/
---

<blockquote>
このページのエンドポイントは、アクセス構成が**公開**のエンジンに適用されます。認証が必要なエンジンの場合は、Developer Portal で Context API をサブスクライブし、そこにある API リファレンスを使用して認証済みリクエストを行ってください。詳細については、[dev-portal-api-catalog](https://docs.tealium.com/dev-portal-api-catalog/)を参照してください。
</blockquote>


## 仕組み

Context API エンジンは、リージョン、アカウント、プロファイルに固有のエンドポイントを作成します。各エンジンは、それぞれのエンドポイントに一意のエンジン ID を割り当てます。

エンジンを有効にし、訪問がアクティブなセッションを記録してシステム内でイベントを生成すると、その訪問のデータが利用可能になります。まだアクティブなセッションを記録していない訪問のデータをリクエストした場合、API はデータを返しません。

訪問データを取得するには、[Advanced JavaScript Code Extension](https://docs.tealium.com/advanced-javascript-code-extension/) を構成して、Context API エンドポイントにリクエストを送信します。

## GET メソッド

GET メソッドを使用して、Context API エンジンで指定したオーディエンス、バッジ、属性のデータを取得します。

### Tealium 匿名訪問 ID

```bash
GET  https://personalization-api.{REGION}.prod.tealiumapis.com/personalization/accounts/{ACCOUNT}/profiles/{PROFILE}/engines/{ENGINE_ID}/visitors/{IDENTIFIER}?suppressNotFound={SUPPRESS_NOT_FOUND}
```

このコマンドでは、次のパラメータを使用します。

| **パラメータ** |**型**| **説明**|
|---| ---| ---|
|`identifier` |文字列<br>パスパラメータ| Tealium 匿名訪問 ID。|
| `suppressNotFound`| ブール値<br>クエリパラメータ | 訪問が見つからない場合に返されるレスポンスの種類を決定します。デフォルトは `false` です。<ul><li>`true` - 空のレスポンス本文とともに HTTP 200 コードを返します。</li><li>`false` - HTTP 404 コードを返します。</li></ul>|

<a id="visitor-id-attribute"></a>

### 属性値による検索

このメソッドを使用して、訪問 ID 属性の値、またはエンジンの**セカンダリ訪問検索**構成で選択した文字列属性の値によって訪問を取得します。エンジン構成の詳細については、[セカンダリ訪問検索の構成](https://docs.tealium.com/context-api-manage-engines/#configure-a-secondary-visitor-lookup)を参照してください。

```bash
GET  https://personalization-api.{REGION}.prod.tealiumapis.com/personalization/accounts/{ACCOUNT}/profiles/{PROFILE}/engines/{ENGINE_ID}?attributeId={attributeId}&attributeValue={attributeValue}&suppressNotFound={SUPPRESS_NOT_FOUND}
```

このコマンドでは、次のパラメータを使用します。

| **パラメータ** |**型**| **説明**|
|---| ---| ---|
|`attributeId` |文字列<br>クエリパラメータ| アカウントの検索属性に割り当てられた数値 UID。検索属性は、[訪問 ID 属性](https://docs.tealium.com/visitor-id-attribute/)、またはエンジンの**文字列属性**ドロップダウンで選択した訪問スコープの文字列属性です。検索属性をエンジンのレスポンスペイロードに含める必要はありません。|
|`attributeValue`|文字列<br>クエリパラメータ | 検索する値。特殊文字を含む値は URL エンコードする必要があります。|
| `suppressNotFound`| ブール値<br>クエリパラメータ | 訪問が見つからない場合に返されるレスポンスの種類を決定します。デフォルトは `false` です。<ul><li>`true` - 空のレスポンス本文とともに HTTP 200 コードを返します。</li><li>`false` - HTTP 404 コードを返します。</li></ul>|

検索では、1 人の訪問のエンジンペイロードが返されます。複数の訪問が同じ属性値を共有している場合は、直近にエンジンへ書き込まれた訪問が返されます。

文字列属性によって訪問プロファイルがステッチされることはありません。同じ値を共有していても、一致する訪問が単一のプロファイルに統合されることはありません。

訪問の属性値が変更された場合でも、同じ値を持つ別の訪問がエンジンに書き込まれるまでは、古い値による検索でその訪問が引き続き返されます。レスポンスには、変更前に取得されたペイロードが含まれます。たとえば、電話番号が再割り当てされた後、新しい所有者が同じ番号でエンジンに書き込まれるまでは、以前の所有者のペイロードが返されます。

匿名 ID とセカンダリ訪問 ID の詳細については、[匿名 ID、ユーザー識別子、訪問 ID 属性](https://docs.tealium.com/anonymous-user-visitor-id-attributes/)を参照してください。

## オブジェクト

Context API は、エンジン構成で指定したオーディエンス、バッジ、属性のフィールドを含む JSON オブジェクトとして訪問データを返します。

次の表は、Context API でサポートされているデータ型をまとめたものです。

* バッジ
* ブール値
* 日付
* 数値
* 文字列

PII としてマークされた属性はサポートされていません。

次の本文例に示すように、オーディエンスと訪問属性を UID または名前で返すように構成できます。

### 名前の例

次の例は、属性名を使用する一般的な JSON ペイロードを示しています。

```json
{
    "audiences": [
        "30 Days Since Last Login"
    ],
    "badges": [
        "Frequent visitor"
    ],
    "metrics": {
        "Total direct visits": 1
    },
    "properties": {
        "Company Name": "<attr_value>"
    },
    "flags": {
        "Returning visitor": false
    },
    "dates": {
        "First visit": 1491233145706
    }
}

```

### UID の例

次の例は、属性の UID を使用する一般的な JSON ペイロードを示しています。

```json
{
    "audiences": [
        "tealium_main_205"
    ],
    "badges": [
        "31"
    ],
    "metrics": {
        "15": 1
    },
    "properties": {
        "27330": "<attr_value>"
    },
    "flags": {
        "27": false
    },
    "dates": {
        "23": 1491233145706
    }
}
```

## ヘッダー

Context API リクエストには、次の HTTP ヘッダーが必要です。

* **Referer** - ドメイン許可リストと比較される値。リファラーと許可リストが一致しない場合、リクエストは拒否されます。
  * 例：`https://www.example.com/`
* **Origin** - JavaScript から API を呼び出す際の CORS エラーに対処するために使用される値。
  * 例：`https://www.example.com/`

### エラーメッセージ

このエンドポイントで発生する可能性のあるエラーメッセージは次のとおりです。

|**ステータスコード**|**説明**|
|---|---|
|200 |ステータス OK。リクエストは成功しました。|
|400 |不正なリクエストです。|
|401 |エンジンには認証が必要です。Developer Portal で Context API をサブスクライブし、`Authorization` ヘッダーにベアラートークンを含めてください。詳細については、[dev-portal-subscriptions](https://docs.tealium.com/dev-portal-subscriptions/)を参照してください。|
|403 |Context API エンジンが有効になっていません。|
|404 |見つかりません。Tealium 訪問 ID のデータはデータベースに保存されていません。|