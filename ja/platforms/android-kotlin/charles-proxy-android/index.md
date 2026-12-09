---
title: Android デバイスをプロキシするための Charles の構成
description: この記事では、Android デバイスのネットワークリクエストが Charles を経由するようにプロキシを構成する方法について説明します。Charles は、Tealium for Android の実装に関するトラブルシューティングとデバッグに役立ちます。
url: https://docs.tealium.com/ja/platforms/android-kotlin/charles-proxy-android/
---
## Charles プロキシを構成する

次の手順に従って Charles プロキシを構成します。

1. **Proxy > Proxy Settings** に移動します。
1. **Proxies** タブをクリックし、**HTTP Proxy Port** フィールドに `8888` と入力します。
1. **Proxy > SSL Proxying Settings** に移動します。
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy1.jpeg)
1. **SSL Proxying** タブをクリックし、**Enable SSL Proxying** チェックボックスを選択してロケーションを構成します。
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy2.jpeg)
    * デフォルトでは、Charles はリストに含めたドメインに対してのみ SSL プロキシを実行します。
    * **Add** をクリックし、上のロケーションリストに `*.*` と入力します。
    * アプリが正常に機能しなくなった場合、Charles プロキシの自己署名証明書をアプリが拒否している可能性があります。その場合は、ワイルドカード一致を無効にし、Tealium ドメインの `*.tealiumiq.com` と `*.tiqcdn.com` のみを指定します。
1. ポートのデフォルト値は `443` です。Charles によって自動的に構成されるため、このフィールドは空白のままにできます。

### IP アドレスを確認する

コンピューターの IP アドレスを確認するには、次の手順を実行します。

1. **System Preferences > Network > Wifi > Advanced > TCP/IP** に移動します。
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy3.jpeg)  

<blockquote>
Mac では、**Option** キーを押しながらシステムトレイのネットワークアイコンをクリックすることもできます。
</blockquote>

1. IPv4 アドレスをメモします。後の手順で必要になります。

### Charles プロキシを使用するように Android デバイスを構成する

次の手順に従って、Charles プロキシを使用するように Android デバイスを構成します。

