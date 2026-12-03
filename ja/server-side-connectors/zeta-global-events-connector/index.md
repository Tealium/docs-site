---
title: Zeta Global Eventsコネクタ構成ガイド
description: Event StreamingからZetaのTrack Event REST APIに行動イベントを送信するためのZeta Global Eventsコネクタを構成します。
url: https://docs.tealium.com/ja/server-side-connectors/zeta-global-events-connector/
---
## API情報

このコネクタは、次のベンダーAPIを使用します。

* API名：Zeta Global API
* APIバージョン：ver2
* APIエンドポイント：`https://api.zetaglobal.net/`
* ドキュメント：[Zeta Global API](https://docs.zetaglobal.com/reference/track-an-event-rest)

## 構成

コネクタマーケットプレイスに移動し、新しいコネクタを追加します。詳細については、[about-connectors](https://docs.tealium.com/about-connectors/)を参照してください。

コネクタを追加した後、認証モードを選択し、そのモードの構成を行います。

* **Refresh Token**：（JWT認証）ZMPのリフレッシュトークン（ZMP > Settings > Integrations > Keys & Apps）。新しい構成にはこちらを使用してください。
* **Access Token**：（Basic認証）ZMPのアクセストークン。コネクタは、この値をHTTP Basic Authorizationヘッダーのパスワードとして送信します。ユーザー名は`api`に固定されています。既存のBasic認証構成は引き続き機能します。
* **Site ID**：ZMPのサイトID。コネクタは、APIリクエストパス（例：`https://api.zetaglobal.net/ver2/{site_id}/activities`）でこの値を使用します。

コネクタを構成したら、**Done**をクリックします。

## アクション

| アクション名 | 訪問プロファイル | イベントデータ |
| --- | :---: | :---: |
| Track Event | ✗ | ✓ |
| Track Events (Batch) | ✗ | ✓ |
| Track Event with Identify | ✗ | ✓ |

### Track Event

#### アクティビティデータ

Tealium属性を`activity`の最上位フィールドにマッピングします。

| パラメータ | 説明 |
| --- | --- |
| Event | （必須）イベントの名前。イベント名は、ZMPで構成されているイベント命名と一致する必要があります。 |
| Timestamp | ISO-8601形式のイベント時刻（例：`2026-08-07T15:56:00Z`）。エポックミリ秒を指定すると、422 Invalid date formatエラーで拒否されます。マッピングされていない場合、Zetaが独自のサーバー時刻を構成します。 |
| Sub-Site IDs | `activity.sub_site_ids`の最上位配列として送信される、1つ以上の子アカウントID。単一の値は、要素が1つの配列に正規化されます。 |

追加したカスタムキーは、コネクタによって最上位の`activity`オブジェクトに配置されます。カスタムキーで予約済みフィールドの`event`、`timestamp`、`subscriber`、`identify_person`、`properties`、`sub_site_ids`を上書きすることはできません。

#### サブスクライバーデータ

イベントに関連付けられた人物について、Tealium属性を`activity.subscriber`フィールドにマッピングします。

| パラメータ | 説明 |
| --- | --- |
| UID | `activity.subscriber.uid`として送信される人物の一意の識別子。Zetaが複数のイベントを1つのプロファイルに関連付けられるように、UIDはイベント間で一貫している必要があります。UID、Unique Client IDのペア、またはBSINのうち、少なくとも1つが必要です。いずれも含まれないイベントはスキップされます。 |
| BSIN | 匿名訪問の暗号化されたZeta BSIN。通常はZync Cookieから取得されます。明示的にマッピングされていない場合、デフォルトで`cp.bsin`イベント属性が使用されます。マッピングされている場合、コネクタはZeta Identify APIから匿名ID（`anon_id`）を解決し、セッション内の後続イベントでそのIDを使用します。`anon_id`が解決されている場合、UIDは必要ありません。 |
| Unique Client ID Name | `subscriber.unique_client_id`エントリの識別子タイプ。**Unique Client ID Value**と併せてマッピングします。識別子タイプは、使用前にZMPへ登録する必要があります。未登録の名前は202で受け入れられますが、通知なく破棄されます。 |
| Unique Client ID Value | `subscriber.unique_client_id`エントリの識別子値。**Unique Client ID Name**と併せてマッピングします。 |

このアクションでは`identify_person`が構成されないため、サブスクライバーの名前フィールドと連絡先は使用できません。サブスクライバーの名前フィールドと連絡先をマッピングするには、Track Event with Identifyアクションを使用してください。

#### プロパティデータ

任意。Tealium属性を`activity.properties`内のキーにマッピングします。

| パラメータ | 説明 |
| --- | --- |
| Order ID | `properties.order_id`にマッピングされる注文識別子。 |
| Item ID | `properties.items[].id`にマッピングされるアイテム識別子。 |
| Item SKU | `properties.items[].sku`にマッピングされるアイテムSKU。 |
| Item Resource Type | `properties.items[].resourceType`にマッピングされるアイテムのリソースタイプ。デフォルトは`product`です。 |
| Item Price | `properties.items[].price`にマッピングされるアイテム価格。 |
| Item Quantity | `properties.items[].quantity`にマッピングされるアイテム数量。 |
| Item Product Name | `properties.items[].productname`にマッピングされる商品名。 |
| Item Category | `properties.items[].category`にマッピングされるアイテムカテゴリ。 |
| Item Subcategory | `properties.items[].subcategory`にマッピングされるアイテムサブカテゴリ。 |
| Item Size | `properties.items[].size`にマッピングされるアイテムサイズ。 |
| Item URL | `properties.items[].url`にマッピングされるアイテムURL。 |
| Disable E-commerce Automapping | デフォルトでは、TealiumのEコマース変数（`_corder`、`_cprod`、`_csku`、`_cprice`、`_cquan`、`_cprodname`、`_ccat`、`_ccat2`、`dom.url`）が`activity.properties`に自動的にマッピングされます。Eコマースの自動マッピングを無効にするには、このチェックボックスを選択します。明示的なProperties Dataマッピングは、常に自動マッピングより優先されます。 |

コネクタは、Itemフィールド（**Item ID**から**Item URL**まで）をインデックス位置に基づいて組み合わせ、`properties.items[]`内の各アイテムオブジェクトを構築します。各Item属性は配列に解決される必要があり、すべての配列の長さが同じでなければなりません。

追加したカスタムキーは、コネクタによって`activity.properties`の下に配置されます。

**テンプレート**

テンプレートを使用すると、フラットなキーと属性のマッピングでは表現できない、ネストされたJSON構造を構築できます。

| パラメータ | 説明 |
| --- | --- |
| Template — nested value | テンプレートをカスタムキーにマッピングし、レンダリングされたJSON（オブジェクト、配列、またはスカラー）を`properties`内のそのキーの下にネストします。 |
| Template — Items list | アイテムオブジェクトのJSON配列をレンダリングするテンプレートを**Items**オプションにマッピングし、`properties.items[]`リスト全体を一度に構成します。標準のZetaアイテムフィールド名は、`id`、`sku`、`resourceType`、`price`、`quantity`、`productname`、`category`、`subcategory`、`size`、`url`です。各アイテムオブジェクト内のその他のキーは、変更されずにZetaへ渡されます。マッピングされたItemsリストテンプレートは、個別のItemフィールドマッピングを置き換えます。マッピングされたItemsリストと個別のItemフィールドマッピングは、どちらもEコマースの自動マッピングより優先されます。自動マッピングによって`items[]`が構成されるのは、アイテムが明示的にマッピングされていない場合のみです。 |

### Track Events (Batch)

#### バッチ制限

このアクションでは、ベンダーへの大容量データ転送に対応するために、バッチリクエストを使用します。並列処理により、イベントが順不同でベンダーに到達する場合があります。順序が重要な場合は、イベントにシーケンス値を追加してください。詳細については、[バッチアクション](https://docs.tealium.com/batched-actions/)を参照してください。次のいずれかのしきい値に達するか、プロファイルがパブリッシュされるまで、リクエストはキューに保持されます。

* リクエストの最大数：100
* 最も古いリクエストからの最大経過時間：10分
* リクエストの最大サイズ：1 MB

このアクションのアクティビティデータ、サブスクライバーデータ、およびプロパティデータの構成は、[Track Event](#track-event)と同じです。

このバッチアクションでは`identify_person`が構成されないため、サブスクライバーの名前フィールドと連絡先は使用できません。サブスクライバーの名前フィールドと連絡先をマッピングするには、Track Event with Identifyアクションを使用してください。

### Track Event with Identify

#### アクティビティデータ

Tealium属性を`activity`の最上位フィールドにマッピングします。

| パラメータ | 説明 |
| --- | --- |
| Event | （必須）イベントの名前。イベント名は、ZMPで構成されているイベント命名と一致する必要があります。 |
| Timestamp | ISO-8601形式のイベント時刻（例：`2026-08-07T15:56:00Z`）。エポックミリ秒を指定すると、422 Invalid date formatエラーで拒否されます。マッピングされていない場合、Zetaが独自のサーバー時刻を構成します。 |
| Sub-Site IDs | `activity.sub_site_ids`の最上位配列として送信される、1つ以上の子アカウントID。単一の値は、要素が1つの配列に正規化されます。 |

追加したカスタムキーは、コネクタによって最上位の`activity`オブジェクトに配置されます。カスタムキーで予約済みフィールドの`event`、`timestamp`、`subscriber`、`identify_person`、`properties`、`sub_site_ids`を上書きすることはできません。
#### サブスクライバーデータ

Tealium属性を、イベントに関連付けられた人物の`activity.subscriber`フィールドにマッピングします。

| パラメータ | 説明 |
| --- | --- |
| UID | `activity.subscriber.uid`として送信される人物の一意の識別子。Zetaが複数のイベントを1つのプロファイルに関連付けられるよう、UIDはイベント間で一貫している必要があります。UID、一意のクライアントIDのペア、またはBSINのうち、少なくとも1つが必要です。これらがいずれもないイベントはスキップされます。 |
| BSIN | 匿名訪問の暗号化されたZeta BSIN。通常はZync Cookieから取得されます。明示的にマッピングされていない場合、デフォルトで`cp.bsin`イベント属性が使用されます。マッピングされている場合、コネクタはZeta Identify APIから匿名ID（`anon_id`）を解決し、セッション内の後続イベントで使用します。`anon_id`が解決される場合、UIDは必要ありません。 |
| 一意のクライアントID名 | `unique_client_ids`リスト内のエントリに使用する識別子タイプ。**一意のクライアントID値**と併せてマッピングします。1回の呼び出しにつき最大25個の識別子ペアを指定できます。識別子タイプは、使用前にZMPへ登録する必要があります。未登録の名前も202レスポンスで受け入れられますが、通知なしで破棄されます。 |
| 一意のクライアントID値 | `unique_client_ids`リスト内のエントリに使用する識別子値。**一意のクライアントID名**と併せてマッピングします。 |
| 名 | 人物の名。このアクションでは`identify_person`が構成されるため、プロファイルに保存されます。 |
| 姓 | 人物の姓。このアクションでは`identify_person`が構成されるため、プロファイルに保存されます。 |
| 氏名 | 人物のフルネーム。このアクションでは`identify_person`が構成されるため、プロファイルに保存されます。 |

#### 連絡先データ

任意。Tealium属性を`subscriber.contacts[]`のフィールドにマッピングし、メールまたは電話チャネルをプロファイルに関連付けます。


<blockquote>
Zetaでは、新しいプロファイルにのみ連絡先が関連付けられます。既存のプロファイルでは、連絡先データセクションは無視されます。
</blockquote>


| パラメータ | 説明 |
| --- | --- |
| 連絡先の値 | （必須）連絡先のメールアドレスまたは電話番号。他の連絡先フィールドを1つでもマッピングする場合は必須です。 |
| 連絡先タイプ | 連絡先のタイプ：`email`または`phone`。デフォルトは`email`です。 |
| プリファレンス | 連絡先のプリファレンス（例：`standard`または`billing`）。デフォルトは`standard`です。追加のプリファレンスはZMPで構成します。 |
| 購読ステータス | 購読ステータス：`new`、`active`、`inactive`、または空白。デフォルトは`active`です。空白またはnull値の場合、既存の連絡先では現在のステータスが維持され、新しい連絡先では`new`が構成されます。連絡先にメッセージが送信されるまで、`new`ステータスが維持されます。 |
| 強制的にアクティブ化 | 連絡先を作成する際、デフォルトの`new`ステータスを適用しない場合に選択します。 |
| 非アクティブの理由 | 非アクティブな連絡先が非アクティブである理由（例：`unsubscribed`）。 |
| ダブルオプトインステータス | ダブルオプトインのステータス：`single`または`double`。 |
| 電話タイプ | 電話のタイプ：`mobile`または`landline`。電話連絡先にのみ適用されます。 |
| 最終クリック日時 | 最後にメッセージがクリックされた日時のタイムスタンプ（ISO-8601形式）。 |
| 最終開封日時 | 最後にメッセージが開封された日時のタイムスタンプ（ISO-8601形式）。 |
| 最終送信日時 | 最後にメッセージが送信された日時のタイムスタンプ（ISO-8601形式）。 |
| 登録日時 | 連絡先が登録された日付（ISO-8601形式、例：`2015-01-02T05:30:21Z`）。デフォルトは作成日です。 |

追加したカスタムキーは、コネクタによって連絡先の`contact_properties`オブジェクトに書き込まれます。

**テンプレート**

フラットなキーと属性のマッピングでは表現できない、ネストされたJSON構造を構築するには、テンプレートを使用します。

| パラメータ | 説明 |
| --- | --- |
| テンプレート — ネストされた値 | テンプレートをカスタムキーにマッピングし、レンダリングされたJSONを`contact_properties`内のそのキーの下にネストします。 |
| テンプレート — 連絡先リスト | 連絡先オブジェクトのJSON配列をレンダリングするテンプレートを**連絡先**オプションにマッピングし、Zetaの連絡先フィールド名を使用して`subscriber.contacts[]`リスト全体を一度に構成します。連絡先リストのテンプレートをマッピングすると、個別の連絡先フィールドのマッピングが置き換えられます。 |

#### プロパティデータ

任意。Tealium属性を`activity.properties`内のキーにマッピングします。

| パラメータ | 説明 |
| --- | --- |
| 注文ID | 注文識別子。`properties.order_id`にマッピングされます。 |
| 商品ID | 商品識別子。`properties.items[].id`にマッピングされます。 |
| 商品SKU | 商品SKU。`properties.items[].sku`にマッピングされます。 |
| 商品リソースタイプ | 商品リソースタイプ。`properties.items[].resourceType`にマッピングされます。デフォルトは`product`です。 |
| 商品価格 | 商品価格。`properties.items[].price`にマッピングされます。 |
| 商品数量 | 商品数量。`properties.items[].quantity`にマッピングされます。 |
| 商品名 | 商品名。`properties.items[].productname`にマッピングされます。 |
| 商品カテゴリ | 商品カテゴリ。`properties.items[].category`にマッピングされます。 |
| 商品サブカテゴリ | 商品サブカテゴリ。`properties.items[].subcategory`にマッピングされます。 |
| 商品サイズ | 商品サイズ。`properties.items[].size`にマッピングされます。 |
| 商品URL | 商品URL。`properties.items[].url`にマッピングされます。 |
| Eコマース自動マッピングを無効化 | デフォルトでは、TealiumのEコマース変数（`_corder`、`_cprod`、`_csku`、`_cprice`、`_cquan`、`_cprodname`、`_ccat`、`_ccat2`、`dom.url`）が`activity.properties`に自動的にマッピングされます。Eコマースの自動マッピングを無効にするには、このチェックボックスを選択します。明示的なプロパティデータのマッピングは、常に自動マッピングより優先されます。 |

コネクタは、商品フィールド（**商品ID**から**商品URL**まで）をインデックス位置に基づいて組み合わせ、`properties.items[]`内の各商品オブジェクトを構築します。各商品属性は配列として解決される必要があり、すべての配列の長さが同じである必要があります。

追加したカスタムキーは、コネクタによって`activity.properties`の下に配置されます。

**テンプレート**

フラットなキーと属性のマッピングでは表現できない、ネストされたJSON構造を構築するには、テンプレートを使用します。

| パラメータ | 説明 |
| --- | --- |
| テンプレート — ネストされた値 | テンプレートをカスタムキーにマッピングし、レンダリングされたJSON（オブジェクト、配列、またはスカラー）を`properties`内のそのキーの下にネストします。 |
| テンプレート — 商品リスト | 商品オブジェクトのJSON配列をレンダリングするテンプレートを**商品**オプションにマッピングし、`properties.items[]`リスト全体を一度に構成します。Zetaの標準商品フィールド名は、`id`、`sku`、`resourceType`、`price`、`quantity`、`productname`、`category`、`subcategory`、`size`、`url`です。各商品オブジェクト内のその他のキーは、変更されずにZetaへ渡されます。商品リストのテンプレートをマッピングすると、個別の商品フィールドのマッピングが置き換えられます。マッピングされた商品リストと個別の商品フィールドのマッピングは、どちらもEコマースの自動マッピングより優先されます。`items[]`が明示的にマッピングされていない場合にのみ、自動マッピングによって`items[]`が構成されます。 |