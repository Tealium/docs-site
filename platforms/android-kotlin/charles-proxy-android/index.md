---
title: Set up Charles to proxy an Android device
description: This article describes how to set up your Android device to proxy network requests through Charles. Charles can help you troubleshoot and debug your implementation of Tealium for Android.
url: https://docs.tealium.com/platforms/android-kotlin/charles-proxy-android/
---
## Configure Charles proxy

Use the following steps to configure Charles proxy:

1. Go to **Proxy > Proxy Settings**.
1. Click the **Proxies** tab, and in the **HTTP Proxy Port** field enter `8888`.
1. Go to **Proxy > SSL Proxying Settings**.
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy1.jpeg)
1. Click the **SSL Proxying** tab and select the **Enable SSL Proxying** checkbox to configure a location.
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy2.jpeg)
    * By default, Charles performs SSL proxying only for the domains you include in the list.
    * Click **Add**, and enter `*.*` in the location list above.
    * If your app ceases to function correctly, it's possible that the app is rejecting the self-signed certificate from Charles proxy. If this happens, disable the wildcard match, and list only the `*.tealiumiq.com` and `*.tiqcdn.com` Tealium domains.
1. The port default value is `443`. You can leave this field blank because Charles sets it automatically.

### Identify your IP address

To identify your computer's IP address:

1. Go to **System Preferences > Network > Wifi > Advanced > TCP/IP**.
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy3.jpeg)  

<blockquote>
On a Mac, you can hold down the **Option** key while clicking the network icon in the system tray.
</blockquote>

1. Make note of the IPv4 address. You need it in later steps.

### Configure your Android device to use the Charles proxy

Use the following steps to configure your Android device to use Charles proxy:

1. Go to **Settings > Wifi**.
1. Press and hold down the power key on the Wifi network device you are currently connected to.
1. When the modal appears, select **Modify Network**.
1. Select **Show Advanced Options** to display proxying options.
1. Under **Proxy**, select **Manual**.
1. In the **Proxy Host Name** field, enter the IPv4 address you previously saved from your development machine.
1. In the **Proxy Port** field, enter `8888`, the same port you used when configuring Charles.
![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy4.jpeg)
1. Click **Save** to save the settings and exit.
1. Open a browser on your device to test. Charles displays a dialog prompting you to allow or deny SSL proxying.
1. Click **Allow**. If you are not prompted to allow SSL proxying, restart Charles and try again.
1. On your device, go to [http://charlesproxy.com/getssl](http://charlesproxy.com/getssl) and download the Charles SSL certificate.  
On newer versions of Android, you may get an error on downloading, such as `download unsuccessful`. If this happens, use the following instructions:
    * Go to **Help > SSL Proxying > Save Charles Root Certificate**.
  ![](https://docs.tealium.com/images/platforms/android/charles-proxy/android-charles-proxy5.jpeg)
    * Change the file type from the default `.pem` to `.cer` and save it in a location you can find later.
    * Transfer the `.cer` file to your device using an SD Card, USB Cable, or remote transfer such as Google Drive.
    * Open the file from a file manager such as the Android File Manager, or a third party file manager such as File Commander.
    * Android prompts you to save the certificate. Continue with the remaining steps.
1. Name the certificate and confirm it as a trusted certificate. Ensure that you disable or remove it when complete.
1. After you install the certificate, set up a PIN.

### Additional configuration steps for Android N and above

Starting with Android N, your app needs additional configuration to trust the SSL certificates that Charles generates. As a result, you can use SSL proxying only with apps that you control.

To configure your app to trust Charles, you must first add a [Network Security Configuration File](https://developer.android.com/training/articles/security-config.html) to your app. This file can override the system default, enabling your app to trust user-installed CA certificates, such as the Charles Root Certificate.


<blockquote>
In your configuration file, you can optionally specify that the override applies only to debug builds of your application, so that production builds use the default trust profile.
</blockquote>


Use the following steps to add the Network Security Configuration File and reference the file in the manifest for your app:

1. Use the following example to create a Network Security Configuration file.  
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
1. Name the file `network_security_config.xml`.
1. Copy the file to `res/xml/network_security_config.xml`.
1. Use the following example to add a reference to the `network_security_config.xml` file to the manifest for your app:  
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <manifest ... >
       <application android:networkSecurityConfig="@xml/network_security_config" ... >
           ...
       </application>
    </manifest>
    ```

For additional information, see the **Android** section of the [Charles proxy SSL Certificates](https://www.charlesproxy.com/documentation/using-charles/ssl-certificates/) documentation.

## Tips to filter your view of network traffic

The following table provides tips used to filter your view of network traffic:

| Filter | Action |
| ----   | ----   | 
| Filter by device | <ul><li>To ensure that you only view traffic from your Android device and not the local machine, go to the **Proxy** menu and clear **macOS/Windows proxy**.</li><li>This step disables Charles proxy for local traffic from your machine, so Charles displays only traffic from remotely connected devices.</li></ul>
| Filter by domain | <ul><li>Filter your traffic to view only what you are interested in by clicking the **Sequence** tab in Charles and use the filter field to filter by domain, such as `collect.tealiumiq.com`.</li><li>Regex is also an option if you enable it in the search settings. Enabling Regex lets you use a `*.tealiumiq.com` filter to view all hits going to the Tealium servers.</li></ul> |

## Clear certificates and remove the PIN from a device

Clearing the certificate and removing the PIN from an Android device is optional.

Use the following steps to clear the certificate, remove the PIN, or both:

1. Open the **Settings** application on your Android device.
1. Go to **Security > Clear Credentials** at the bottom of the list of options.
1. Click **Clear Credentials**.
1. Confirm that you want to clear the credentials.
1. To remove the PIN, go to **Settings > Lock Screen > Screen Lock** and remove the PIN.

For more information, see [Charles SSL Proxying](http://www.charlesproxy.com/documentation/proxying/ssl-proxying/) and [Set up Charles to proxy an iOS device](https://docs.tealium.com/platforms/ios-swift/charles-proxy-iosdevice).