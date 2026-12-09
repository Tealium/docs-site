---
title: AudienceDBデータガイド
description: この記事では、Tealium DataAccess AudienceDBで利用できるデータについて説明します。
url: https://docs.tealium.com/ja/server-side/data-storage/audiencedb-eventdb/audiencedb-data-guide/
---
## 仕組み

AudienceDBは、訪問レベルと訪問レベルの両方のデータを、Amazon Redshift™内のPostgres互換データベースに保存します。保存されたデータは、任意のSQLクライアントまたはビジネスインテリジェンス（BI）ツールを使用して直接クエリおよび分析できます。

AudienceDBを有効にすると、顧客データプラットフォーム（CDP）のデータを保存するデータベースがAmazon Redshift™に作成されます。新しいデータベースには、保存可能な各データ型に対応するテーブルが含まれます。訪問レベルのデータに関連するデータは、接頭辞 `visit_` が付いたテーブルに保存されます。訪問レベルのデータに関連するデータは、接頭辞 `visitor_` が付いたテーブルに保存されます。クエリを記述しやすくするため、テーブルに加えて複数のビューも作成されます。

AudienceDBを初めて使用する場合は、[AudienceDBとEventDBの操作](https://docs.tealium.com/audiencedb-and-eventdb/)で基本事項を確認してください。

## EventDBとAudienceDBの図

イベント、訪問、訪問の各属性は、EventDBとAudienceDBで連携して機能します。次の図は、EventDB属性とAudienceDB属性の関係を示しています。特定の訪問または訪問に関するイベントデータを返すクエリを記述する際には、これらの関係が重要です。

![](https://docs.tealium.com/images/server-side/eventdb-and-audiencedb-diagram.jpg)

## 属性と列名

AudienceDBで有効になっている各訪問属性と訪問属性は、1つ以上のデータベーステーブルに列として表示されます。

次に、属性のデータ型と対応する列の命名規則を示します。ここで、「###」は属性IDを表します。表の例は訪問属性を示しています。訪問属性では、「visitor」の代わりに「visit」が使用されます。

|属性のデータ型|テーブルの列名|
|---| ---|
|配列|<ul><li>**テーブル**：`array_###`</li><li>**ビュー**：`visitor array - array_name (###)`</li><li>**正規化ビュー**：`visitor array - array_name`</li></ul>|
|オーディエンス<br>値 `t` はtrue、`f` はfalseを表し、オーディエンスに含まれているかどうかを示します。|<ul><li>**テーブル**：`audience_account_profile_###`</li><li>**ビュー**：`visitor - audience - audience_name (account_profile_###)`</li><li>**正規化ビュー**：`visitor - audience - audience_name`</li></ul>|
|バッジ<br>値 `t` はtrue、`f` はfalseを表し、バッジが存在するかどうかを示します。|<ul><li>**テーブル**：`badge_###`</li><li>**ビュー**：`visitor - badge - badge_name (###)`</li><li>**正規化ビュー**：`visitor - badge - badge_name`</li></ul>|
|ブール値|<ul><li>**テーブル**：`flag_###`</li><li>**ビュー**：`visitor - flag - boolean_name (###)`</li><li>**正規化ビュー**：`visitor - flag - boolean_name`</li></ul>|
|日付|<ul><li>**テーブル**：`date_###`</li></ul> <ul><li>**ビュー**：`visitor - date - date_name (###)`</li><li>**正規化ビュー**：`visitor - date - date_name`</li></ul>|
|数値|<ul><li>**テーブル**：`metric_###`</li><li>**ビュー**：`visitor - metric - metric_name (###)`</li><li>**正規化ビュー**：`visitor - metric - metric_name`</li></ul>|
|文字列セット|<ul><li>**テーブル**：`list_###`</li><li>**ビュー**：`visitor list - set_name (###)`</li><li>**正規化ビュー**：`visitor list - set_name`</li></ul>|
|文字列|<ul><li>**テーブル**：`property_###`</li><li>**ビュー**：`visitor - property - property_name (###)`</li><li>**正規化ビュー**：`visitor - property - property_name`</li></ul>|
|集計|<ul><li>**テーブル**：`visitor_tally_###_key` `visitor_tally_###_value`</li><li>**ビュー**：`visitor tally - tally_name (###) - key` `visitor tally - tally_name (###) - value`</li><li>**正規化ビュー**：`visitor tally - tally_name - key` `visitor tally - tally_name - value`</li></ul>|

## AudienceDBのテーブル

次の表では、オーディエンスデータに使用されるAudienceDBのテーブルタイプと、対応する「ビュー」および「正規化」テーブルの名前について説明します。

|データ型と説明|テーブル／ビュー／正規化テーブルの名前|
|---| ---|
|**配列**<br>配列内の各項目はテーブル内の1行となり、ゼロから始まる配列内の位置を示す `index` という追加の列が含まれます。|`visit_arrays`<br> `visit_arrays_view`<br> `visitor_arrays`<br> `visitor_arrays_view`<br> `visitor_arrays_view_normalized`|
|**文字列セット**<br>セット内の各項目はテーブル内の1行となります。|`visit_lists`<br> `visit_lists_view`<br> `visitor_lists`<br> `visitor_lists_view`<br> `visitor_lists_view_normalized`|
|**集計**<br>集計内の各項目はテーブル内の1行となり、キー用の列（接尾辞 `_key`）と値用の列（接尾辞 `_value`）がそれぞれ1つ含まれます。|`visit_tallies`<br> `visit_tallies_view`<br> `visitor_tallies`<br> `visitor_tallies_view`<br> `visitor_tallies_view_normalized`|
|**統合された訪問**<br>[訪問の統合]()の一環として、プロファイル内で統合された訪問ID。|`visitor_replaces`<br> `visitor_replaces_view`|
|**訪問**<br>現在の訪問属性と、その訪問が属するオーディエンス。|`visits`<br> `visits_view`|
|**訪問**<br>訪問属性と、その訪問が属するオーディエンス。|`visitors`<br> `visitors_view`<br> `visitors_view_normalized`|
|**訪問バッチ**|内部使用のみ|

### 訪問テーブル、ビュー、正規化ビュー

AudienceDBでは、訪問データをテーブル、ビュー、正規化ビューとして公開します。それぞれ用途が異なります。

|テーブル／ビュー名|説明|
|---|---|
|`visitors`（テーブル）|すべての状態変更を含む、各訪問のすべての履歴行が格納されます。各行には [`updated`](#the-updated-column) 時刻があります。列名には属性IDが使用されます（例：`badge_30`、`flag_5052`）。このテーブルは、監査および経時変化を調べるクエリに使用します。|
|`visitors_view`（ビュー）|最新の状態のみが格納されます（訪問ごとに1行）。つまり、各訪問について [`updated`](#the-updated-column) 時刻が最新の行です。列名には属性IDと属性名が使用されます（例：`visitor - badge - VIP (13)`）。このビューは、現在の状態をレポートするために使用します。|
|`visitors_view_normalized`（正規化ビュー）|`visitors_view` と同じ行が格納されますが、列名から属性IDが省略されます（例：`visitor - badge - VIP`）。このビューは、BIツール、および列名の一貫性を維持する必要がある固定的なダッシュボードで使用します。|
|`visitor_replaces`（テーブル）|置換されたIDを含む、統合された訪問IDマッピングのすべてのバージョンが格納されます。このテーブルは、統合履歴全体を確認するために使用します。|
|`visitor_replaces_view`（ビュー）|置換されていない最新の訪問IDのみが格納されます。このビューは、訪問IDを現在のプロファイルに解決するために使用します。|

## タイムスタンプ

AudienceDBのすべてのタイムスタンプ列では、Amazon Redshift™の型 `TIMESTAMP`（タイムゾーンなし）を使用します。値はUTCで、ミリ秒単位の精度があります。

|テーブル列|ビュー列（`*_view`）|正規化ビュー列（`visitors_view_normalized`）|説明|
|---|---|---|---|
|`updated`（visitors、visits、およびサイドテーブル）|`updated`|`updated`|この行を生成した訪問が終了した時刻。詳細については、[updated列](#the-updated-column)を参照してください。|
|`visitor_created`（visitors）|`visitor - created`|`visitor - created`|訪問プロファイルが作成された時刻。|
|`expire_at`（visitors）|`visitor - expire at`|`visitor - expire at`|訪問プロファイルの有効期限が切れる時刻。|
|`start_time`（visits）|`visit - start time`|該当なし|訪問が開始された時刻。|
|`last_event_time`（visits）|`visit - last event time`|該当なし|訪問内の最後のイベントが発生した時刻。|
|`date_###`（visitors、visits）|`visitor - date - date_name (###)`<br>`visit - date - date_name (###)`|`visitor - date - date_name`|日付属性の値。例：`visitor - date - first visit (23)`、`visitor - date - last visit (24)`。AudienceDBでは、`0001-01-01 00:00:00.000`から`9999-12-31 23:59:59.999`までの範囲外の値をNULLとして保存します。|

訪問データには正規化ビューがないため、正規化ビュー列では訪問列が「該当なし」と表示されます。
### updated 列

訪問テーブルと訪問テーブルのすべての行には、`updated` 列があります。`updated` 列には、その行を生成した訪問が終了した時刻が格納されます。[オーディエンスへのデータ入力](https://docs.tealium.com/about-audiences/#fill-an-audience)によって訪問がオーディエンスに追加されると、AudienceDB に新しい訪問行が作成されます。その行の `updated` 値には、データ入力でその訪問が処理された時刻が格納されます。

`updated` 列には、以下の時刻は格納されません。

* 訪問における最後のイベントの時刻。訪問の場合は `visits_view` の `visit - last event time`、訪問の場合は `visitor - date - last visit` を使用してください。
* 行が AudienceDB に読み込まれた時刻。

訪問は最後のイベントからしばらく経過した後に終了するため、`updated` は `visit - last event time` より後の時刻になり、通常は数分の差があります。

`visitors` テーブルでは、訪問の各状態が個別の行として記録されます。別の訪問にステッチされていない各訪問について、`visitors_view` と `visitors_view_normalized` は `updated` 値が最新の行を返します。


<blockquote>
**2026 年 10 月下旬の変更：** この変更以前は、`updated` に訪問の最後のイベントの時刻が秒単位に切り捨てられて格納されていました。`updated` を変更前にエクスポートした値と比較する場合や、増分エクスポートのウォーターマークとして `updated` を使用する場合は、一度だけ値が変動することに注意してください。
</blockquote>


### ミリ秒値の操作

Amazon Redshift™ でタイムスタンプをテキストに変換すると、小数秒の末尾のゼロが削除されるため、テキストの長さが変化します。

| 格納値 | テキスト出力 | 長さ |
|---|---|---|
| 2026-10-29 08:33:20.170 | `2026-10-29 08:33:20.17` | 22 |
| 2026-10-29 09:38:57.128 | `2026-10-29 09:38:57.128` | 23 |
| 2026-10-29 10:00:00.000 | `2026-10-29 10:00:00` | 19 |

AudienceDB のタイムスタンプを位置や固定長に基づいて解析しないでください。エクスポートまたは ETL プロセスで固定形式が必要な場合は、クエリ内で値をフォーマットしてください。

次の例では、2026 年 10 月下旬より前に使用されていた形式と同じく、秒単位の値が 19 文字で返されます。

```sql
SELECT TO_CHAR(updated, 'YYYY-MM-DD HH24:MI:SS') AS updated FROM visitors_view;
```

次の例では、ミリ秒単位の値が常に 23 文字で返されます。

```sql
SELECT TO_CHAR(updated, 'YYYY-MM-DD HH24:MI:SS.MS') AS updated FROM visitors_view;
```

次の例では、タイムスタンプ型を維持したままミリ秒を切り捨てます。

```sql
SELECT DATE_TRUNC('second', updated) AS updated FROM visitors_view;
```

AudienceDB は、変更前の行を書き換えません。これらの行には秒単位の値のみが格納されています。

## データベース構造のサンプル

以下のセクションでは、各ビューに固有の特徴と、他のビューとの相違点を判断する際に役立つよう、各ビューの構造例を示します。

### 訪問配列

次の例は、`visit_arrays` テーブルの基本的な形式を示しています。

```nohl
 visit_id                          | index | updated                 | visit_array_421
 ----------------------------------+--------------------------------------------------------------------------
 13e1a63890793caa346f90607a76c1c98 | 0     | 2018-05-17 01:03:30.344 | Smartphone
 13e1a63890793caa346f90607a76c1c98 | 1     | 2018-05-17 01:03:30.344 | Phone Charger
 13e1a63890793caa346f90607a76c1c98 | 2     | 2018-05-17 01:03:30.344 | Smartphone Case
```

### 訪問リスト

次の例は、`visit_lists` テーブルの基本的な形式を示しています。

```nohl
myexample=# select visit_id, updated, visit_list_284 from visit_lists;

 visit_id                          | updated                 | visit_list_284
 ----------------------------------+-------------------------------------------------------------------------
 13e1a63890793caa346f90607a76c1c98 | 2018-04-22 12:50:20.471 | Cell Phones & Accessories
 13e1a63890793caa346f90607a76c1c98 | 2018-04-22 12:50:20.471 | Computers and Tablets
 13e1a63890793caa346f90607a76c1c98 | 2018-04-22 12:50:20.471 | Office Supplies
```

### 訪問集計

次の例は、`visit_tallies` テーブルの基本的な形式を示しています。

```nohl
myexample=# select visit_id, updated, visit_tally_5144_key, visit_tally_5144_value from visit_tallies;

                        visit_id                                 | updated                 | visit_tally_5144_key | visit_tally_5144_value
-----------------------------------------------------------------+-------------------------+----------------------+-----------------------
19fd8716d2f8341b81f84f471b5f950873d5c88acee9c61089f286fb8b5d4903 | 2017-09-04 20:39:05.303 | Furniture            | 2
06db172cf2a8fd7f9ff882a28a14ad266ee67824c9bc3ee0b1fcc451b42cec68 | 2017-09-05 06:20:16.209 | Furniture            | 14
162e22ba6c168bff2385bcfba9d4ba8e15767d1ad8b519b3a872a2ad89d3f3dd | 2017-09-05 06:04:59.671 | Search               | 2
4225575ce21a7f9454c56c269eccfee9782e03c6f647a743f058b7b667dd3bbb | 2017-09-20 06:30:14.63  | Home                 | 1
e1e5dd5e58bc97056f8340e242205e1ec2ab0a88c94c890563399f55828638f7 | 2017-09-09 14:22:08.575 | Furniture            | 3
(5 rows)
```

### 訪問配列ビュー

次の例は、`visitor_arrays_view` テーブルの基本的な形式を示しています。

```nohl
myexample=# select "visitor - id", "index", "updated", "visitor array - cart product name (421)" from visitor_arrays_view;

 "visitor - id"                    | index | updated                 | "visitor array - cart product name (421)"
 ----------------------------------+--------------------------------------------------------------------------
 13e1a63890793caa346f90607a76c1c98 | 0     | 2018-05-17 01:03:30.344 | Smartphone
 13e1a63890793caa346f90607a76c1c98 | 1     | 2018-05-17 01:03:30.344 | Phone Charger
 13e1a63890793caa346f90607a76c1c98 | 2     | 2018-05-17 01:03:30.344 | Smartphone Case

```

### 訪問リスト

次の例は、`visitor_lists` テーブルの基本的な形式を示しています。

```nohl
myexample=# select visitor_id, updated, visitor_list_5168 from visitor_lists;

                  visitor_id                   |         updated         | visitor_list_5168
-----------------------------------------------+-------------------------+-------------------
 015e94db670900084e37016b9b7300087002f07f00432 | 2017-11-04 13:30:33.553 | Cell Phones
 015e94db670900084e37016b9b7300087002f07f00432 | 2017-11-04 13:30:33.553 | Phone Accessories
 015e94db670900084e37016b9b7300087002f07f00432 | 2017-11-04 13:30:33.553 | Office Supplies

```

### 訪問置換

次の例は、`visitor_replaces` テーブルの基本的な形式を示しています。

```nohl
myexample=# select visitor_replaces_id, visitor_id, updated from visitor_replaces where updated is not null;

                visitor_replaces_id           | visitor_id                                      | updated
----------------------------------------------+-------------------------------------------------+------------------------
015f8d82498b00132b921ecf890d00089001c08100432 | myexample_main__5216_username@gmail.com         | 2017-11-23 15:32:28.81
015f4a0302b9009e17205a49027005079001c07100c48 | myexample_main__5216_username@myexample.com     | 2017-11-24 22:50:31.105
015feb1537cc00305e319fca622400085001d07d00720 | myexample_main__5216_username@yahoo.com         | 2017-11-26 01:22:27.57
015decf4f3170011afb0979834420007e007b07600720 | myexample_main__5216_username@hotmail.com       | 2018-01-03 22:03:20.837
015e3b903e48000c7944f6af4b8e00087016907f0049e | myexample_main__5216_username@cox.net           | 2018-01-28 03:59:45.031
(5 rows)
```
### 訪問集計

次の例は、`visitor_tallies` テーブルの基本的な形式を示しています。

```nohl
myexample=# select visitor_id, updated, visitor_tally_57_key, visitor_tally_57_value from visitor_tallies;

                 visitor_id                   |         updated         | visitor_tally_57_key | visitor_tally_57_value
----------------------------------------------+-------------------------+----------------------+------------------------
015dcd068996007c1f95a24aa47002075008d06d0093c | 2017-09-01 03:14:18.519 | Safari               |                      8
015e40b27e55004ec842e2b9d0f800090001c08800408 | 2017-09-02 13:35:40.834 | Chrome               |                      2
015e34c9fd270014a6799597769a00088008808000408 | 2017-08-31 05:44:14.013 | Chrome               |                      1
(3 rows)
```

### 訪問ビュー

次の例は、`visitors_view` テーブルの基本的な形式を示しています。

```nohl
select "visitor - id", "visitor - created", "updated", "visitor - audience - bedroom shoppers (myexample_main_102)" from visitors_view limit 1;

                 visitor - id                  |    visitor - created    |        updated         | visitor - audience - bedroom shoppers (myexample_main_102)
-----------------------------------------------+-------------------------+------------------------+---------------------------------------------------------------
 015de32cbb1e00265733c8c3c5bc00080001c07800976 | 2017-08-14 23:55:46.218 | 2017-08-20 15:27:48.75 | f
(1 rows)

```

### 訪問テーブル

次の例は、`visits` テーブルの基本的な形式を示しています。`updated` 列には訪問の終了時刻が格納されるため、`last_event_time` よりも後の時刻になります。

```nohl
myexample=# select visit_id, visitor_id, start_time, last_event_time, updated, property_5300, flag_5432 from visits limit 5;

                       visit_id                                  | visitor_id                                    |       start_time        |     last_event_time     |         updated         | property_5300 | flag_5432
-----------------------------------------------------------------+-----------------------------------------------+-------------------------+-------------------------+-------------------------+---------------+-----------
4af5f070998b6e471d05a809d55c62811784c57ee196c39a599c0a352e925e01 | 015c9e257f220048ebb26bfdb68405072001c06a00bd0 | 2017-07-18 17:04:31.182 | 2017-07-18 17:39:27.516 | 2017-07-18 18:09:28.994 |               |
42fd5d3067b5472a57aa7fe6e8cf12d5d60ea2a9399d54de01bfb0b06e33bd73 | 015cc166a9b100028f7070a6e51d01049003e00d00bd0 | 2017-07-18 21:10:21.407 | 2017-07-18 21:13:32.95  | 2017-07-18 21:43:32.948 |               |
9729e709ec80bc476dc6c36c6bf33f998f92c3f2e3af5509078c6402ceff29bf | 015d56a5ec3d00128011a73f446404079001c07100838 | 2017-07-19 18:28:26.731 | 2017-07-19 18:28:26.731 | 2017-07-19 18:38:27.903 |               |
6d1c801fb894234347d27a61b9b0f82ac918bfdc36a0510ab3be8ea6a72b9038 | 015c662062aa00474d60cc4f7b4005072001c06a00bd0 | 2017-07-19 19:30:08.64  | 2017-07-19 19:30:08.64  | 2017-07-19 19:40:12.802 |               |
c97a0a0c9dfc4cb58e23dbfdb98528cddc8a989c9d65f0e6fd89ffdc5e82c727 | 015c662062aa00474d60cc4f7b4005072001c06a00bd0 | 2017-07-19 21:33:00.329 | 2017-07-19 21:33:00.329 | 2017-07-19 21:43:02.803 |               |
(5 rows)
```

## スティッチされた訪問について

AudienceDB では、スティッチされた訪問について、visitors テーブル内で維持される訪問プロファイルは 1 つだけです。スティッチされた訪問の訪問プロファイルは、ID は異なりますが、1 つのプロファイルとして扱われます。これを実現するため、`visitor_replaces` テーブルには、置き換えられた `visitor_ids` を参照するための検索方法が用意されています。

Visitor Replaces テーブルの例：

|`visitor_replaces_id`| `visitor_id`|
|---| ---|
|1| 3|
|2| 3|
|4| 6|
|5| 6|

このテーブルでは、次のようになります。

* Visitor1 と Visitor2 は Visitor3 にスティッチされています。
* Visitor4 と Visitor5 は Visitor6 にスティッチされています。

必要に応じて、上記の情報を使用して `visitors` テーブルを `visits` テーブルまたは EventDB テーブルに結合できます。

EventDB のイベントを AudienceDB に結合するには、次のようにします。

* スティッチされていない訪問については、`events_x` を `visitors` テーブルに直接結合します。
* スティッチされた訪問については、次の例に示すように、`visitor_replaces` テーブルを介して結合します。

```sql
SELECT e."event - id", v."visitor - id"
FROM account__profile.events_view__all_events__all_events e
LEFT JOIN account__profile.visitor_replaces_view r ON e."event - visitor id" = r."visitor - replaces id"
JOIN account__profile.visitors_view_normalized v ON (v."visitor - id" = r."visitor - id" or v."visitor - id" = e."event - visitor id")
limit 1000;
```

* この例では、`events_all_events` 内の訪問 ID が `visitors` または `visitor_replaces` のいずれかに存在する場合を考慮しています。  

<blockquote>
Visitors attributed to single event sessions are not stored in the visitors table.
</blockquote>


## その他のリソース

* [(Amazon Redshift™) クエリ設計のベストプラクティス](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-queries-best-practices.html)。
* [(Amazon Redshift™) クエリパフォーマンスのチューニング](https://docs.aws.amazon.com/redshift/latest/dg/c-optimizing-query-performance.html)。