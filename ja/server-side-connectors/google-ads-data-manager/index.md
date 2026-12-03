---
title: Google Ads Data Manager
description: Google Data Manager を通じて Tealium を Google Ads に接続し、カスタマーマッチのオーディエンスとコンバージョンイベントを送信します。
url: https://docs.tealium.com/ja/server-side-connectors/google-ads-data-manager/
---
Tealium は、Google Data Manager API を通じてオーディエンスデータとコンバージョンデータを Google Ads に送信します。Data Manager API コネクタを使用するには、Google Ads アカウントで Tealium を接続済みのプロダクトとして追加するプロダクトリンクを作成します。

## プロダクトリンクについて

Google Ads Data Manager のプロダクトリンクにより、Google のデータパートナーである Tealium が Google Ads アカウントにデータをアップロードすることを承認します。リンクを作成すると、Tealium は独自のパートナー認証情報を使用してデータをアップロードします。継続的なアップロードは、ユーザーの Google へのログインには依存しません。

Google Ads で Tealium をリンクする際に、ユースケースとして **オーディエンス**または**コンバージョン**を選択します。選択したユースケースによって、Tealium がアカウントにアップロードするデータの種類が決まります。

Google Ads の顧客アカウントまたはマネージャーアカウント（他の Google Ads アカウントを管理するアカウント）をリンクできます。マネージャーアカウントのリンクは、そのマネージャーアカウントと配下のクライアントアカウントに適用されます。

## コネクタの選択

Google Ads で選択したユースケースに対応するコネクタを選択します。

| ユースケース | コネクタ | 説明 |
|---|---|---|
| オーディエンス | [Google Ads カスタマーマッチ](https://docs.tealium.com/google-ads-customer-match-connector/) | カスタマーマッチリストへのユーザーの追加、およびリストからのユーザーの削除を行います。 |
| コンバージョン | [Google Ads Data Manager コンバージョン](https://docs.tealium.com/google-ads-data-manager-conversions-connector/) | コンバージョンデータ、広告識別子、ユーザー識別子を含む、オンラインおよびオフラインのコンバージョンイベントを送信します。 |

プロダクトリンクの手順については、次のセクションを参照してください。

* [Google Ads カスタマーマッチ：Google Ads を Tealium にリンクする](https://docs.tealium.com/google-ads-customer-match-connector/#link-google-ads-to-tealium)
* [Google Ads Data Manager コンバージョン：Tealium を Google Ads にリンクする](https://docs.tealium.com/google-ads-data-manager-conversions-connector/#link-tealium-to-google-ads)

Google Ads カスタマーマッチコネクタでは、Tealium からプロダクトリンクを作成することもできます。

## 既存のカスタマーマッチアクションの移行

従来の Google Ads カスタマーマッチアクションでは、旧版の Google Ads API が使用されており、非推奨となっています。

* ユーザーをリマーケティングリストに追加
* ユーザーをリマーケティングリストから削除

これらのアクションを Data Manager API に移行する方法については、[Google Ads カスタマーマッチアクションを Google Data Manager API に移行する](https://docs.tealium.com/google-data-manager-api-migration-guide/)を参照してください。

## データ処理と同意について

Google Ads カスタマーマッチコネクタでは、正規化され、SHA-256 でハッシュ化されたユーザー識別子が必要です。すでにハッシュ化されている値をマッピングするか、プレーンテキスト値をマッピングすると、コネクタがその値を正規化してハッシュ化します。コネクタは、リクエストを送信する前に、無効なハッシュ化済みの値を削除します。

Google Ads Data Manager コンバージョンコネクタは、マッピングされた同意値を変更せずに Google に渡します。

同意の収集と管理、および適切なデータのみを Google に送信することは、お客様の責任です。