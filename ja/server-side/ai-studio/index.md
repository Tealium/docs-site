---
title: Studio
description: Studio の AI チャットインターフェイスを使用して、サーバーサイド構成について自然言語で質問できます。
url: https://docs.tealium.com/ja/server-side/ai-studio/
---

<blockquote>
Tealium Studio はリクエストした場合にのみ利用できます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


## 仕組み

Studio は、サーバーサイド構成について自然言語で質問するための独立した AI チャットインターフェイスです。Studio は構成にアクセスできますが、構成を変更したりパブリッシュしたりすることはありません。このチャットインターフェイスの導入に伴い、従来のインターフェイスは Tealium Classic と呼ばれるようになりました。

Studio では、次の 2 種類の質問ができます。

* **製品に関する一般的な質問**：機能の仕組み、構成項目の役割、構成方法など。
* **構成に関する質問**：コンポーネントの構成内容、依存関係があるコンポーネント、構成内の不足や競合の特定など。

Studio は、次の情報にはアクセスできず、これらに関する質問にも回答しません。

* ビジターまたはイベントデータ
* 認証情報、認証トークン、その他の機密性の高い接続情報
* タグ管理構成
* 複数のプロファイルまたはアカウント全体にわたるデータ
* 過去にパブリッシュされたバージョンからの変更内容

## 要件

Studio を利用するには、次の要件を満たす必要があります。

* アカウントで AI 機能が有効になっていること。
* プロファイルで Tealium Studio が有効になっていること。
* Tealium Studio に対する **Viewer** アクセス権があること。

現在、`ap-east-1`（香港）リージョンでプロビジョニングされたアカウントでは Studio を利用できません。

