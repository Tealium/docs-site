---
title: Modules
description: A list of the available modules for the Tealium Prism SDK for Kotlin, Swift, and React Native.
url: https://docs.tealium.com/platforms/prism-mobile/modules/
---
The Tealium Prism library uses a modular architecture. Install only the modules you need to maintain a smaller resource footprint. All modules depend on the Core module.

## Available modules



| Module | Package | Description |
| :--- | :--- | :--- |
| Core | `prism-core` | Required. Provides the Tealium instance, configuration, tracking, and data layer. |
| [Lifecycle](https://docs.tealium.com/platforms/prism-mobile/module-list/lifecycle/) | `prism-lifecycle` | Tracks app lifecycle events such as launch, wake, and sleep. |
| [Context API](https://docs.tealium.com/platforms/prism-mobile/module-list/context-api/) | `prism-context-api` | Provides access to real-time visitor profiles. |
| [Extensions](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules) | `prism-extensions` | Runs the Lower-Casing, Persist Data Value, and Set Data Values extensions from your mobile profile. |
| [JavaScript Transformer](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules) | `prism-js-transformer-rhino` | Runs the JavaScript Code extension from your mobile profile. |
| [AppData](https://docs.tealium.com/platforms/prism-mobile/module-list/appdata/) | `prism-core` | Collects app-level data such as app name, version, and build number. |
| [Collect](https://docs.tealium.com/platforms/prism-mobile/module-list/collect/) | `prism-core` | Dispatches events to the Tealium Collect endpoint. |
| [ConnectivityData](https://docs.tealium.com/platforms/prism-mobile/module-list/connectivitydata/) | `prism-core` | Collects device connectivity information such as network type. |
| [DeepLink](https://docs.tealium.com/platforms/prism-mobile/module-list/deep-link/) | `prism-core` | Handles deep link URLs and passes deep link data to the data layer. |
| [DeviceData](https://docs.tealium.com/platforms/prism-mobile/module-list/devicedata/) | `prism-core` | Collects device information such as model, OS version, and screen resolution. |
| [TimeData](https://docs.tealium.com/platforms/prism-mobile/module-list/timedata/) | `prism-core` | Adds timestamp data to tracking calls. |
| Trace | `prism-core` | Enables trace sessions for debugging and validation. |


| Module | Package | Description |
| :--- | :--- | :--- |
| Core | `TealiumPrismCore` | Required. Provides the Tealium instance, configuration, tracking, and data layer. |
| [Lifecycle](https://docs.tealium.com/platforms/prism-mobile/module-list/lifecycle/) | `TealiumPrismLifecycle` | Tracks app lifecycle events such as launch, wake, and sleep. |
| [Context API](https://docs.tealium.com/platforms/prism-mobile/module-list/context-api/) | `TealiumPrismContextAPI` | Provides access to real-time visitor profiles. |
| [Extensions](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules) | `TealiumPrismExtensions` | Runs the Lower-Casing, Persist Data Value, and Set Data Values extensions from your mobile profile. |
| [JavaScript Transformer](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules) | `TealiumPrismJavaScriptTransformer` | Runs the JavaScript Code extension from your mobile profile. Not available on watchOS. |
| [AppData](https://docs.tealium.com/platforms/prism-mobile/module-list/appdata/) | `TealiumPrismCore` | Collects app-level data such as app name, version, and build number. |
| [Collect](https://docs.tealium.com/platforms/prism-mobile/module-list/collect/) | `TealiumPrismCore` | Dispatches events to the Tealium Collect endpoint. |
| [ConnectivityData](https://docs.tealium.com/platforms/prism-mobile/module-list/connectivitydata/) | `TealiumPrismCore` | Collects device connectivity information such as network type. |
| [DeepLink](https://docs.tealium.com/platforms/prism-mobile/module-list/deep-link/) | `TealiumPrismCore` | Handles deep link URLs and passes deep link data to the data layer. |
| [DeviceData](https://docs.tealium.com/platforms/prism-mobile/module-list/devicedata/) | `TealiumPrismCore` | Collects device information such as model, OS version, and screen resolution. |
| DataLayer | `TealiumPrismCore` | Extended data layer operations and persistence. |
| [TimeData](https://docs.tealium.com/platforms/prism-mobile/module-list/timedata/) | `TealiumPrismCore` | Adds timestamp data to tracking calls. |
| Trace | `TealiumPrismCore` | Enables trace sessions for debugging and validation. |


React Native modules are npm packages. Install only the packages your app needs.

| Module | Package | Description |
| :--- | :--- | :--- |
| Core | `@tealium/prism-react-native` | Required. Wraps the native iOS and Android Prism SDKs. Provides the Tealium instance, tracking, and data layer. |
| Lifecycle | `@tealium/prism-react-native-lifecycle` | Tracks app lifecycle events such as launch, wake, and sleep. |
| [Extensions](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules) | `@tealium/prism-react-native-extensions` | Runs the Lower-Casing, Persist Data Value, and Set Data Values extensions from your mobile profile. |
| [JavaScript Transformer](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules) | `@tealium/prism-react-native-js-transformer` | Runs the JavaScript Code extension from your mobile profile. |

Module enablement is controlled by your Tealium settings JSON, not by individual packages.



## Install modules



Add the Prism BOM and the modules you need to your `build.gradle` file:

```kotlin
implementation(platform("com.tealium.prism:prism-bom:0.8.0"))
implementation("com.tealium.prism:prism-core")
implementation("com.tealium.prism:prism-lifecycle")
```


Select the modules you need when adding the Swift package dependency, or specify them in your Podfile for CocoaPods.


Install the core package with npm:

```bash
npm install @tealium/prism-react-native
```

To add the Lifecycle module:

```bash
npm install @tealium/prism-react-native-lifecycle
```

To run extensions from your mobile profile, add the transformer modules:

```bash
npm install @tealium/prism-react-native-extensions
npm install @tealium/prism-react-native-js-transformer
```

Install the native iOS dependencies:

```bash
cd ios && pod install
```



## Configure modules in the UI

SDK modules are available in your Tealium mobile profile as a marketplace, similar to tags. You can add, configure, and manage modules from the UI without changing your app code.


<blockquote>
Module settings from the UI apply only to modules that your app includes. To use a module that your app does not include yet, install the module and release a new app version. For the modules that extensions need, see [Install transformer modules](https://docs.tealium.com/platforms/prism-mobile/transformations/#install-transformer-modules).
</blockquote>


To add a module in the UI:

1. Go to your Tealium mobile profile.
1. Go to **Modules**.
1. Select **Add Module** and choose a module from the marketplace.
1. Configure the module settings.
1. Save and publish your changes.

The SDK picks up the updated module configuration on the next remote settings refresh or app startup.

## Advanced: programmatic module activation

To activate modules programmatically, specify them in your `TealiumConfig` during SDK initialization:


<blockquote>
React Native does not support programmatic module activation. Enable and configure modules in your Tealium mobile profile or settings JSON.
</blockquote>




```kotlin
val config = TealiumConfig.Builder(
    application = application,
    accountName = "my_account",
    profileName = "my_profile",
    environment = Environment.PROD,
    modules = listOf(
        Modules.appData(),
        Modules.collect(),
        Modules.lifecycle(),
    )
).build()
```


```swift
#if COCOAPODS
import TealiumPrism
#else
import TealiumPrismCore
import TealiumPrismLifecycle
#endif

let config = TealiumConfig(account: "my_account",
                           profile: "my_profile",
                           environment: "prod",
                           modules: [
                            Modules.appData(),
                            Modules.collect(),
                            Modules.lifecycle(),
                           ],
                           settingsUrl: "https://tags.tiqcdn.com/dle/my_account/my_profile/settings.json")
```


