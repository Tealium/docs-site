---
title: Acoustic Connect Connector Setup Guide
description: Set up the Acoustic Connect connector to create or update contacts and send behavioral signals to Acoustic Connect.
url: https://docs.tealium.com/server-side-connectors/acoustic-connect-connector/
---
## Requirements

This connector requires the following:

* An Acoustic Connect API key.
* The region that hosts your Connect subscription. An API key works only in its own region.
* A Connect subscription with exactly one audience data set.
* For the **Send Signal** action, your Connect application key (`appKey`).

## How it works

The Acoustic Connect connector creates or updates contacts and sends behavioral signals to Acoustic Connect through the Acoustic Connect GraphQL API. Both actions accept visitor profile data and event data.

The attribute lists in the action mappings come from the audience data set in your Connect subscription. Each attribute shows its Connect type in parentheses, for example `Email (TEXT)`.

The lists leave out the contact key attribute, which is the attribute that Connect uses as the unique key for a contact. The connector matches contacts by their addressable attributes, such as email address or phone number, so it does not send the contact key.

Connect rejects an entire batch when one record in it is invalid, and the error does not identify the record. For this reason, the connector checks each visitor before it adds the visitor to a batch. The connector does not send a visitor that fails a check, and sends the rest of the batch as usual.

### Attribute value conversion

Each Connect attribute has a strict type. The connector converts each value in **User Identifiers**, **User Data**, and **Identifiable Attributes** to the type of its Connect attribute.

