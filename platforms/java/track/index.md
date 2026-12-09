---
title: Track
description: Learn about the methods for tracking user activity.
url: https://docs.tealium.com/platforms/java/track/
---
## Track views

Track views with the [`track()`](https://docs.tealium.com/platforms/java/api/#track) method and the `DataManager.EventType.VIEW` event type, as shown in the following examples:

```java
// Set event attributes
Udo data = new Udo();
data.put("KEY", "VALUE");

// With optional callback
Tealium.DispatchCallback callback = new Tealium.DispatchCallback() {
    public void dispatchComplete(boolean success, Map<String, Object> info, String error) {
        // Callback handling
        System.out.println("Dispatch successful: " + success);
    }
};
tealium.track(DataManager.EventType.VIEW, "EVENT_NAME", data, callback);
```

The following example tracks a page view:

```java
tealium.track(DataManager.EventType.VIEW, "SCREEN_VIEW", data, callback);
```

The data and callback arguments are optional. To track a view without data or a callback, pass `null` for that argument.

## Track events

Track events with the [`track()`](https://docs.tealium.com/platforms/java/api/#track) method without an event type, as shown in the following example. The library sends these events with the `activity` event type.

```java
// Set event attributes
Udo data = new Udo();
data.put("KEY", "VALUE");

// With optional callback
Tealium.DispatchCallback callback = new Tealium.DispatchCallback() {
    public void dispatchComplete(boolean success, Map<String, Object> info, String error) {
        // Callback handling
        System.out.println("Dispatch successful: " + success);
    }
};
tealium.track("EVENT_NAME", data, callback);
```

The following example tracks a user login:

```java
// Event attributes
Udo data = new Udo();
data.put("user_id", "0123456789");
data.put("email_address", "user@example.com");

// With optional callback
Tealium.DispatchCallback callback = new Tealium.DispatchCallback() {
    public void dispatchComplete(boolean success, Map<String, Object> info, String error) {
        // Callback handling
    }
};
tealium.track("user_login", data, callback);
```

The data and callback arguments are optional.

## Handle the result

The library sends each event on the calling thread and calls `dispatchComplete()` before `track()` returns. The `success` argument is `true` when Tealium Collect returns a 2xx response without an `x-error` header.

When the send fails, the `error` argument describes the failure. HTTP errors include the response code. When the response has an `x-error` header or a body, the error also includes the header value and the first 256 characters of the body. Connection errors include the cause. For example:

```nohl
com.tealium.FailedRequestException: Response code 500; x-error: <x-error header>; body: <response body>
com.tealium.FailedConnectionException: Could not get response from server: java.net.SocketTimeoutException: Read timed out
```

The library doesn't retry failed events. For more information, see [Usage notes](https://docs.tealium.com/platforms/java/usage-notes/).
