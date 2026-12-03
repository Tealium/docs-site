---
title: App Tracking Transparency (Apple platforms)
description: Learn when the Apple App Tracking Transparency (ATT) prompt applies to apps that use the Tealium Prism SDK.
url: https://docs.tealium.com/platforms/prism-mobile/app-tracking-transparency/
---
App Tracking Transparency (ATT) is an Apple requirement. It applies only to apps on Apple platforms.

The Tealium Prism SDK does not read the advertising identifier (IDFA). The SDK on its own does not require your app to show the ATT prompt. Your app might still need the prompt, depending on where your Tealium account sends the data.

## About ATT

On iOS, iPadOS, and tvOS 14.5 or later, an app must get permission through the ATT prompt before it tracks the user or reads the IDFA. If the user does not give permission, the IDFA is all zeros. The ATT framework is also available on macOS 11 or later and visionOS. It is not available on watchOS.

Apple defines tracking as linking user or device data from your app with data from other companies' apps, websites, or offline properties for targeted advertising or advertising measurement. Sharing user or device data with a data broker is also tracking. The definition covers any identifier used for these purposes, not only the IDFA. For example, sharing hashed email addresses with an ad network for retargeting is tracking.

For more information, see [Apple: User privacy and data use](https://developer.apple.com/app-store/user-privacy-and-data-use/).

## When ATT applies to Tealium

The Prism SDK does not link app data with data from other companies. Whether your app needs the ATT prompt depends on where the data goes next.

Your app needs ATT permission if your Tealium account sends app data to any of the following:

* A data broker.
* An ad network, for targeted advertising or ad measurement.
* An analytics vendor that is linked to an ad network.

Your app does not need ATT permission for data that stays in Tealium. It also does not need permission for data that goes only to analytics, fraud prevention, or first-party personalization tools that do not link it with third-party data. For the full list of scenarios, see [Apple consent requirements](https://docs.tealium.com/platforms/getting-started-mobile/idfa/).

On-device dispatchers, such as Firebase, send data from the device directly to a vendor SDK. Your app is responsible for every SDK it includes. Check the vendor documentation to find out whether its SDK reads the IDFA or tracks users.

These guidelines are general. Consult your legal team to confirm whether your app requires the ATT prompt.

## Pass the ATT status to Tealium

If your app shows the ATT prompt, add the result to the data layer. Every event then carries the user's choice. Use the attribute in [consent orchestration](https://docs.tealium.com/about-consent-orchestration/) or connector rules to stop sending tracking data when the user declines. The attribute name is up to you. This example uses `att_status`.

```swift
import AppTrackingTransparency

ATTrackingManager.requestTrackingAuthorization { status in
    let attStatus = status == .authorized ? "authorized" : "not_authorized"
    tealium.dataLayer.put(key: "att_status", converting: attStatus, expiry: .forever)
}
```

In a React Native app, read the ATT status with a library that wraps the ATT framework, then add it to the data layer with `tealium.dataLayer.put`.
