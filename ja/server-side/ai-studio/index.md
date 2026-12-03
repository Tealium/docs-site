---
title: Studio
description: Studio AIチャットインターフェイスを使用して、サーバーサイド構成について自然言語で質問します。
url: https://docs.tealium.com/ja/server-side/ai-studio/
---

<blockquote>
Tealium Studioはリクエストした場合にのみ利用できます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


## 仕組み

Studioは、サーバーサイド構成について自然言語で質問するための独立したAIチャットインターフェイスです。Studioは構成にアクセスできますが、構成を変更したりパブリッシュしたりすることはありません。このチャットインターフェイスの導入に伴い、従来のインターフェイスはTealium Classicと呼ばれるようになりました。

Studioでは、次の2種類の質問ができます。

* **製品に関する一般的な質問**：機能の仕組み、構成の役割、または項目の構成方法。
* **構成に関する質問**：コンポーネントがどのように構成されているか、依存関係があるコンポーネント、または構成内の不足や競合の特定。

Studioは、次の情報にはアクセスできず、これらに関する質問にも回答しません。

* ビジターまたはイベントデータ
* 認証情報、認証トークン、その他の機密性の高い接続情報
* タグ管理構成
* 複数のプロファイルまたはアカウント全体にわたるデータ
* 以前にパブリッシュされたバージョンからの変更点

## 要件

Studioを使用するには、次の要件を満たす必要があります。

* アカウントでAI機能が有効になっている。
* プロファイルでTealium Studioが有効になっている。
* Tealium Studioへの**閲覧者**アクセス権がある。

現在、`ap-east-1`（香港）リージョンでプロビジョニングされたアカウントではStudioを利用できません。