| Attribute type | Accepted values |
| --- | --- |
| `TEXT` | Any value. The connector sends it as text. |
| `NUMBER` | A decimal number with an absolute value no greater than `999999999999999`. Use a period as the decimal separator. The connector rejects a value such as `12,5`. |
| `BOOLEAN` | `true`, `false`, `1`, or `0`. Values are not case-sensitive. |
| `DATE` | A date in `yyyy-MM-dd` format, an ISO-8601 date-time with or without an offset, an epoch time in seconds (10 digits) or milliseconds (13 digits), or a [date attribute](https://docs.tealium.com/date-attribute/). A date attribute can hold a date before 1970. The connector sends epoch times and date attributes as ISO-8601 date-times in UTC. |

The following rules also apply to these values:

* The connector does not send blank values.
* Phone numbers for an SMS or WhatsApp identifier must use E.164 format, with a `+` and the country code, for example `+56912345678`.
* Each row in these sections takes a single value. The connector rejects a list with more than one value.
* If two rows map to the same Connect attribute, the connector sends the first value that is not blank, in row order.
* The attribute must exist in the Connect audience. If you add an attribute in Connect, it is available to map right away.

If a value can't be converted or breaks one of these rules, the connector does not send the visitor.

### Limitations

The connector has the following limitations:

* **Signals rejected after delivery**: Connect validates signal content after it accepts a request. A signal can show as sent in Trace, and Connect can still move it to its dead letter queue. The connector can't read that queue. For more information about Trace, see [About Trace](https://docs.tealium.com/about-trace/).
* **Duplicate signals**: The connector retries a request that times out. As a result, Connect can receive the same signal twice.
* **Duplicate contacts**: Sending one email address with different phone numbers across sends can create more than one contact in Connect. Map the same identifiers on every Acoustic Connect action.
* **One audience data set**: The connector supports subscriptions with exactly one audience data set. Test Connection reports an error for a subscription with none or with more than one.

## API information

This connector uses the following vendor API:

* **API Name**: Acoustic Connect GraphQL API.
* **API Endpoint**: The endpoint for the selected **Region**:
  * `POST https://connect-gql-us-1.goacoustic.com/`
  * `POST https://connect-gql-ap-3.goacoustic.com/`
  * `POST https://connect-gql-eu-1.goacoustic.com/`
* **Documentation**: [Acoustic Connect API: Introduction](https://developer.goacoustic.com/acoustic-connect/reference/introduction).

## Configuration

Go to the connector marketplace and add a new connector. For more information, see [about-connectors](https://docs.tealium.com/about-connectors/).

After adding the connector, configure the following settings:

* **Region**: (Required) The region that hosts your Connect data. Select `us-east-1 (connect-gql-us-1.goacoustic.com)`, `ap-southeast-2 (connect-gql-ap-3.goacoustic.com)`, or `eu-central-1 (connect-gql-eu-1.goacoustic.com)`. To find your region, log in to Connect in Google Chrome, open the developer tools, and check the `x-acoustic-target-origin` header of any `graph` request on the **Network** tab.
* **API Key**: (Required) Your Connect API key. In Connect, go to **Administration > General settings > API keys**.

Click **Test Connection** to verify API connectivity with the provided credentials. The test checks the API key and **Region** together. It also checks that the subscription has exactly one audience data set. If the region doesn't match the API key, the test fails with `api key validation failed`.

After you configure the connector, click **Done**.

## Actions

| Action name | Visitor profile | Event data |
| --- | :---: | :---: |
| Create or Update Contact | ✓ | ✓ |
| Send Signal | ✓ | ✓ |

Click **Continue** to configure the connector actions. Enter a name for the action and select the action type from the list.

### Create or Update Contact

This action creates new contacts or updates existing contacts in Acoustic Connect. Connect updates an existing contact when a mapped addressable attribute, such as an email address, matches that contact.

#### Batch limits

This action uses batched requests to support high-volume data transfers to the vendor. Parallel processing may result in events reaching the vendor out of sequence. Add a sequence value to events if ordering is important. For more information, see [Batched Actions](https://docs.tealium.com/batched-actions/). Requests are queued until one of the following thresholds is met or the profile is published:

* Max number of requests: 25
* Max time since oldest request: 30 minutes
* Max size of requests: 1 MB

#### User identifiers

(Required) Map attributes to Connect addressable attributes, such as email address or phone number. Map at least one row. If none of the mapped identifiers has a value, the connector does not send the visitor.

* Map the same identifiers on every Acoustic Connect action.
* Use E.164 format for phone numbers, for example `+56912345678`.
* The connector converts each value to the attribute type. For more information, see [Attribute value conversion](#attribute-value-conversion).

#### User data

(Optional) Map attributes to other Connect contact attributes. This list contains the attributes that are not identifiers.

The connector converts each value to the attribute type. For more information, see [Attribute value conversion](#attribute-value-conversion).

#### Consent channels

(Optional) Map the consent status of the contact for one or more communication channels. Add one row per channel.

| Parameter | Description |
| --- | --- |
| `EMAIL` | The consent status for email. |
| `SMS` | The consent status for SMS. |
| `WHATSAPP` | The consent status for WhatsApp. |

Valid values are `OPT_IN`, `OPT_OUT`, and `OPT_IN_UNVERIFIED`, and are not case-sensitive. The connector rejects any other value and does not send the visitor. A blank value sends no consent for that channel.

### Send Signal

This action uploads behavioral signals to Acoustic Connect. For delivery limitations, such as duplicate signals after a retry, see [Limitations](#limitations).

#### Batch limits

This action uses batched requests to support high-volume data transfers to the vendor. Parallel processing may result in events reaching the vendor out of sequence. Add a sequence value to events if ordering is important. For more information, see [Batched Actions](https://docs.tealium.com/batched-actions/). Requests are queued until one of the following thresholds is met or the profile is published:

* Max number of requests: 500
* Max time since oldest request: 30 minutes
* Max size of requests: 1 MB

#### Signal data

(Required) Map attributes to the signal fields.

| Parameter | Description |
| --- | --- |
| `appKey` | (Required) Your Connect application identifier. This row appears by default. The connector does not send a visitor without an `appKey` value. |
| `sessionId` | (Optional) A session identifier that groups signals from the same contact. |
| `test` | (Optional) Marks the signal as a test signal. Accepts `true`, `false`, `1`, or `0`. The default is `false`. The connector rejects any other value and does not send the visitor. Connect processes test signals and lists them in its signals dead letter queue collection. |

#### Signal type

(Required) Select the type of signal for this event. For the available types, see [Signal types](#signal-types).

The signal type determines which fields **Signal Content Parameters** offers and which fields it requires. Changing the signal type clears the **Signal Content Parameters** mappings.

#### Identifiable attributes

(Required) Map attributes to the Connect addressable attributes that identify the contact for this signal. If none of the mapped identifiers has a value, the connector does not send the visitor.

The rules for [User identifiers](#user-identifiers) also apply to this section.

#### Signal content parameters

Map attributes to the content fields of the selected signal type. When you select a signal type, the required fields for that type appear as rows. The connector does not send a visitor with a blank required field.

The following rules apply to signal content:

* Every signal type offers `name`, `description`, `category`, `effect`, and `signalTimestamp`.
* `signalTimestamp` accepts an ISO-8601 date-time, for example `2026-01-31T09:30:00Z`, a date attribute, or an epoch time in seconds (10 digits) or milliseconds (13 digits). The connector rejects any other value and does not send the visitor.
* `errorType` accepts `application` or `user`, and is not case-sensitive.
* `imageUrls`, `productUrls`, `tags`, and `categories` accept a list. Other fields accept a single value. The connector rejects a list with more than one value and does not send the visitor.
* For the Browse Abandonment, Cart Abandonment, and Order signal types, map product fields as described in [Product items](#product-items).

For the full list of fields for each signal type, see [Acoustic Connect API: Real-time signal import](https://developer.goacoustic.com/acoustic-connect/reference/real-time-signal-import).

#### Signal types

| Signal type | Value sent | Required fields | Product items |
| --- | --- | --- | --- |
| Account Registered | `accountRegistered` | `registrationMethod` | None |
| Add to Cart | `addToCart` | `productId`, `productName`, `unitPrice`, `itemQuantity` | None |
| Browse Abandonment | `browseAbandonment` | None | `abandonedItems` |
| Cart Abandonment | `cartAbandonment` | `abandonedCartValue` | `abandonedItems` |
| Error | `error` | `errorText`, `errorType` | None |
| Logged In | `loggedIn` | `loginMethod` | None |
| On-Site Search | `onSiteSearch` | `searchTerm`, `numberOfResults` | None |
| Order | `order` | `orderId` | `orderedItems` |
| Page View | `pageView` | `url` | None |
| Product Configuration | `productConfiguration` | `productId`, `productName` | None |
| Product View | `productView` | `productId`, `productName` | None |
| Removed from Cart | `removedFromCart` | `productId`, `productName`, `unitPrice`, `itemQuantity` | None |
| Rich Media Interaction | `richMediaInteraction` | `mediaId` | None |
| Wishlist Item Added | `wishlistItemAdded` | `productId` | None |
| Wishlist Item Removed | `wishlistItemRemoved` | `productId` | None |

#### Product items

The Browse Abandonment, Cart Abandonment, and Order signal types send a list of products in `abandonedItems` or `orderedItems`. Each item field uses the list name as a prefix, for example `orderedItems.productId`.

* Map each item field to a list attribute, not a set. The connector pairs list values by position to build each item, so all item lists must be the same length.
* Each item requires `productId`, `productName`, and `unitPrice`.
* The item fields are `productId`, `productName`, `unitPrice`, `itemQuantity`, `discount`, `productCategory`, `productCategoryId`, `productDescription`, `productUrls`, `imageUrls`, `promotionId`, `shoppingCartUrl`, and `virtualCategory`. Browse Abandonment also offers `inventoryQuantity`.

## Vendor documentation

* [Acoustic Connect API: Introduction](https://developer.goacoustic.com/acoustic-connect/reference/introduction)
* [Acoustic Connect API: Add a contact](https://developer.goacoustic.com/acoustic-connect/reference/add-a-contact)
* [Acoustic Connect API: Real-time signal import](https://developer.goacoustic.com/acoustic-connect/reference/real-time-signal-import)
