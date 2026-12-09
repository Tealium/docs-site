---
title: Transformations
description: Modify, enrich, or filter dispatches in the Tealium Prism SDK using on-device event transformations.
url: https://docs.tealium.com/platforms/prism-mobile/transformations/
---
Transformations provide a way to modify, enrich, or filter dispatches before they are sent to dispatchers. Use transformations to implement custom business logic that transforms your data based on specific conditions and scopes.

## How it works

A transformation runs at a defined point in the dispatch pipeline and can modify, enrich, or drop an event before it reaches a dispatcher.

A transformation's scope determines when it runs:

* **After Collectors**: Runs after data collection, before any dispatcher receives the event. Use this for enrichment that applies to all dispatchers.
* **All dispatchers**: Runs for every dispatcher.
* **Specific dispatcher**: Runs only for a named dispatcher. Use this for destination-specific filtering or data masking.

Each transformation can include conditions, so it only applies when specific data is present in the dispatch payload.

## Common transformation patterns

To configure these patterns as mobile profile extensions, your app must include the transformer module for each extension type. For more information, see [Install transformer modules](#install-transformer-modules).

### Data enrichment

Add additional data to dispatches based on existing values. For example, add a user segment based on purchase amount.

### Data filtering

Remove sensitive or unwanted data from dispatches before they reach dispatchers. Configure a list of sensitive keys to strip from the payload.

### Conditional dispatch dropping

Drop dispatches based on specific conditions. Return `nil` (Swift) or `null` (Kotlin) from the `applyTransformation` method to drop a dispatch entirely. For example, drop test events in production.

### Scope-specific transformations

Apply different transformations at different pipeline stages. Use the After Collectors scope for enrichment that applies to all dispatchers, and a dispatcher scope for filtering specific to a single destination.

## Configure transformations in the UI

Transformations are configured in your mobile profile as extensions. They work identically to tag management extensions, but include mobile-specific scopes.

### Install transformer modules

The Core module doesn't include the transformers that run mobile profile extensions. Each extension type needs one of the following modules in your app:

| Extension type | Module |
| :--- | :--- |
| [Lower-Casing](https://docs.tealium.com/lower-casing-extension/) | Extensions |
| [Persist Data Value](https://docs.tealium.com/persist-data-value-extension/) | Extensions |
| [Set Data Values](https://docs.tealium.com/set-data-values-extension/) | Extensions |
| [JavaScript Code](https://docs.tealium.com/javascript-code-extension/) | JavaScript Transformer |

If your app doesn't include the module, the SDK skips the extension without an error and sends the event unchanged. An app version that you have already released without the module ignores the extension. To use the extension in that app, release a new app version that includes the module.

The modules register their transformers automatically. You don't need to change your app code.



Add the packages to your `build.gradle` file, next to the Prism BOM:

```kotlin
implementation("com.tealium.prism:prism-extensions")
implementation("com.tealium.prism:prism-js-transformer-rhino")
```

The `prism-js-transformer-rhino` package includes the Rhino JavaScript engine.


With Swift Package Manager, select the `TealiumPrismExtensions` and `TealiumPrismJavaScriptTransformer` products for your app target.

With CocoaPods, `pod 'tealium-prism'` installs all modules, including both transformer modules. If you install individual modules with CocoaPods, add the transformer modules:

```ruby
pod 'tealium-prism/Extensions'
pod 'tealium-prism/JavaScriptTransformer'
```

The JavaScript Transformer module uses JavaScriptCore and isn't available on watchOS.


Install the packages with npm:

```bash
npm install @tealium/prism-react-native-extensions
npm install @tealium/prism-react-native-js-transformer
```

Install the native iOS dependencies:

```bash
cd ios && pod install
```



### Add an extension

To add an extension in the UI:

1. Log in to your mobile profile and go to **Extensions**.
1. Select **Add Extension** and choose an extension type.
1. Configure the extension and set its scope.
1. Save and publish your changes.

Mobile-specific scopes available in the UI:

| Scope | Description |
| :--- | :--- |
| After Collectors | Applied after data collection, before any dispatchers. |
| All Dispatchers | Applied to all dispatchers. |

### Write a JavaScript Code extension

A [JavaScript Code](https://docs.tealium.com/javascript-code-extension/) extension script on Prism uses the following objects and functions instead of the Tag Management variables:

| In the script | Description |
| :--- | :--- |
| `payload` | The event data. Changes to `payload` apply to the event. |
| `scope` | The scope that the script runs in: `aftercollectors` or the dispatcher ID. |
| `track(event)`<br>`track(event, data)`<br>`track(event, type)`<br>`track(event, type, data)` | Tracks a new event. Set `type` to `"event"` or `"view"`. The new event includes `js_tracking: true`. Requires Prism 0.7.0 or later. |
| `drop()` | Drops the event. |
| `dataLayer.get(key)`<br>`dataLayer.getAll()`<br>`dataLayer.put(key, value, expiry)`<br>`dataLayer.remove(key)`<br>`dataLayer.clear()` | Reads and writes the stored [data layer](https://docs.tealium.com/data-layer/). Set `expiry` to `Expiry.forever`, `Expiry.session`, or `Expiry.untilRestart`. |
| `console.log()`<br>`console.debug()`<br>`console.info()`<br>`console.warn()`<br>`console.error()` | Writes to the SDK log. |

The SDK ignores `track()` in an event that a script tracked, so a script can't create a loop.

If the script calls `track()`, use the After Collectors scope. A dispatcher scope runs the script for each dispatcher, so the SDK tracks the new event multiple times.

## Advanced

Configure transformations programmatically when the logic depends on values only known at runtime or when you need to guarantee a transformation runs regardless of remote settings. For example, you might dynamically register a PII-stripping transformer scoped to a specific dispatcher based on a user's consent state, or lock in a data enrichment transformation during development to test behavior before publishing it to the platform.

### Programmatic configuration


<blockquote>
Programmatic transformation configuration is not available in React Native. Configure transformations in your Tealium mobile profile.
</blockquote>


Scope constants for reference:



```kotlin
TransformationScope.AfterCollectors
TransformationScope.AllDispatchers
TransformationScope.Dispatchers("my_dispatcher")
```


```swift
TransformationScope.afterCollectors
TransformationScope.allDispatchers
TransformationScope.dispatchers(["my_dispatcher"])
```



Example: configure a transformation in code:




```kotlin
class DataEnrichmentSettingsBuilder(transformationId: String) :
    TransformationSettingsBuilder<DataEnrichmentSettingsBuilder>(
        transformationId,
        "DataEnrichmentTransformer"
    ) {
    override fun onBuildConfiguration(): DataObject = DataObject.create {
        put("enable_enrichment", true)
        put("enrichment_type", "user_data")
    }
}

val enrichmentTransformation = DataEnrichmentSettingsBuilder("user_enrichment")
    .setScope(TransformationScope.AfterCollectors)
    .setCondition(Rule.just(Condition.isDefined("user_id")))

config.addTransformation(enrichmentTransformation)
```


```swift
class DataEnrichmentSettingsBuilder: TransformationSettingsBuilder {
    init(id: String) {
        super.init(id: id, transformerId: "DataEnrichmentTransformer")
    }

    override func build() -> DataObject {
        var settings = super.build()
        let configuration: DataObject = [
            "enable_enrichment": true,
            "enrichment_type": "user_data",
            "source": "user_profile"
        ]
        settings.set(converting: configuration, key: "configuration")
        return settings
    }
}

let enrichmentTransformation = DataEnrichmentSettingsBuilder(id: "user_enrichment")
    .setScope(.afterCollectors)
    .setConditions(.just(Condition.isDefined(variable: "user_id")))

config.setTransformation(enrichmentTransformation)
```



### JSON configuration

Transformations can also be defined in JSON format for remote or local configuration:

```json
{
  "transformation_id": "user_enrichment",
  "transformer_id": "MyCustomTransformer",
  "scope": "aftercollectors",
  "configuration": {
    "enable_enrichment": true,
    "enrichment_type": "user_data",
    "source": "user_profile"
  },
  "conditions": {
    "operator": "defined",
    "variable": {"key": "user_id"}
  }
}
```

## Create a custom transformer

To create a custom transformer, implement the `Transformer` protocol:




```kotlin
class MyCustomTransformer : Transformer {
    override val id: String = "MyCustomTransformer"
    override val version: String = "1.0.0"

    override fun applyTransformation(
        transformation: TransformationSettings,
        dispatch: Dispatch,
        scope: DispatchScope,
        completion: Callback<Dispatch?>
    ): Disposable {
        val enableEnrichment: Boolean =
            transformation.configuration.getBoolean("enable_enrichment") ?: true

        if (enableEnrichment) {
            dispatch.addAll(DataObject.create { put("transformed", "true") })
        }

        // Return the modified dispatch
        completion.onComplete(dispatch)

        // Or return null to drop the dispatch entirely
        // completion.onComplete(null)

        return Disposables.disposed()
    }
}
```


```swift
class MyCustomTransformer: Transformer {
    static let moduleType = "MyCustomTransformer"
    var id: String { Self.moduleType }
    let version: String = "1.0.0"

    func applyTransformation(_ transformation: TransformationSettings,
                           to dispatch: Dispatch,
                           scope: DispatchScope,
                           completion: @escaping (Dispatch?) -> Void) -> any Disposable {
        let enableEnrichment: Bool =
            transformation.configuration.get(key: "enable_enrichment") ?? true

        var modifiedDispatch = dispatch

        if enableEnrichment {
            modifiedDispatch.enrich(data: ["transformed": "true"])
        }

        // Return the modified dispatch
        completion(modifiedDispatch)

        // Or return nil to drop the dispatch entirely
        // completion(nil)

        return Disposables.disposed()
    }
}
```


