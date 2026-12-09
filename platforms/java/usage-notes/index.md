---
title: Usage notes
description: Learn how Tealium for Java sends events and how to configure timeouts.
url: https://docs.tealium.com/platforms/java/usage-notes/
---
## Sending and retries

The [`track()`](https://docs.tealium.com/platforms/java/api/#track) method sends the event on the calling thread and returns after the request finishes or fails. The library passes the result to the `DispatchCallback` before `track()` returns. The library doesn't queue or retry events.

A failed send doesn't always mean that Tealium Collect didn't receive the event. If the read timeout expires after the library sends the request, Tealium Collect might already have accepted the event. Retrying the event can then create a duplicate.

## Timeouts

Set the timeouts in milliseconds when you build the `Tealium` instance. Both methods throw `IllegalArgumentException` for values of zero or less.

```java
Tealium tealium = new Tealium.Builder("ACCOUNT", "PROFILE")
    .setEnvironment("ENVIRONMENT")
    .setTimeout(30000)          // read timeout, in milliseconds
    .setConnectTimeout(10000)   // connect timeout, in milliseconds
    .build();
```

### Read timeout

[`setTimeout()`](https://docs.tealium.com/platforms/java/api/#settimeout) sets the read timeout, which is 5000 ms by default. The read timeout limits how long each read waits for data, not the whole request.

If the response status and headers don't arrive within the read timeout, the send fails with `Could not get response from server`, and Tealium Collect might or might not have received the event. A timeout while the library reads the response body doesn't change the result.

If you send a high volume of events, or you see `Could not get response from server` under load, raise the read timeout, for example to `setTimeout(30000)`. Keep the read timeout under 60 seconds. A longer timeout holds the calling thread for longer, so plan for more parallel workers.

### Connect timeout

[`setConnectTimeout()`](https://docs.tealium.com/platforms/java/api/#setconnecttimeout) sets the connect timeout, which limits how long the library waits to open a connection to Tealium Collect. The connect timeout has no default. Without a connect timeout, the `sun.net.client.defaultConnectTimeout` JVM system property applies. Without that property, the operating system's limit applies, which is often more than a minute.

We recommend setting the connect timeout, for example to `setConnectTimeout(10000)`.

## Visitor ID

The library doesn't generate a visitor ID. Set the `tealium_visitor_id` attribute on every event.

## Thread safety

The library isn't thread-safe. Don't share a `Tealium` instance between threads without synchronizing access to it.
