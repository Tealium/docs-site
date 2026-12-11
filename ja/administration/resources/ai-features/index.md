---
title: TealiumのAI機能
description: Tealiumは、製品インターフェイスでのエクスペリエンスを向上させるAI機能を提供します。
url: https://docs.tealium.com/ja/administration/resources/ai-features/
--- 
## はじめに

TealiumのAI機能は、製品インターフェイス内でインテリジェントな支援を提供し、ユーザーエクスペリエンスを向上させるように設計されています。これらの機能は個別にリリースされるため、段階的な更新と改善が可能です。

アカウント管理者は、AI構成から、使用可能なAI機能と各機能を使用できるプロファイルを管理します。

## AI構成

AI構成を使用して、アカウントのAI機能を管理します。機能がオンの場合、管理者はその機能を使用できるプロファイルを選択します。機能がオフの場合、すべてのプロファイルでその機能を使用できなくなります。AI構成での変更は、管理者が**保存**をクリックするまで保留されます。

### 要件

AI構成にアクセスするには、次の要件を満たす必要があります。

* アカウント管理者ロール

### AI構成へのアクセス

AI構成を開くには、右上隅にある自分のイニシャルをクリックし、**AI構成**を選択します。

### AI機能の管理

AI機能をオンにし、その機能を使用できるプロファイルを選択するには、次の手順を実行します。

1. **AI構成**を開きます。
1. 対象機能のトグルを**オン**に構成します。**プロファイルに割り当て**スライドアウトが開きます。
1. 機能を使用できるプロファイルを選択します。リストを絞り込むには、検索ボックスを使用します。対象となるすべてのプロファイルを選択するには、列ヘッダーのチェックボックスを選択します。
1. **完了**をクリックして、選択内容を保留します。
1. **保存**をクリックして、保留中のすべての変更をアカウントに適用します。

機能をオフにするには、トグルを**オフ**に構成して、**保存**をクリックします。機能をオフにすると、すべてのプロファイルでその機能を使用できなくなります。機能を再度オンにすると、以前のプロファイル選択が復元されます。

各機能のプロファイル選択画面には、対象となるプロファイルタイプのみが表示されます。たとえば、AI Enrichmentsはサーバーサイドプロファイルでのみ使用できます。

### 割り当て済みプロファイルの編集

機能に割り当てられたプロファイルを編集するには、次の手順を実行します。

1. **AI構成**を開きます。
1. 機能の横にあるプロファイルセレクター（**N個のプロファイルで有効**と表示）をクリックします。**プロファイルに割り当て**スライドアウトが開きます。
1. 選択内容を更新します。
1. **完了**をクリックしてから、**保存**をクリックします。

### 管理者以外のユーザーによるAI構成の表示

管理者以外のユーザーもAI構成を開いて、現在のプロファイルで利用可能なAI機能を確認できます。このページは読み取り専用で、次のメッセージが表示されます：`AI features available in the profile you're working in. Contact an Account Admin to request changes.`

プロファイルで利用可能な機能を変更するには、アカウント管理者にお問い合わせください。

## 機能

TealiumのAI機能には、次のものがあります。


<blockquote>
AI構成にすべての機能が表示されるとは限りません。一部の機能は、特定のお客様のみが利用できます。アカウントで利用できない機能に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


### AI Assistant - Knowledge Base

AI Assistantは、公式ドキュメントに基づいて、Tealium製品の構成方法と使用方法に関する質問に回答します。AI Assistantは、タグ管理プロファイルで利用できます。サーバーサイドプロファイルでは、Tealium Studioがオンになっていない場合にのみAI Assistantを利用できます。

一般的な質問に加えて、AI Assistantには高度なタスク用に事前構成されたボタンがあります。

* **最新プロファイルバージョンの概要**：最新の公開バージョンでプロファイルに加えられた構成変更の概要を提供します。クライアントサイドプロファイルとサーバーサイドプロファイルの両方で使用できます。
* **属性を検索**：自然言語検索に基づいて、サーバーサイド属性を見つけるのに役立ちます。たとえば、ローリング合計エンリッチメントを使用する属性や、バッジによって参照されている属性を検索できます。

次に示すように、上部ヘッダーの右側にあるアイコンをクリックしてAI Assistantにアクセスします。

