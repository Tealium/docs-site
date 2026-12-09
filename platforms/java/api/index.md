---
title: API Reference
description: Reference guide for classes methods provided by Tealium for Java.
url: https://docs.tealium.com/platforms/java/api/
---
## Class: `Tealium`

The following summarizes the commonly used methods of the Java `Tealium` class.

| Method | Description |
| ----- | ------ |
| `addPersistentData()` | Use the `DataManager` to make data available across multiple app sessions |
| `deletePersistentData()` | Use the `DataManager` to delete previously persisted data by providing a list of keys to delete |
| `getDataManager()` | Get the `DataManager` object which processes call time data and handles persistent data |
| `getPersistentData()` | Use the `DataManager` to retrieve data that has been persisted |
| `getSessionId()` | Use the `DataManager` to fetch the current session ID  |
| `resetSessionId()` | Use the `DataManager` to reset the session ID |
| `track()` | Track events |

### `addPersistentData()`

Use the `DataManager` to make data available across multiple app sessions.

```java
addPersistentData(data)
```

| Parameters | Type | Description  | Example |
| --- | --- | --- | --- |
| `data` | `Udo` | Required `Udo` data to add to the existing persistent data | `udoObject` |

```java
Udo data = new Udo();
data.put("KEY", "VALUE");
try {
    tealium.getDataManager().addPersistentData(data);
} catch (UdoSerializationException e) {
    // The library couldn't convert the persistent data to JSON
}
```

### `deletePersistentData()`

Use the `DataManager` to delete previously persisted data by providing a list of keys to delete.

```java
deletePersistentData(list)
```

| Parameters |  Type |Description | Example |
| --- | --- | --- | --- |
| `list` |  `List<String>` | List of keys as Strings | `["key1", "key2"]` |

```java
List<String> list = new ArrayList<>();
list.add("key_to_delete");
try {
    tealium.getDataManager().deletePersistentData(list);
} catch (UdoSerializationException e) {
    // The library couldn't convert the persistent data to JSON
}
```

### `getDataManager()`

Get the `DataManager` object which processes call time data and handles persistent data.

```java
getDataManager()
```

| Return Type | Description |
| --- | --- |
| `DataManager` | Instance of the Tealium `DataManager` object |

```java
DataManager dm = tealium.getDataManager();
```


### `getPersistentData()`

Use the `DataManager` to retrieve data that has been persisted.

```java
getPersistentData()
```

| Return Type | Description | Example |
| --- | --- | --- |
| `Udo` | Universal Data Object (UDO) of persistent data | `["key1", "key2"]` |

```java
Udo persistentData = tealium.getDataManager().getPersistentData();
```

### `getSessionId()`

Use the `DataManager` to fetch the current session ID. A session ID is created on initialization of the `Tealium` object.

```java
getSessionId()
```

| Return Type | Description | Example  |
| --- | --- | --- |
| `String` | Representation of a timestamp in milliseconds | `"1473371215123"` |

```java
tealium.getDataManager().getSessionId();
```


### `resetSessionId()`

Use the `DataManager` to reset the session ID. Used when you need to start a new session other than at app start time.

```java
resetSessionId()
```

| Return Type | Description | Example |
| --- | --- | --- |
| `String` | New String representation of a timestamp in milliseconds that is added to all dispatches for the remainder of the current session. The returned String is for monitoring convenience as it is automatically added to the volatile data store when this method is called. | `"1473371215123"` |

```java
tealium.getDataManager().resetSessionId();
```


### `track()`

Track events.

```java
track(eventTitle)
```

Track events with optional parameters for data and a callback.

```java
track(eventTitle, data, callback)
```

Track events with an event type, such as a view.

```java
track(eventType, eventTitle, data, callback)
```

