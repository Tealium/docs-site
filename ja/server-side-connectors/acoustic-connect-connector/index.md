---
title: Acoustic Connect コネクター構成ガイド
description: Acoustic Connect コネクターを構成して、連絡先の作成や更新、および Acoustic Connect への行動シグナルの送信を行います。
url: https://docs.tealium.com/ja/server-side-connectors/acoustic-connect-connector/
---
## 要件

このコネクターを使用するには、以下が必要です。

* Acoustic Connect API キー。
* Connect サブスクリプションがホストされているリージョン。API キーは、そのキーが属するリージョンでのみ機能します。
* オーディエンスデータセットが 1 つだけ含まれる Connect サブスクリプション。
* **Send Signal** アクションの場合は、Connect アプリケーションキー（`appKey`）。

## 仕組み

Acoustic Connect コネクターは、Acoustic Connect GraphQL API を介して連絡先を作成または更新し、行動シグナルを Acoustic Connect に送信します。どちらのアクションも、訪問プロファイルデータとイベントデータを受け入れます。

アクションマッピングの属性リストは、Connect サブスクリプション内のオーディエンスデータセットから取得されます。各属性には、その Connect の型が括弧内に表示されます（例：`Email (TEXT)`）。

これらのリストには、連絡先キー属性は含まれません。連絡先キー属性は、Connect が連絡先の一意のキーとして使用する属性です。コネクターは、メールアドレスや電話番号など、アドレス指定可能な属性を使用して連絡先を照合するため、連絡先キーを送信しません。

Connect は、バッチ内に無効なレコードが 1 件でも含まれていると、バッチ全体を拒否します。また、エラーには該当するレコードが示されません。このため、コネクターは訪問をバッチに追加する前に、各訪問を検証します。検証に失敗した訪問は送信せず、バッチ内の残りの訪問は通常どおり送信します。

### 属性値の変換

Connect の各属性には厳密な型があります。コネクターは、**User Identifiers**、**User Data**、および **Identifiable Attributes** の各値を、対応する Connect 属性の型に変換します。