1. **Settings > Wifi** に移動します。
1. 現在接続している Wifi ネットワークを長押しします。
1. モーダルが表示されたら、**Modify Network** を選択します。
1. **Show Advanced Options** を選択して、プロキシオプションを表示します。
1. **Proxy** で **Manual** を選択します。
1. **Proxy Host Name** フィールドに、開発マシンから先ほど保存した IPv4 アドレスを入力します。
1. **Proxy Port** フィールドに、Charles の構成時に使用したものと同じポート `8888` を入力します。
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy4.jpeg)
1. **Save** をクリックして構成を保存し、終了します。
1. デバイスでブラウザーを開いてテストします。SSL プロキシを許可するか拒否するかを確認するダイアログが Charles に表示されます。
1. **Allow** をクリックします。SSL プロキシの許可を求められない場合は、Charles を再起動してもう一度試してください。
1. デバイスで [http://charlesproxy.com/getssl](http://charlesproxy.com/getssl) にアクセスし、Charles SSL 証明書をダウンロードします。  
新しいバージョンの Android では、ダウンロード時に `download unsuccessful` などのエラーが発生することがあります。その場合は、次の手順を実行します。
    * **Help > SSL Proxying > Save Charles Root Certificate** に移動します。
  ![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy5.jpeg)
    * ファイル形式をデフォルトの `.pem` から `.cer` に変更し、後で見つけられる場所に保存します。
    * SD カード、USB ケーブル、または Google Drive などのリモート転送を使用して、`.cer` ファイルをデバイスに転送します。
    * Android File Manager などのファイルマネージャー、または File Commander などのサードパーティ製ファイルマネージャーからファイルを開きます。
    * Android に証明書を保存するよう求められます。残りの手順に進みます。
1. 証明書に名前を付け、信頼済み証明書として確認します。完了後は、必ず証明書を無効にするか削除してください。
1. 証明書をインストールした後、PIN を構成します。

### Android N 以降で必要な追加構成

Android N 以降では、Charles が生成する SSL 証明書をアプリが信頼するように追加構成が必要です。そのため、SSL プロキシを使用できるのは、自分で管理しているアプリに限られます。

Charles を信頼するようにアプリを構成するには、まず [Network Security Configuration File](https://developer.android.com/training/articles/security-config.html) をアプリに追加する必要があります。このファイルでシステムのデフォルト構成を上書きし、Charles Root Certificate など、ユーザーがインストールした CA 証明書をアプリが信頼できるようにします。


<blockquote>
構成ファイルでは、オーバーライドをアプリケーションのデバッグビルドにのみ適用し、本番ビルドではデフォルトの信頼プロファイルを使用するように指定することもできます。
</blockquote>


次の手順に従って Network Security Configuration File を追加し、アプリのマニフェストからそのファイルを参照します。

1. 次の例を使用して Network Security Configuration ファイルを作成します。  
    ```xml
    <network-security-config> 
       <debug-overrides> 
         <trust-anchors> 
           <!-- Trust user added CAs while debuggable only -->
           <certificates src="user" /> 
         </trust-anchors> 
       </debug-overrides> 
    </network-security-config>
    ```
1. ファイルに `network_security_config.xml` という名前を付けます。
1. ファイルを `res/xml/network_security_config.xml` にコピーします。
1. 次の例を使用して、アプリのマニフェストに `network_security_config.xml` ファイルへの参照を追加します。  
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <manifest ... >
       <application android:networkSecurityConfig="@xml/network_security_config" ... >
           ...
       </application>
    </manifest>
    ```

詳細については、[Charles proxy SSL Certificates](https://www.charlesproxy.com/documentation/using-charles/ssl-certificates/) ドキュメントの **Android** セクションを参照してください。

## ネットワークトラフィックの表示をフィルタリングするためのヒント

次の表に、ネットワークトラフィックの表示をフィルタリングするためのヒントを示します。

| フィルター | 操作 |
| ----   | ----   | 
| デバイスによるフィルタリング | <ul><li>ローカルマシンではなく Android デバイスからのトラフィックのみを表示するには、**Proxy** メニューに移動し、**macOS/Windows proxy** の選択を解除します。</li><li>この手順により、マシンからのローカルトラフィックに対する Charles プロキシが無効になり、リモート接続されたデバイスからのトラフィックのみが Charles に表示されます。</li></ul>
| ドメインによるフィルタリング | <ul><li>関心のあるトラフィックのみを表示するには、Charles の **Sequence** タブをクリックし、フィルターフィールドを使用して `collect.tealiumiq.com` などのドメインでフィルタリングします。</li><li>検索構成で有効にすると、正規表現も使用できます。正規表現を有効にすると、`*.tealiumiq.com` フィルターを使用して、Tealium サーバーに送信されるすべてのヒットを表示できます。</li></ul> |

## 証明書を消去してデバイスから PIN を削除する

Android デバイスから証明書を消去して PIN を削除する手順は任意です。

次の手順に従って、証明書の消去、PIN の削除、またはその両方を行います。

1. Android デバイスで **Settings** アプリケーションを開きます。
1. オプションリストの下部にある **Security > Clear Credentials** に移動します。
1. **Clear Credentials** をクリックします。
1. 認証情報を消去することを確認します。
1. PIN を削除するには、**Settings > Lock Screen > Screen Lock** に移動して PIN を削除します。

詳細については、[Charles SSL Proxying](http://www.charlesproxy.com/documentation/proxying/ssl-proxying/) および [iOS デバイスをプロキシするための Charles の構成](https://docs.tealium.com/ja/platforms/ios-swift/charles-proxy-iosdevice) を参照してください。