AI機能を有効にする手順については、[Tealium AI機能](https://docs.tealium.com/ai-features/)を参照してください。

## Studioの有効化

アカウント内のユーザーがStudioにアクセスできるようにするには、アカウント管理者がアカウントレベルおよびプロファイルレベルでStudioを有効にする必要があります。

Studioを有効にするには、次の手順を実行します。

1. Tealium Classicで、**AI構成**を開きます。
1. アカウントレベルで**Tealium Studio**構成をオンにします。
1. Studioを利用可能にする各サーバーサイドプロファイルで、**Tealium Studio**構成をオンにします。
1. 構成を保存します。
1. プラットフォーム権限を通じてユーザーにアクセス権を割り当てます。組織でレガシー権限を使用している場合は、ユーザーの既存のプロファイルロールを確認します。

## ユーザー権限の割り当て

### プラットフォーム権限

プラットフォーム権限では、Studioは権限グループに割り当て可能な独立した権限です。

| アクセスレベル | 説明 |
| ------- | ----------- |
| **アクセス権なし** | ユーザーは、そのプロファイルのStudioを開いたり使用したりできません。 |
| **閲覧者** | ユーザーはStudioを開いてプロファイルについて質問できますが、Studioのアクセス権は読み取り専用であり、プロファイル構成を変更することはできません。 |

![](https://docs.tealium.com/images/studio/ai-studio-permission.png)


<blockquote>
Studioを使用するには、すべての機能に対する閲覧アクセス権が必要です。そのため、Studioへの**閲覧者**アクセス権を選択すると、各機能のアクセス権がまだ読み取り専用になっていない場合は、読み取り専用に引き上げられます。これは、グループ内のすべてのプロファイルに適用されます。
</blockquote>


Studioへの**閲覧者**アクセス権を付与しても、Tealium Classicでの編集権限またはパブリッシュ権限は付与されません。

### レガシー権限

組織でレガシー権限を使用している場合、Studioへのアクセス権は既存のサーバーサイドプロファイルロールに従います。

| サーバーサイドロール | Tealium Studioへのアクセス権 |
| ---------------- | --------------------- |
| アクセス権なし | アクセス権なし |
| 読み取り者 | 閲覧者 |
| 編集者 | 閲覧者 |
| パブリッシャー | 閲覧者 |

ユーザーのロールによりTealium Classicでより高いレベルのアクセス権が付与されている場合でも、Studioのプロファイルへのアクセス権は読み取り専用です。

## Studioの起動

Tealium Classicのナビゲーションヘッダーの右上隅にある**Tealium Studio**アイコンをクリックします。

![](https://docs.tealium.com/images/studio/ai-studio-icon.png)

現在のアカウントとプロファイルを対象とするチャットセッションがStudioで開きます。


<blockquote>
サーバーサイドプロファイルでは、Studioアイコンが従来のAIアシスタントアイコンに置き換わります。Studioを有効にすると、サーバーサイドプロファイルではAIアシスタントを利用できなくなります。タグ管理プロファイルでは、引き続きAIアシスタントを利用できます。
</blockquote>


## 質問する

テキスト入力欄に質問を入力し、**Enter**キーを押すか、**送信**をクリックします。

回答には、テキストによる要約、表、またはコードブロックが含まれる場合があります。

質問が曖昧な場合、Studioは回答する前に追加の質問をします。Tealium固有の用語を使用する必要はありません。探している情報を平易な言葉で説明してください。

### 例

**個々のコンポーネントを調査する前に、プロファイルの動作概要を確認する：**  
```wrap
I'm new to this profile. Give me an overview of the most active connectors and the connected audiences.
```

**重要なイベントを、収集からアクティベーションまでのパイプライン全体にわたって追跡する：**  
```wrap
What happens when an order_complete event is received? Which attributes are updated, and which audiences could a visitor qualify for?
```

**単一の属性とその下流の依存関係を確認する：**  
```wrap
Which audiences use the lifetime_value attribute and what are its enrichments?
```

**最も重要なセグメントが適切な送信先をアクティベートしていることを確認する：**  
```wrap
Which connector actions fire when a visitor joins the 'High Value Customers' audience?
```

**完全に構成されているものの、一度もアクティベートされていないセグメントを検索する：** 
```wrap
Are there any audiences that don't trigger any connector actions?
```

**使用されていない属性を調査する：**  
```wrap
Which attributes are enriched but not referenced in any audience rules or connector mappings?
```

**複数のルールやイベントタイプに分散している可能性があるエンリッチメント条件を検索する：**  
```wrap
What are all the enrichment conditions that allow the customer_tier attribute to be set to 'Gold'?
```

## セッションの管理

各チャットセッションは、1つのプロファイルを対象とします。ヘッダーには、アクティブなアカウントとプロファイルが表示されます。

Studioは常に、プロファイルの直近にパブリッシュされたバージョンに基づいて回答し、未パブリッシュの変更は含みません。

Studioはチャット履歴を保存しません。タブを閉じるか別のページに移動すると、セッションが終了し、会話が消去されます。

セッションは、操作がない状態で30分が経過すると期限切れになります。セッションが期限切れになると、StudioとTealium Classicの両方からサインアウトされます。

## 使用量の上限

AIの使用量には、一定期間内のトークン数とリクエスト数に上限があります。この上限は同じアカウント内のすべてのユーザーで共有されるため、1人のユーザーまたは1つの機能による大量の使用によって、そのアカウント内の他のすべてのユーザーが一時的に利用しにくくなる場合があります。

使用量の上限は、次の機能に適用されます。

* Studio
* Functionsライター
* SQLライター
* コネクタマッピング

アカウントがいずれかの上限に達すると、Studioには使用量がリセットされる時刻を示すメッセージが表示され、それ以上リクエストを送信できなくなります。

## エラーのトラブルシューティング

Studioがリクエストを完了できない場合、ログIDを含むエラーメッセージが表示されます。エラーが解消されない場合は、ログIDをコピーして[サポート](https://docs.tealium.com/support/)に提供してください。

同じ質問を再試行するには**再試行**をクリックします。または、質問を言い換えて再度送信します。