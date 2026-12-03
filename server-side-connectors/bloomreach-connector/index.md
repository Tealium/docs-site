---
title: Bloomreach Connector Setup Guide
description: This article describes how to set up the Bloomreach connector.
url: https://docs.tealium.com/server-side-connectors/bloomreach-connector/
---
## API information

This connector uses the following vendor API:

* API Name: Bloomreach API
* API Version: v2.0
* API Endpoint: `https://api-engagement.bloomreach.com`
* Documentation: [Bloomreach API](https://documentation.bloomreach.com/engagement/reference/about)

## Configuration

Go to the connector marketplace and add a new connector. For more information, see [about-connectors](https://docs.tealium.com/about-connectors/).

After adding the connector, configure the following settings:
* **API Key**  
The API key.
* **API Secret**  
The API secret.
* **Project token**  
Your project token. You can find this in the Engagement web app under **Project settings > Access management > API**.
* **API Domain**  
Your Bloomreach API domain. The default value is `https://api-engagement.bloomreach.com`.

After you configure the connector, click **Done**.

## Batch limits

This action uses batched requests to support high-volume data transfers to the vendor. For more information, see Batched Actions. Requests are queued until one of the following thresholds is met or the profile is published:

* Max number of requests: 50
* Max time since oldest request: 5 minutes
* Max size of requests: 30 MB

## Actions

| Action name | Visitor profile | Event data |
| --- | :---: | :---: |
| Update Customer Properties | ✓ | ✓ |
| Update Customer Properties Batch | ✓ | ✓ |
| Add Event | ✓ | ✓ |
| Add Event Batch | ✓ | ✓ |
| Trigger Transactional Email | ✓ | ✓ |
| Trigger Transactional SMS | ✓ | ✓ |

Enter a name for the action and select the action type from the drop-down menu.

The following section describes how to set up parameters and options for each action.

### Update Customer Properties

Update customer properties in Bloomreach. With Event Streaming, this action is triggered for every matching event, so limit the trigger to events that change a customer property. For high event volumes, use the **Update Customer Properties Batch** action.

#### Customer IDs

| **Parameter** | **Description** |
| --- | --- |
| Registered | (Required) One or more hard or soft IDs. Select **Registered**, or type another ID name configured in your Bloomreach project (for example, `email` or `cookie`). |

You can map multiple customer IDs in a single action. The connector sends all mapped IDs in the same request so Bloomreach can link anonymous and known profiles:

* The ID name must match the name in the Bloomreach project exactly. The connector sends the value as typed.
* Bloomreach hard IDs are case-sensitive. Lowercase values such as email addresses or registered IDs before mapping.
* If a mapped ID has no value for an event, the connector omits that ID and still sends the others. At least one ID must have a value or the action fails.
* Each ID name must be unique within an action. A second row with the same name replaces the first.

#### Properties

(Required) Customer properties to update.

| **Parameter** | **Description** |
| --- | --- |
| Email | The customer's email address. |
| First Name | The customer's first name. |
| Last Name | The customer's last name. |

#### Optional

| **Parameter** | **Description** |
| --- | --- |
| Update Timestamp | Unix timestamp in seconds. Only properties with an older update time are updated. |

### Update Customer Properties Batch

Update customer properties in Bloomreach in batches. With Event Streaming, this action is triggered for every matching event, so limit the trigger to events that change a customer property.

#### Customer IDs

| **Parameter** | **Description** |
| --- | --- |
| Registered | (Required) One or more hard or soft IDs. Select **Registered**, or type another ID name configured in your Bloomreach project (for example, `email` or `cookie`). |

You can map multiple customer IDs in a single action. The connector sends all mapped IDs in the same request so Bloomreach can link anonymous and known profiles:

* The ID name must match the name in the Bloomreach project exactly. The connector sends the value as typed.
* Bloomreach hard IDs are case-sensitive. Lowercase values such as email addresses or registered IDs before mapping.
* If a mapped ID has no value for an event, the connector omits that ID and still sends the others. At least one ID must have a value or the action fails.
* Each ID name must be unique within an action. A second row with the same name replaces the first.

#### Properties

(Required) Customer properties to update.

| **Parameter** | **Description** |
| --- | --- |
| Email | The customer's email address. |
| First Name | The customer's first name. |
| Last Name | The customer's last name. |

#### Optional

| **Parameter** | **Description** |
| --- | --- |
| Update Timestamp | Unix timestamp in seconds. Only properties with an older update time are updated. |

### Add Event

#### Parameters

| **Parameter** | **Description** |
| --- | --- |
| Event Type | Type of the event. The event type based on the filled properties triggers as many events as needed based on the property categories selected.<ul><li>Purchase</li><li>Purchase Item</li><li>Cart Update</li><li>Checkout</li><li>View Item</li><li>View Category</li><li>Consent</li><li>Banner</li><li>Recommendation</li></ul> |

#### Customer IDs

| **Parameter** | **Description** |
| --- | --- |
| Registered | (Required) One or more hard or soft IDs. Select **Registered**, or type another ID name configured in your Bloomreach project (for example, `email` or `cookie`). |

You can map multiple customer IDs in a single action. The connector sends all mapped IDs in the same request so Bloomreach can link anonymous and known profiles:

* The ID name must match the name in the Bloomreach project exactly. The connector sends the value as typed.
* Bloomreach hard IDs are case-sensitive. Lowercase values such as email addresses or registered IDs before mapping.
* If a mapped ID has no value for an event, the connector omits that ID and still sends the others. At least one ID must have a value or the action fails.
* Each ID name must be unique within an action. A second row with the same name replaces the first.

#### Properties

| **Parameter** | **Description** |
| --- | --- |
| Timestamp | UNIX timestamp of when the event was created (seconds). If not provided, the current time is used. Timestamp supports a date-time in ISO 8601 format. Use seconds. The connector does not detect milliseconds automatically. |

### Add Event Batch

#### Parameters

| **Parameter** | **Description** |
| --- | --- |
| Event Type | Type of the event. The event type based on the filled properties triggers as many events as needed based on the property categories selected.<ul><li>Purchase</li><li>Purchase Item</li><li>Cart Update</li><li>Checkout</li><li>View Item</li><li>View Category</li><li>Consent</li><li>Banner</li><li>Recommendation</li></ul> |

#### Customer IDs

| **Parameter** | **Description** |
| --- | --- |
| Registered | (Required) One or more hard or soft IDs. Select **Registered**, or type another ID name configured in your Bloomreach project (for example, `email` or `cookie`). |

You can map multiple customer IDs in a single action. The connector sends all mapped IDs in the same request so Bloomreach can link anonymous and known profiles:

* The ID name must match the name in the Bloomreach project exactly. The connector sends the value as typed.
* Bloomreach hard IDs are case-sensitive. Lowercase values such as email addresses or registered IDs before mapping.
* If a mapped ID has no value for an event, the connector omits that ID and still sends the others. At least one ID must have a value or the action fails.
* Each ID name must be unique within an action. A second row with the same name replaces the first.

#### Properties

| **Parameter** | **Description** |
| --- | --- |
| Timestamp | UNIX timestamp of when the event was created (seconds). If not provided, the current time is used. Timestamp supports a date-time in ISO 8601 format. Use seconds. The connector does not detect milliseconds automatically. |

### Trigger Transactional Email

#### Parameters

| **Parameter** | **Description** |
| --- | --- |
| Integration ID | The ID of your email service provider integration. The ID appears in the URL of the selected integration. |

#### Integrations

| **Parameter** | **Description** |
| --- | --- |
| ID | (Required) The ID of the email service provider integration. |
| Sender Address | (Required) The email address used as the sender for this integration, overriding any other sender settings. |

#### Email Content

| **Parameter** | **Description** |
| --- | --- |
| Template ID | The ID of the email template to send. The ID appears in the URL of the selected template. |
| Subject | The email subject. Jinja is not evaluated in this field. |
| Sender Address | The email address of the sender. |
| Sender Name | The sender's first name. |
| Attachments Filename | The name of the attachment. |
| Attachments Content | Base64 encoded content of your file. |
| Attachments Content Type | The format of your attachments. |
| HTML | The HTML content of the email, between the `<html>` and `</html>` tags. CSS is supported. Jinja is not evaluated in this field. |
| Email Content Parameters | Data for email personalization used in the template. Format: `param_name`:"value". For example: `first_name`:"Marian". |
| Campaign Name | The name of the email campaign. |

#### Recipient

| **Parameter** | **Description** |
| --- | --- |
| Email | The customer's email address. If not provided, it is taken from the customer profile in Bloomreach Engagement based on the customer ID. |
| Language | Language version of your template. If the template has several language versions created, you can choose which one to use for this email. |

#### Recipient customer IDs

| **Parameter** | **Description** |
| --- | --- |
| Transfer Identity | Whether link transfer is enabled. Possible values:<ul><li>`Enabled` - default value, appends `iitt` parameter, which identifies on all clicks.</li><li>`Disabled` - appends nothing to the links, no identity transfer.</li><li>`First Click` - appends `xnpe_tifc`, which identifies on first click only.</li></ul> |

#### Email template settings

| **Parameter** | **Description** |
| --- | --- |
| Transfer User Identity | Whether link transfer is enabled. Possible values:<ul><li>`enabled` (default value)</li><li>`disabled`</li><li>`iitt`: do not transfer identity into the link.</li></ul> This setting is the same as the `transferidentity` parameter directly in the body of the request. Specify it in one place only. Specifying transfer identity in both places causes an error. |
| Consent Category | To respect the consent in the Engagement platform, specify the consent category of the customer. |
| Consent Category Tracking | To respect the tracking consent in the Engagement platform, specify the tracking consent category of the customer. |
| Email Template Custom Event Properties | Custom attributes. |
| Email Template Custom Headers | Request headers to send to the email provider. |
| Email Template URL Parameters | URL parameters used for tracking in session start events. |

### Trigger Transactional SMS

#### SMS Content

| **Parameter** | **Description** |
| --- | --- |
| Template ID | The ID of the SMS template to send. The ID appears in the URL of the selected template. |
| Message | Content of the SMS message. |
| Max Message Parts | The maximum allowed number of message parts. If exceeded, the SMS message is not sent. Minimum value: `1`, Maximum value: `8`, Default value: `8`. |
| Sender | Your sender phone number. |
| SMS Content Parameters | Data for SMS personalization used in the template. Format: `param_name`:"value". For example: `first_name`:"Marian". |
| Campaign Name | Name of the SMS campaign. |

#### Recipient

| **Parameter** | **Description** |
| --- | --- |
| Phone | The customer's phone number. If not provided, it is taken from the customer profile in Bloomreach Engagement based on the customer ID. |
| Language | Language version of your template. If the template has several language versions created, you can choose which one to use for this SMS. |

#### Recipient customer IDs

| **Parameter** | **Description** |
| --- | --- |
| Registered | (Required) One or more hard or soft IDs. Select **Registered**, or type another ID name configured in your Bloomreach project (for example, `email` or `cookie`). |

You can map multiple customer IDs in a single action. The connector sends all mapped IDs in the same request so Bloomreach can link anonymous and known profiles:

* The ID name must match the name in the Bloomreach project exactly. The connector sends the value as typed.
* Bloomreach hard IDs are case-sensitive. Lowercase values such as email addresses or registered IDs before mapping.
* If a mapped ID has no value for an event, the connector omits that ID and still sends the others. At least one ID must have a value or the action fails.
* Each ID name must be unique within an action. A second row with the same name replaces the first.

#### SMS template settings

| **Parameter** | **Description** |
| --- | --- |
| Transfer User Identity | Whether link transfer is enabled. Possible values:<ul><li>`enabled` (default value)</li><li>`disabled`</li><li>`iitt`: do not transfer identity into the link.</li></ul> This setting is the same as the `transferidentity` parameter directly in the body of the request. Specify it in one place only. Specifying transfer identity in both places causes an error. |
| Consent Category | To respect the consent in the Engagement platform, specify the consent category of the customer. |
| Consent Category Tracking | To respect the tracking consent in the Engagement platform, specify the tracking consent category of the customer. |
| SMS Template Custom Event Properties | Custom attributes. |
| SMS Template Custom Headers | Request headers to send to the SMS provider. |
| SMS Template URL Parameters | URL parameters used for tracking in session start events. |