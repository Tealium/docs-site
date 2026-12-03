---
title: Heap Connector Setup Guide
description: Send events and user properties to Heap from your server-side data.
url: https://docs.tealium.com/server-side-connectors/heap-connector/
---
The Heap connector sends events and user properties to Heap through the Heap server-side Track and Add User Properties APIs. The connector sends records in batches to the US or EU Heap datacenter. Track events include a session ID when you map one.

This connector replaces the Heap (Legacy) connector. To move existing actions, see [Migrate from Heap (Legacy)](#migrate-from-heap-legacy). For the legacy connector, see [Heap Connector Setup Guide (Deprecated)](https://docs.tealium.com/heap-connector-deprecated/).

## Requirements

This connector requires the following:

* A Heap project.
* The environment ID of the Heap environment that receives the data. In Heap, go to **Account > Manage > Projects** and copy the **Environment ID**.
* The Heap datacenter your project uses, US or EU.

## API information

This connector uses the following vendor API:

* **API Name**: Heap Server-Side API.
* **API Endpoint**:
    * Track: `POST https://heapanalytics.com/api/track`.
    * Add User Properties: `POST https://heapanalytics.com/api/add_user_properties`.
    * For the EU datacenter, the base URL is `https://c.eu.heap-api.com`.
* **Documentation**: [Heap: Server-Side APIs](https://developers.heap.io/reference/server-side-apis-overview).

## Batch limits

This connector uses batched requests to support high-volume data transfers to the vendor. Parallel processing may result in events reaching the vendor out of sequence. Add a sequence value to events if ordering is important. For more information, see [Batched Actions](https://docs.tealium.com/batched-actions/). Requests are queued until one of the following thresholds is met or the profile is published:

* Max number of requests: 1000
* Max time since oldest request: 5 minutes
* Max size of requests: 1 MB

Heap rejects a whole request when one record in it is invalid. To keep one record from failing the rest of the batch, the connector checks each record against the documented Heap limits before queuing it. The connector rejects a record that breaks a limit.

## Configuration

Go to the connector marketplace and add a new connector. For more information, see [about-connectors](https://docs.tealium.com/about-connectors/).

After adding the connector, configure the following settings:

* **Heap API URL**: (Required) The base URL for every request.
    * Select `https://heapanalytics.com` for a project on the Heap US datacenter, or `https://c.eu.heap-api.com` for a project on the Heap EU datacenter.
    * You can enter a custom URL instead. It must be `https://heapanalytics.com` or an `https` URL on a subdomain of `heap-api.com`, with no path other than `/`, no port other than `443`, and no query. The connector rejects any other URL when the action runs.
* **App ID**: (Optional) The Heap environment ID, sent as `app_id` on every request. It is a number, for example `3989885734`.
    * An **App ID Override** row on an action replaces this value for that action.
    * Every record needs an App ID from one of the two places. The connector rejects a record with neither.


<blockquote>
Heap does not return an error for data sent with a wrong App ID or to the wrong datacenter. The data does not appear in Heap. Check both values before you save. The connector has no connection test because Heap provides no way to check an App ID.
</blockquote>


After you configure the connector, click **Done**.

## Actions

| Action name | Visitor profile | Event data |
| --- | :---: | :---: |
| Track | ✓ | ✓ |
| Add User Properties | ✓ | ✓ |

Click **Continue** to configure the connector actions. Enter a name for the action and select the action type from the list.

### Track

Send an event to Heap with the Bulk Track API.

The connector sends an idempotency key with each event, based on the event and the action. When the connector retries a request, Heap receives the same key and does not record the event twice.

#### User identity

(Required) In **User Identity**, map one attribute to either **Identity** or **User ID**, but not both. Heap attaches the event to the user with that value. The connector rejects a record with a blank value or a value outside these limits.

| Parameter | Description |
| --- | --- |
| **Identity** | Sent as `identity`. A case-sensitive string of 1 to 255 characters, such as an email address or a customer ID. Heap creates the user if the identity doesn't exist yet. |
| **User ID** | Sent as `user_id`. The numeric Heap user ID, as digits only, from `0` to `9007199254740991`. |

#### Event data

In **Event Data**, map **Event Name** and add rows for any of the optional fields. If you map a field in several rows, the connector uses the last row.

| Parameter | Description |
| --- | --- |
| **Event Name** | (Required) Sent as `event`. The name of the event as it appears in Heap. Up to 1,024 characters. A blank or longer value is rejected. |
| **Timestamp** | <ul><li>(Optional) Sent as `timestamp`. The time the event happened, in ISO 8601 format with a time zone offset or `Z`, for example `2026-05-10T22:21:56+00:00`.</li><li>You can also map a date attribute, or a number in Unix epoch seconds or milliseconds. The connector converts both to ISO 8601 in UTC.</li><li>A value with no time zone, a date without a time, or any other format is rejected.</li><li>If it is not mapped, Heap uses the time it receives the batch, which is up to several minutes after the event.</li></ul> |
| **Session ID** | (Optional) Sent as `session_id`. An identifier for the user's session. Not sent when blank. |
| **App ID Override** | <ul><li>(Optional) Sent as `app_id`. Replaces the connector's **App ID** for this action only, to send its data to a different Heap environment. The connector batches records separately for each App ID.</li><li>Map a text or number attribute that holds the numeric environment ID. A date, flag, or badge attribute, or a value that isn't a whole number, is rejected.</li></ul> |

#### Event properties

(Optional) **Event Properties** are sent as the `properties` object of the event.

* Keys and values must each be fewer than 1,024 characters.
* A list value is sent as an array. Its values joined with `||` must be 1,024 characters or fewer.
* Heap reserves the keys `user_id`, `session_id`, and `screen_name`. The connector rejects a record that uses one. To set the session, use the **Session ID** row in **Event Data**.
* A Boolean value is sent as the string `true` or `false`, because Heap documents only strings and numbers for event properties.
* Blank values are not sent.

### Add User Properties

Set properties on a Heap user with the Bulk Add User Properties API.

#### Identity

In **Identity**, map **Identity** and add an **App ID Override** row if this action uses a different App ID.

| Parameter | Description |
| --- | --- |
| **Identity** | (Required) Sent as `identity`. The identity of the Heap user to update, as a case-sensitive string of 1 to 255 characters, such as an email address or a customer ID. This API does not accept the numeric Heap user ID. A blank or longer value is rejected. |
| **App ID Override** | <ul><li>(Optional) Sent as `app_id`. Replaces the connector's **App ID** for this action only, to send its data to a different Heap environment. The connector batches records separately for each App ID.</li><li>Map a text or number attribute that holds the numeric environment ID. A date, flag, or badge attribute, or a value that isn't a whole number, is rejected.</li></ul> |

#### User properties

(Optional) **User Properties** are sent as the `properties` object of the user. When nothing is mapped, the connector sends an empty object.

* To set the built-in Heap Email property, use the key `email`, in lowercase.
* Keys and values must each be fewer than 1,024 characters.
* A list value is joined with `||` into one string, which must be fewer than 1,024 characters.
* Heap reserves the key `id` in any casing. The connector rejects a record that uses it.
* A Boolean value is sent as a Boolean.
* Blank values are not sent.

## Migrate from Heap (Legacy)

The Heap (Legacy) connector keeps sending data until you turn off its actions. To move to this connector without sending data twice:

1. Add the Heap connector and configure it as described in [Configuration](#configuration).
1. Add a Track or Add User Properties action for each Heap (Legacy) action, and map the same attributes. The legacy action settings are not copied to the new action.
1. Turn off the Heap (Legacy) actions.
1. Save and publish the profile, so the new actions start and the legacy actions stop in the same version.

## Vendor documentation

* [Heap: Server-Side APIs](https://developers.heap.io/reference/server-side-apis-overview)