AI 機能を有効にする手順については、[Tealium AI 機能](https://docs.tealium.com/ai-features/)を参照してください。

## Studio を有効にする

ユーザーが Studio にアクセスできるようにするには、アカウント管理者が Studio をオンにし、Studio を利用可能にするサーバーサイドプロファイルを選択する必要があります。

Studio を有効にするには、次の手順を実行します。

1. Tealium Classic で **AI Settings** を開きます。
1. **Tealium Studio** のトグルを **On** に構成します。
1. **Tealium Studio** の横にあるプロファイルセレクターをクリックし、Studio を利用可能にするサーバーサイドプロファイルを選択します。
1. **Done** をクリックしてから、**Save** をクリックします。
1. プラットフォーム権限を使用してユーザーにアクセス権を割り当てます。組織で従来の権限を使用している場合は、ユーザーの既存のプロファイルロールを確認します。

## ユーザー権限を割り当てる

### プラットフォーム権限

プラットフォーム権限では、Studio は権限グループに割り当てることができる独立した権限です。

| アクセスレベル | 説明 |
| ------- | ----------- |
| **No Access** | ユーザーは、そのプロファイルで Studio を開いたり使用したりできません。 |
| **Viewer** | ユーザーは Studio を開き、プロファイルについて質問できます。ただし、Studio のアクセス権は読み取り専用であり、プロファイル構成を変更することはできません。 |

![](https://docs.tealium.com/images/studio/ai-studio-permission.png)


<blockquote>
Studio にはすべての機能に対する表示アクセス権が必要です。そのため、Studio に対して **Viewer** アクセス権を選択すると、機能レベルのアクセス権がまだ読み取り専用でない場合は、すべて読み取り専用に引き上げられます。これは、グループ内のすべてのプロファイルに適用されます。
</blockquote>


Studio に対する **Viewer** アクセス権を付与しても、Tealium Classic での編集権限やパブリッシュ権限は付与されません。

### 従来の権限

組織で従来の権限を使用している場合、Studio へのアクセス権は既存のサーバーサイドプロファイルロールに従います。

| サーバーサイドロール | Tealium Studio のアクセス権 |
| ---------------- | --------------------- |
| No Access        | アクセス不可 |
| Reader           | Viewer |
| Editor           | Viewer |
| Publisher        | Viewer |

ユーザーのロールによって Tealium Classic でより高いレベルのアクセス権が付与されている場合でも、Studio からプロファイルへのアクセスは読み取り専用です。

## Studio を起動する

Tealium Classic のナビゲーションヘッダーの右上隅にある **Tealium Studio** アイコンをクリックします。

![](https://docs.tealium.com/images/studio/ai-studio-icon.png)

現在のアカウントとプロファイルを対象とするチャットセッションが Studio で開きます。


<blockquote>
サーバーサイドプロファイルでは、Studio アイコンが以前の AI アシスタントアイコンに置き換わります。Studio を有効にすると、サーバーサイドプロファイルでは AI アシスタントを利用できなくなります。タグ管理プロファイルでは、引き続き AI アシスタントを利用できます。
</blockquote>


## 質問する

テキスト入力欄に質問を入力し、**Enter** キーを押すか、**Send** をクリックします。

回答には、テキストによる概要、表、コードブロックなどが含まれる場合があります。

質問が曖昧な場合、Studio は回答する前に追加の質問をします。Tealium 固有の用語を使用する必要はありません。探している情報を平易な言葉で説明してください。

### 例

**個々のコンポーネントを調査する前に、プロファイルの機能概要を確認する：**  
```wrap
I'm new to this profile. Give me an overview of the most active connectors and the connected audiences.
```

**重要なイベントを、収集からアクティベーションまでパイプライン全体にわたって追跡する：**  
```wrap
What happens when an order_complete event is received? Which attributes are updated, and which audiences could a visitor qualify for?
```

**1 つの属性とその下流の依存関係を確認する：**  
```wrap
Which audiences use the lifetime_value attribute and what are its enrichments?
```

**最も重要なセグメントが適切な送信先をアクティベートしていることを確認する：**  
```wrap
Which connector actions fire when a visitor joins the 'High Value Customers' audience?
```

**完全に構成されているものの、アクティベートされていないセグメントを見つける：** 
```wrap
Are there any audiences that don't trigger any connector actions?
```

**使用されていない属性を調査する：**  
```wrap
Which attributes are enriched but not referenced in any audience rules or connector mappings?
```

**複数のルールやイベントタイプに分散している可能性があるエンリッチメント条件を見つける：**  
```wrap
What are all the enrichment conditions that allow the customer_tier attribute to be set to 'Gold'?
```

## セッションを管理する

各チャットセッションの対象は 1 つのプロファイルです。ヘッダーには、アクティブなアカウントとプロファイルが表示されます。

Studio は常に、プロファイルの最新のパブリッシュ済みバージョンに基づいて回答し、未パブリッシュの変更は含めません。

Studio はチャット履歴を保存しません。タブを閉じるか別のページに移動するとセッションが終了し、会話が消去されます。

操作がない状態が 30 分間続くと、セッションは期限切れになります。セッションが期限切れになると、Studio と Tealium Classic の両方からサインアウトされます。

## 使用制限

AI の使用量には、一定期間のローリング方式でトークン数とリクエスト数の上限が構成されています。この上限は同じアカウントのすべてのユーザーで共有されるため、1 人のユーザーまたは 1 つの機能による使用量が多いと、そのアカウントの他のユーザーが一時的に利用しにくくなる場合があります。

使用制限は、次の機能に適用されます。

* Studio
* Functions writer
* SQL writer
* Connector mappings

アカウントがいずれかの上限に達すると、Studio は使用量がリセットされる時刻を示すメッセージを表示し、それ以上リクエストを送信できないようにします。

## エラーのトラブルシューティング

Studio がリクエストを完了できない場合、ログ ID を含むエラーメッセージが表示されます。エラーが解消されない場合は、ログ ID をコピーして[サポート](https://docs.tealium.com/support/)に提供してください。

同じ質問を再試行するには **Try again** をクリックします。または、質問を別の表現に言い換えて、もう一度送信します。