| 属性の型 | 使用できる値 |
| --- | --- |
| `TEXT` | 任意の値。コネクターはテキストとして送信します。 |
| `NUMBER` | 絶対値が `999999999999999` 以下の 10 進数。小数点記号にはピリオドを使用してください。コネクターは `12,5` のような値を拒否します。 |
| `BOOLEAN` | `true`、`false`、`1`、または `0`。値では大文字と小文字が区別されません。 |
| `DATE` | `yyyy-MM-dd` 形式の日付、オフセットありまたはなしの ISO-8601 日時、秒単位（10 桁）またはミリ秒単位（13 桁）のエポック時間、あるいは[日付属性](https://docs.tealium.com/date-attribute/)。日付属性には 1970 年より前の日付も保持できます。コネクターは、エポック時間と日付属性を UTC の ISO-8601 日時として送信します。 |

これらの値には、以下のルールも適用されます。

* コネクターは空白の値を送信しません。
* SMS または WhatsApp 識別子の電話番号は、`+` と国コードを含む E.164 形式を使用する必要があります（例：`+56912345678`）。
* これらのセクションの各行には、単一の値を指定します。コネクターは、複数の値を含むリストを拒否します。
* 2 つの行が同じ Connect 属性にマッピングされている場合、コネクターは行の順序に従って、最初の空白でない値を送信します。
* 属性は Connect オーディエンスに存在する必要があります。Connect に属性を追加すると、すぐにマッピングできるようになります。

値を変換できない場合や、いずれかのルールに違反している場合、コネクターはその訪問を送信しません。

### 制限事項

このコネクターには以下の制限事項があります。

* **配信後に拒否されるシグナル**：Connect は、リクエストを受け入れた後にシグナルの内容を検証します。シグナルが Trace で送信済みと表示されていても、Connect によってデッドレターキューに移動される場合があります。コネクターはそのキューを読み取ることができません。Trace の詳細については、[Trace について](https://docs.tealium.com/about-trace/)を参照してください。
* **シグナルの重複**：コネクターは、タイムアウトしたリクエストを再試行します。その結果、Connect が同じシグナルを 2 回受信する場合があります。
* **連絡先の重複**：送信のたびに、1 つのメールアドレスを異なる電話番号と組み合わせて送信すると、Connect に複数の連絡先が作成される場合があります。すべての Acoustic Connect アクションで同じ識別子をマッピングしてください。
* **1 つのオーディエンスデータセット**：このコネクターは、オーディエンスデータセットが 1 つだけ含まれるサブスクリプションをサポートします。データセットがない場合、または複数ある場合、Test Connection でエラーが報告されます。

## API 情報

このコネクターは、以下のベンダー API を使用します。

* **API 名**：Acoustic Connect GraphQL API。
* **API エンドポイント**：選択した **Region** に対応するエンドポイント：
  * `POST https://connect-gql-us-1.goacoustic.com/`
  * `POST https://connect-gql-ap-3.goacoustic.com/`
  * `POST https://connect-gql-eu-1.goacoustic.com/`
* **ドキュメント**：[Acoustic Connect API：概要](https://developer.goacoustic.com/acoustic-connect/reference/introduction)。

## 構成

コネクターマーケットプレイスに移動し、新しいコネクターを追加します。詳細については、[about-connectors](https://docs.tealium.com/about-connectors/)を参照してください。

コネクターを追加した後、以下の構成を構成します。

* **Region**：（必須）Connect データがホストされているリージョン。`us-east-1 (connect-gql-us-1.goacoustic.com)`、`ap-southeast-2 (connect-gql-ap-3.goacoustic.com)`、または `eu-central-1 (connect-gql-eu-1.goacoustic.com)` を選択します。リージョンを確認するには、Google Chrome で Connect にログインし、デベロッパーツールを開いて、**Network** タブにある任意の `graph` リクエストの `x-acoustic-target-origin` ヘッダーを確認します。
* **API Key**：（必須）Connect API キー。Connect で **Administration > General settings > API keys** に移動します。

**Test Connection** をクリックし、指定した認証情報を使用して API に接続できることを確認します。このテストでは、API キーと **Region** の組み合わせが確認されます。また、サブスクリプションにオーディエンスデータセットが 1 つだけ含まれていることも確認されます。リージョンと API キーが一致しない場合、テストは `api key validation failed` というエラーで失敗します。

コネクターの構成が完了したら、**Done** をクリックします。

## アクション

| アクション名 | 訪問プロファイル | イベントデータ |
| --- | :---: | :---: |
| Create or Update Contact | ✓ | ✓ |
| Send Signal | ✓ | ✓ |

**Continue** をクリックして、コネクターのアクションを構成します。アクションの名前を入力し、リストからアクションタイプを選択します。

### Create or Update Contact

このアクションは、Acoustic Connect で新しい連絡先を作成するか、既存の連絡先を更新します。メールアドレスなど、マッピングされたアドレス指定可能な属性が既存の連絡先と一致すると、Connect はその連絡先を更新します。

#### バッチ処理の上限

このアクションは、ベンダーへの大量のデータ転送をサポートするために、バッチリクエストを使用します。並列処理により、イベントが順不同でベンダーに到達する場合があります。順序が重要な場合は、イベントにシーケンス値を追加してください。詳細については、[バッチアクション](https://docs.tealium.com/batched-actions/)を参照してください。リクエストは、以下のいずれかのしきい値に達するか、プロファイルが公開されるまでキューに保持されます。

* リクエストの最大数：25
* 最も古いリクエストからの最大経過時間：30 分
* リクエストの最大サイズ：1 MB

#### ユーザー識別子

（必須）属性を、メールアドレスや電話番号など、Connect のアドレス指定可能な属性にマッピングします。少なくとも 1 行をマッピングしてください。マッピングされた識別子のいずれにも値がない場合、コネクターはその訪問を送信しません。

* すべての Acoustic Connect アクションで同じ識別子をマッピングしてください。
* 電話番号には E.164 形式を使用します（例：`+56912345678`）。
* コネクターは、各値を属性の型に変換します。詳細については、[属性値の変換](#attribute-value-conversion)を参照してください。

#### ユーザーデータ

（任意）属性を、その他の Connect 連絡先属性にマッピングします。このリストには、識別子ではない属性が含まれます。

コネクターは、各値を属性の型に変換します。詳細については、[属性値の変換](#attribute-value-conversion)を参照してください。

#### 同意チャネル

（任意）1 つ以上の通信チャネルに対する連絡先の同意ステータスをマッピングします。チャネルごとに 1 行を追加します。

| パラメーター | 説明 |
| --- | --- |
| `EMAIL` | メールに対する同意ステータス。 |
| `SMS` | SMS に対する同意ステータス。 |
| `WHATSAPP` | WhatsApp に対する同意ステータス。 |

有効な値は `OPT_IN`、`OPT_OUT`、および `OPT_IN_UNVERIFIED` であり、大文字と小文字は区別されません。コネクターはその他の値を拒否し、その訪問を送信しません。値が空白の場合、そのチャネルの同意情報は送信されません。

### Send Signal

このアクションは、行動シグナルを Acoustic Connect にアップロードします。再試行後のシグナルの重複など、配信に関する制限事項については、[制限事項](#limitations)を参照してください。
#### バッチ制限

このアクションでは、ベンダーへの大量のデータ転送をサポートするため、リクエストをバッチ処理します。並列処理により、イベントが順不同でベンダーに到達する場合があります。順序が重要な場合は、イベントにシーケンス値を追加してください。詳細については、[バッチアクション](https://docs.tealium.com/batched-actions/)を参照してください。次のいずれかのしきい値に達するか、プロファイルがパブリッシュされるまで、リクエストはキューに格納されます。

* リクエストの最大数：500
* 最も古いリクエストからの最大経過時間：30分
* リクエストの最大サイズ：1 MB

#### シグナルデータ

（必須）属性をシグナルフィールドにマッピングします。

| パラメーター | 説明 |
| --- | --- |
| `appKey` | （必須）Connectアプリケーションの識別子。この行はデフォルトで表示されます。`appKey`の値がないビジターはコネクターから送信されません。 |
| `sessionId` | （任意）同じ連絡先からのシグナルをグループ化するセッション識別子。 |
| `test` | （任意）シグナルをテストシグナルとしてマークします。`true`、`false`、`1`、または`0`を指定できます。デフォルトは`false`です。その他の値はコネクターによって拒否され、ビジターは送信されません。Connectはテストシグナルを処理し、シグナルのデッドレターキューコレクションに一覧表示します。 |

#### シグナルタイプ

（必須）このイベントのシグナルタイプを選択します。使用可能なタイプについては、[シグナルタイプ](#signal-types)を参照してください。

シグナルタイプによって、**シグナルコンテンツパラメーター**で使用できるフィールドと必須フィールドが決まります。シグナルタイプを変更すると、**シグナルコンテンツパラメーター**のマッピングがクリアされます。

#### 識別可能な属性

（必須）このシグナルの連絡先を識別する、Connectのアドレス指定可能な属性に属性をマッピングします。マッピングされた識別子のいずれにも値がない場合、コネクターはビジターを送信しません。

[ユーザー識別子](#user-identifiers)のルールもこのセクションに適用されます。

#### シグナルコンテンツパラメーター

選択したシグナルタイプのコンテンツフィールドに属性をマッピングします。シグナルタイプを選択すると、そのタイプの必須フィールドが行として表示されます。必須フィールドが空白のビジターは、コネクターから送信されません。

シグナルコンテンツには、次のルールが適用されます。

* すべてのシグナルタイプで、`name`、`description`、`category`、`effect`、および`signalTimestamp`を使用できます。
* `signalTimestamp`には、ISO 8601形式の日時（例：`2026-01-31T09:30:00Z`）、日付属性、または秒単位（10桁）かミリ秒単位（13桁）のエポック時刻を指定できます。その他の値はコネクターによって拒否され、ビジターは送信されません。
* `errorType`には`application`または`user`を指定でき、大文字と小文字は区別されません。
* `imageUrls`、`productUrls`、`tags`、および`categories`にはリストを指定できます。その他のフィールドには単一の値を指定します。複数の値を含むリストはコネクターによって拒否され、ビジターは送信されません。
* 閲覧放棄、カート放棄、および注文の各シグナルタイプでは、[商品アイテム](#product-items)の説明に従って商品フィールドをマッピングします。

各シグナルタイプのフィールドの完全な一覧については、[Acoustic Connect API：リアルタイムシグナルのインポート](https://developer.goacoustic.com/acoustic-connect/reference/real-time-signal-import)を参照してください。

#### シグナルタイプ

| シグナルタイプ | 送信される値 | 必須フィールド | 商品アイテム |
| --- | --- | --- | --- |
| アカウント登録 | `accountRegistered` | `registrationMethod` | なし |
| カートに追加 | `addToCart` | `productId`、`productName`、`unitPrice`、`itemQuantity` | なし |
| 閲覧放棄 | `browseAbandonment` | なし | `abandonedItems` |
| カート放棄 | `cartAbandonment` | `abandonedCartValue` | `abandonedItems` |
| エラー | `error` | `errorText`、`errorType` | なし |
| ログイン | `loggedIn` | `loginMethod` | なし |
| サイト内検索 | `onSiteSearch` | `searchTerm`、`numberOfResults` | なし |
| 注文 | `order` | `orderId` | `orderedItems` |
| ページビュー | `pageView` | `url` | なし |
| 商品構成 | `productConfiguration` | `productId`、`productName` | なし |
| 商品表示 | `productView` | `productId`、`productName` | なし |
| カートから削除 | `removedFromCart` | `productId`、`productName`、`unitPrice`、`itemQuantity` | なし |
| リッチメディア操作 | `richMediaInteraction` | `mediaId` | なし |
| ウィッシュリストへのアイテム追加 | `wishlistItemAdded` | `productId` | なし |
| ウィッシュリストからのアイテム削除 | `wishlistItemRemoved` | `productId` | なし |

#### 商品アイテム

閲覧放棄、カート放棄、および注文の各シグナルタイプでは、`abandonedItems`または`orderedItems`で商品のリストを送信します。各アイテムフィールドでは、リスト名をプレフィックスとして使用します（例：`orderedItems.productId`）。

* 各アイテムフィールドはセットではなく、リスト属性にマッピングしてください。コネクターは、位置に基づいてリストの値を組み合わせて各アイテムを構築するため、すべてのアイテムリストの長さを同じにする必要があります。
* 各アイテムには`productId`、`productName`、および`unitPrice`が必要です。
* アイテムフィールドは、`productId`、`productName`、`unitPrice`、`itemQuantity`、`discount`、`productCategory`、`productCategoryId`、`productDescription`、`productUrls`、`imageUrls`、`promotionId`、`shoppingCartUrl`、および`virtualCategory`です。閲覧放棄では、`inventoryQuantity`も使用できます。

## ベンダーのドキュメント

* [Acoustic Connect API：概要](https://developer.goacoustic.com/acoustic-connect/reference/introduction)
* [Acoustic Connect API：連絡先の追加](https://developer.goacoustic.com/acoustic-connect/reference/add-a-contact)
* [Acoustic Connect API：リアルタイムシグナルのインポート](https://developer.goacoustic.com/acoustic-connect/reference/real-time-signal-import)