![](https://docs.tealium.com/images/administration/ai-assistant-icon.png)

#### 質問する

次の図に示すように、AI Assistantには質問するためのシンプルなインターフェイスがあります。

![](https://docs.tealium.com/images/administration/ai-assistant-initial-screen.png)

質問すると、AI Assistantが回答を提供します。回答全体を表示するには、下にスクロールする必要がある場合があります。回答の末尾には**ソース**リンクが含まれており、[docs.tealium.com](https://docs.tealium.com/)の関連ドキュメントへのリンクが表示されます。

AI Assistantからサポートを受けるには、画面下部のテキストボックスに質問を入力します。質問と結果が表示されます。

次の例は、「新しい属性を作成するにはどうすればよいですか？」と質問した結果を示しています。

![](https://docs.tealium.com/images/administration/ai-assistant-example-question.png)

次の例は、回答の末尾にある展開された**ソース**リンクを示しています。

![](https://docs.tealium.com/images/administration/ai-assistant-sources-link.png)

### Productivity Agents


<blockquote>
Productivity Agentsは、特定のお客様のみが利用できます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


Productivity Agentsは、Tealiumでの作業を効率化するAIライティングアシスタントのコレクションです。Productivity Agentsをオンにすると、コレクション内のすべてのエージェントを、選択したプロファイルで利用できるようになります。アカウント管理者は、AI構成でProductivity Agentsを使用できるプロファイルを選択します。

このコレクションには、次のエージェントが含まれています。

#### Functions AIアシスタント

Functionsライターは、Functionsコードエディターに組み込まれたコンテキスト認識型AIアシスタントです。平易な言葉による説明に基づいて、あらゆる関数タイプのJavaScriptコード、トリガールール、テストペイロードを生成します。

FunctionsライターはProductivity Agentsの一部です。詳細については、[FunctionsライターAIアシスタント](https://docs.tealium.com/functions-writer/)を参照してください。

![](https://docs.tealium.com/images/server-side/functions-ai-assistant.png)

#### AIによるノート生成

AIによるノート生成機能（NoteGen Agent、Note Generatorとも呼ばれます）は、タグ管理変数やCustomer Data Platform（CDP）のオーディエンスなど、サポートされている構成コンポーネントのノート候補を生成します。ユーザーが**AIノート**をクリックすると、選択したコンポーネントのノート候補が生成されます。

![](https://docs.tealium.com/images/administration/notegen.png)

選択した構成コンポーネントのノートを生成するには、**ノート**フィールドの下にある**AIノート**をクリックします。

![](https://docs.tealium.com/images/administration/notegen-accept.png)

そのノートを使用するには、**承認**をクリックします。

AIによるノート生成は、現在、次の構成コンポーネントで利用できます。

* タグ管理変数
* CDPオーディエンス

今後、追加の構成コンポーネントでもAIによるノート生成を利用できるようになる予定です。

#### SQLライター

SQLライターAIアシスタントは、平易な言葉によるプロンプトから、クラウドデータソースのテーブル、ビュー、スキーマ、またはデータベースに対するSQLクエリを生成します。

SQLライターは、クラウドデータソースの作成時または編集時に、高度なクエリ構成で利用でき、Productivity Agentsの一部です。詳細については、[クラウドデータソースの管理](https://docs.tealium.com/manage-cloud-data-source/#sql-writer)を参照してください。

![](https://docs.tealium.com/images/administration/sql-writer-ai-assistant.png)

### Tealium Studio


<blockquote>
Tealium Studioは、リクエストに応じてのみ利用できます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


Tealium Studioは、サーバーサイドプロファイル内のオブジェクトを調査して理解するための対話型AIインターフェイスです。アカウント管理者は、プラットフォーム権限を使用して追加のアクセス権を付与します。

詳細については、[Studio](https://docs.tealium.com/ai-studio/)を参照してください。
### Tealium Configuration MCP


<blockquote>
Tealium Configuration MCP は、一部のお客様のみご利用いただけます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


Tealium Configuration MCP を使用すると、外部の AI エージェントが Model Context Protocol（MCP）を通じてサーバーサイドプロファイルにアクセスし、操作できます。Tealium Configuration MCP は、サーバーサイドプロファイルで利用できます。

詳細については、[Tealium Configuration MCP について](https://docs.tealium.com/about-config-mcp/)を参照してください。

### AI Enrichments


<blockquote>
AI Enrichments は、一部のお客様のみご利用いただけます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


AI Enrichments は、訪問データとイベントデータに AI 処理を適用し、AI によって生成された属性をデータパイプラインに戻します。AI Enrichments は、サーバーサイドプロファイルで利用できます。

詳細については、[AI Enrichments](https://docs.tealium.com/ai-enrichments/)を参照してください。

### AI によるレコメンデーション


<blockquote>
AI によるレコメンデーションは、一部のお客様のみご利用いただけます。この機能の利用に関心がある場合は、[サポートにお問い合わせください](https://docs.tealium.com/support/)。
</blockquote>


AI によるレコメンデーションは、属性と訪問データを分析し、作成するオーディエンスを提案します。業界固有のナレッジベースを適用して、各レコメンデーションを生成します。各レコメンデーションには、推奨される条件、そのオーディエンスが推奨された理由の説明、次に実行すべき最適なアクション、および推定オーディエンスサイズが含まれます。

アカウント管理者は、AI Settings で AI によるレコメンデーションを使用できるプロファイルを選択します。

![](https://docs.tealium.com/images/server-side/audiences/ai-recommendations-tab.png)

詳細については、[AI によるオーディエンスのレコメンデーション](https://docs.tealium.com/ai-audience-recommendations/)を参照してください。

----

## Tealium AI Assistant の利用規約

**発効日：2025 年 11 月 6 日**

本利用規約（以下「TOS」）は、Tealium Inc.（以下「Tealium」）が提供および運営する AI Assistant の利用に適用されます。AI Assistant を利用することにより、お客様は、（a）人工知能を活用したテクノロジーを含むサービスを利用する権限を雇用主から付与されていること、および（b）本規約を遵守することに同意するものとします。

1. **目的および機能。** AI Assistant は、Tealium の Software-as-a-Service 製品の使用方法および構成方法に関する質問に回答するために設計された、AI 搭載のチャットボットです。AI Assistant は AWS Bedrock プラットフォーム上に構築されています。**結果は人間によるレビューを受けていません。** したがって、AI Assistant の利用は、専門ホームによる助言の代わりになるものではありません。

1. **オプトアウトする権利および追加の質問。** 何らかの理由で AI Assistant の利用を希望しない場合は、オプトアウトのサポートについて Tealium の担当者にお問い合わせください。また、オプトアウトまたは本 TOS に関する質問については、legal@tealium.com にメールでお問い合わせいただくこともできます。

1. **ユーザーの責任。**  
AI Assistant を利用することにより、お客様は以下に同意するものとします。  
    * AI Assistant を合法的な目的にのみ使用すること。
    * Tealium のサービスを使用して収集またはオーケストレーションするデータ（Tealium との基本サービス契約において「顧客データ」または類似の名称で呼ばれる場合があります）を入力しないこと。AI Assistant は、そのような情報を処理するようには設計されていません。
    * その他の個人データを入力しないこと。個人データとは、氏名、メールアドレス、電話番号、位置情報、IP アドレスなど、特定された個人または特定可能な個人に関連する情報を意味します。AI Assistant は、そのような情報を処理するようには設計されていません。

1. **データ保護およびプライバシー。**  
    * AI Assistant は、GDPR、CCPA、および欧州連合人工知能法（以下「EU AI Act」）を含むがこれらに限定されない、適用される法律および規制に従ってユーザーとのやり取りを処理します。
    * 会話はモデルのトレーニングには使用されませんが、コンプライアンス上の理由から監視される場合があります。会話は 30 日ごとに削除されます。

1. **EU AI Act の遵守**  
    * AI Assistant は、EU AI Act に基づき、限定的リスクの AI システムに分類されます。
    * ユーザーには、AI と対話していることが通知されます。
    * 透明性確保のための措置により、応答が人間によるレビューを経ずに自律的に生成されることが保証されます。

1. **AI Assistant に関するその他の留意事項**  
    * あらゆる AI システムと同様に、Tealium は AI Assistant の応答の正確性または信頼性を保証することはできず、実際に保証するものでもありません。
    * Tealium は、AI Assistant の応答を信頼したことに起因するいかなる損害についても責任を負いません。
    * AI Assistant がお客様の質問に回答できない場合でも、引き続きサポートいたします。追加の支援が必要な場合は、いつでも Tealium の担当者にお問い合わせください。

1. **TOS の変更。** Tealium は、本利用規約を更新する権利を留保します。重大な変更については、ユーザーに通知されます。
