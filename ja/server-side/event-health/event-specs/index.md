---
title: イベント仕様
description: イベント仕様は、受信データの品質を検証するための仕組みです。
url: https://docs.tealium.com/ja/server-side/event-health/event-specs/
---
## 仕組み

イベント仕様（イベントスペックとも呼ばれます）は、イベントで想定される[データレイヤー](https://docs.tealium.com/an-introduction-to-the-data-layer/)を定義します。[ライブイベントチャート](https://docs.tealium.com/about-live-events/)または[イベント仕様の詳細ビュー](https://docs.tealium.com/manage-event-specifications/)を使用して、イベントデータをリアルタイムで検証できます。

イベント仕様では、以下を定義します。

* **イベント名：** `tealium_event` 属性の値によって、イベントとそれに関連付けられたイベント仕様が識別されます。たとえば、値が `video_complete` の場合、受信イベントを検証するために、`video_complete` という名前のイベント仕様が検索されます。
* **属性：** `video_id`、`video_length`、`video_platform` など、イベントに想定されるデータ。
* **データ型：** 文字列、数値、ブール値など、各属性に想定されるデータ型。
* **必須属性と任意属性：** イベントを有効とみなすために、各属性が存在する必要があるかどうか。

### イベントの検証

検証中、属性の有無、データ型、空の値、および構成されているデータ値ルールがチェックされます。

以下のいずれかの条件に該当する場合、イベントは無効です。

* 必須属性がない。
* 必須属性または任意属性のデータ型が正しくない。
* 必須または任意の文字列属性の値が空（`""`）であるか、スペースのみで構成されている。
* 必須属性または任意属性が、構成されたデータ値ルールを満たしていない。

空の値のチェックは、配列内の文字列にも適用されます。たとえば、空の文字列を含む配列（`[""]`）は検証に失敗します。

イベントに存在しない任意属性は評価されず、検証結果に影響しません。

属性に値が構成されない可能性がある場合は、その属性を任意として指定し、空の文字列（`""`）を送信する代わりにイベントから省略してください。

データ値ルールの構成については、[属性への検証ルールの追加](https://docs.tealium.com/manage-event-specifications/#add-a-validation-rule-to-an-attribute)を参照してください。


<blockquote>
検証はイベントごとに100属性までに制限されます。最初に必須属性がアルファベット順で評価され、続いて任意属性がアルファベット順で評価されます。この上限を超える属性は検証されません。
</blockquote>


イベント仕様によってデータが除外されることはありません。検証に失敗した場合でも、イベントは処理されます。

### イベント仕様の例

次の例は、`video_complete` イベントの属性と値を示しています。

```json
{
    "tealium_event": "video_complete",
    "video_id": "xWlEk2i9r5Q",
    "video_length": 300,
    "video_name": "How to track videos in Tealium",
    "video_platform": "YouTube"
}
```

次の画像は、`video_complete` イベントのイベント仕様を示しています。

![](https://docs.tealium.com/images/server-side/whiteui-eventspecifications-videocomplete.png)
<!-- GAP：whiteui-eventspecifications-videocomplete.png を、各属性に定義された型（String、Number）、4つの必須属性で有効になっている必須構成、および任意の String 属性としての video_quality を示す video_complete 仕様のスクリーンショットに置き換える -->

* `tealium_event` 属性は、イベントを `video_complete` として識別します。
* **Definitions** テーブルには、想定される属性、そのデータ型、および各属性が必須かどうかが表示されます。

### メリット

イベント仕様は、以下に役立ちます。

* プラットフォーム間でイベント実装を標準化する。
* 受信イベントデータの品質を評価する。

## 検証ステータス属性

検証後、イベント仕様に一致するイベントのペイロードには、予約済みの文字列属性 `tealium_event_spec_status` が含まれます。

次の表では、考えられる検証結果について説明します。

| ステータス | 説明 |
|---|---|
| `PASS` | イベントがイベント仕様に一致し、検証に合格しています。 |
| `FAIL` | イベントがイベント仕様に一致していますが、検証に失敗しています。 |
| 存在しない | イベントがイベント仕様に一致しないため、ペイロードに属性は追加されません。 |

`tealium_event_spec_status` 属性は予約されています。受信イベントにこの属性がすでに含まれている場合、なりすましを防ぐため、処理前にその値が削除されます。

ダウンストリームシステムで検証ステータスを使用するには、`tealium_event_spec_status` を[イベント属性](https://docs.tealium.com/manage-es-attributes/)として定義します。エンリッチメントは必要ありません。

属性を定義すると、コネクタ、イベントフィード、およびイベント属性をサポートするその他の機能で使用できます。

## イベント仕様の統計を表示する

![](https://docs.tealium.com/images/server-side/event-health-table.png)

**Event Health** ウィンドウには、イベント仕様全体の集計統計と、個々のイベント仕様の統計が表示されます。期間を選択すると、その期間の統計を表示できます。

**Event Health** ウィンドウには、以下の統計が表示されます。

* **Total Volume**  
選択した期間内に受信したイベントの総数。
* **Valid Events**  
有効なイベント仕様に一致し、検証に合格したイベントの数。
* **Invalid Events**  
イベント仕様に一致しているものの、検証に失敗したイベントの数。検証エラーを解決するには、イベントを送信するインストールコードを更新するか、イベント仕様を調整します。
* **No Spec**  
イベント仕様に一致しないイベントの数。これらのイベントには `tealium_event` 属性がないか、その値が既存のイベント仕様と一致していません。

イベントが有効または無効と判定される条件については、[イベントの検証](#event-validation)を参照してください。

**Defined Events** テーブルには、既存のすべてのイベント仕様と、各仕様の **Total Volume**、**Valid Events**、**Invalid Events**、および **No Spec** の統計が表示されます。

## イベント仕様の詳細を表示する

**Defined Events** テーブルでイベント仕様をクリックすると、その詳細が表示されます。

ページ上部には、その仕様に一致するイベントの総数や、有効、無効、仕様なしの各イベントの割合など、イベント仕様の統計が表示されます。

**Definitions** テーブルには、想定される属性、そのデータ型、および各属性が必須かどうかが表示されます。

### コードサンプル

イベント仕様の詳細ウィンドウで **Code** をクリックし、データソースを選択すると、イベント仕様のベースコードと例が表示されます。

次の例は、`My iOS App` という名前のデータソースにおける `video_complete` イベントのトラッキングコードを示しています。

![](https://docs.tealium.com/images/server-side/whiteui-eventstream-eventspecifications-viewcode.png)

## ライブイベントでのイベント仕様

イベント仕様を作成してトラッキングコードを実装したら、ライブイベントチャートを使用して受信イベントをリアルタイムで表示し、そのデータ品質を評価します。

詳細については、[ライブイベント](https://docs.tealium.com/about-live-events/#filter-by-specification-status)を参照してください。