The `track(eventTitle)` and `track(eventTitle, data, callback)` methods send the `activity` event type. To send another event type, use `track(eventType, eventTitle, data, callback)`. For examples, see [Track](https://docs.tealium.com/platforms/java/track/).

| Parameter | Type | Description |  Example |
|-----------|-------------|------| --- |
| `eventType` | `String` | Event type (becomes the `tealium_event_type` event attribute value). Use one of the `DataManager.EventType` constants: `ACTIVITY`, `CONVERSION`, `DERIVED`, `INTERACTION`, or `VIEW`. | `DataManager.EventType.VIEW` |
| `eventTitle` | `String` |Title of event (becomes the `tealium_event` and `event_name` event attribute values) |  `"Some Event"` |
| `data`    | `Udo` |  (Optional) Universal Data Object (UDO) with event data as key-value pairs. If the event has no data, pass `null`. | `udoObject` |
| `callback`| `DispatchCallback` |(Optional) Object whose `dispatchComplete()` method receives the result of the send. If you don't need the result, pass `null`. | `dispatchCallbackObject` |


## Class: `Tealium.Builder`

The following summarizes the commonly used methods of the Java `Tealium.Builder` class.

| Method | Description |
| ----- | ------ |
| `build()` | Executes the build and returns the `Tealium` object |
| `Builder()` | Constructor to instantiate a `Tealium.Builder` object |
| `setConnectTimeout()` | Sets the connect timeout |
| `setDatasource()` | Data source key |
| `setEnvironment()` | Sets the Tealium environment name |  
| `setPersistentData()` | (Deprecated) Sets the persistent data |
| `setTimeout()` | Sets the read timeout |

### `build()`

Executes the build and returns the `Tealium` object.

```java
Tealium tealium = builder.build();
```

### `Builder()`

Constructor to instantiate a `Tealium.Builder` object. Configure the builder with its setter methods, then call `build()` to create the `Tealium` object.

```java
new Tealium.Builder(account, profile)
```

```java
// Init Tealium
Tealium tealium = new Tealium.Builder(account, profile)
    .setEnvironment(environment)
    .setDatasource(datasource)
    .build();
```

| Parameters |  Type | Description |  Example |
| --- | --- | --- | --- |
| `account` |  `String` |Tealium account name | `"companyXYZ"` |
| `profile` |  `String` |Tealium profile name  | `"main"` |

### `setConnectTimeout()`

Sets the connect timeout in milliseconds. The connect timeout limits how long the library waits to open a connection to Tealium Collect. The connect timeout has no default. For what applies without it and for recommended values, see [Usage notes](https://docs.tealium.com/platforms/java/usage-notes/#connect-timeout).

```java
builder.setConnectTimeout(10000);
```

| Parameters | Type | Description | Example |
| --- | --- | --- | --- |
| `connectTimeout` | `int` | Connect timeout in milliseconds. Throws `IllegalArgumentException` for values of zero or less. | `10000` |

### `setDatasource()`

(Optional) Sets the data source key. If you don't have a data source, don't call this method.

```java
builder.setDatasource(datasource);
```

| Parameters | Type | Description | Example |
| --- | --- | --- | --- |
| `datasource` | `String` | Data source key. Throws `IllegalArgumentException` for `null`. |  `"abc123"` |

### `setEnvironment()`   

Sets the Tealium environment name

```java
builder.setEnvironment(environment);
```

| Parameters | Type | Description | Example |
| --- | --- | --- | --- |
| `environment` | `String` |Tealium environment name. Throws `IllegalArgumentException` for `null`. |  [`"dev"`, `"qa"`, `"prod"`] |


### `setPersistentData()`   


<blockquote>
`setPersistentData()` is deprecated. A future release removes it from the public API. `PersistentUdo` isn't a public type, so callers outside the library can only pass `null`, which has no effect.
</blockquote>


Sets the persistent data.

```java
builder.setPersistentData(persistentData);
```

| Parameters | Type | Description |  Example |
| --- | --- | --- | --- |
| `persistentData` | `PersistentUdo` | Persistent Udo data object | `persistentUdoObj` |

### `setTimeout()`

Sets the read timeout in milliseconds. The read timeout limits how long each read waits for data from Tealium Collect, not the whole request. The default is 5000 ms. For recommended values, see [Usage notes](https://docs.tealium.com/platforms/java/usage-notes/#read-timeout).

```java
builder.setTimeout(30000);
```

| Parameters | Type | Description | Example |
| --- | --- | --- | --- |
| `timeout` | `int` | Read timeout in milliseconds. Throws `IllegalArgumentException` for values of zero or less. | `30000` |
