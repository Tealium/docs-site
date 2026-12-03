---
title: Event specifications
description: Event specifications are a way to validate the quality of incoming data.
url: https://docs.tealium.com/server-side/event-health/event-specs/
---
## How it works

Event specifications (also referred to as event specs) define the expected [data layer](https://docs.tealium.com/an-introduction-to-the-data-layer/) for your events. You can validate event data in real time using the [live events chart](https://docs.tealium.com/about-live-events/) or the [event specification detail view](https://docs.tealium.com/manage-event-specifications/).

An event specification defines the following:

* **Event name:** The value of the `tealium_event` attribute identifies the event and its associated event specification. For example, if the value is `video_complete`, the system looks for an event specification named `video_complete` to validate the incoming event.
* **Attributes:** The data expected for the event, such as `video_id`, `video_length`, or `video_platform`.
* **Data types:** The expected data type of each attribute, such as string, number, or boolean.
* **Required and optional attributes:** Whether each attribute must be present for the event to be valid.

### Event validation

During validation, the system checks attributes for presence, data type, empty values, and any configured data value rules.

An event is invalid if any of the following conditions apply:

* A required attribute is missing.
* A required or optional attribute has the wrong data type.
* A required or optional string attribute has an empty value (`""`) or contains only spaces.
* A required or optional attribute fails a configured data value rule.

The empty-value check also applies to strings within arrays. For example, an array containing an empty string (`[""]`) fails validation.

Optional attributes that are absent from the event are not evaluated and do not affect the validation result.

If an attribute might not have a value, mark it as optional and omit it from the event instead of sending an empty string (`""`).

For information about configuring data value rules, see [Add a validation rule to an attribute](https://docs.tealium.com/manage-event-specifications/#add-a-validation-rule-to-an-attribute).


<blockquote>
Validation is limited to 100 attributes per event. Required attributes are evaluated first in alphabetical order, followed by optional attributes in alphabetical order. Attributes beyond this limit are not validated.
</blockquote>


Event specifications do not filter out data. The system processes events even if they fail validation.

### Example event specification

The following example shows the attributes and values of a `video_complete` event:

```json
{
    "tealium_event": "video_complete",
    "video_id": "xWlEk2i9r5Q",
    "video_length": 300,
    "video_name": "How to track videos in Tealium",
    "video_platform": "YouTube"
}
```

The following image shows the event specification for the `video_complete` event:

![](https://docs.tealium.com/images/server-side/whiteui-eventspecifications-videocomplete.png)
<!-- GAP: replace whiteui-eventspecifications-videocomplete.png with a screenshot of the video_complete spec showing defined types (String, Number) for each attribute, required toggles enabled for the four required attributes, and video_quality as an optional String attribute -->

* The `tealium_event` attribute identifies the event as `video_complete`.
* The **Definitions** table lists the expected attributes, their data types, and whether each attribute is required.

### Benefits

Event specifications help you:

* Standardize event implementations across platforms.
* Evaluate the quality of incoming event data.

## Validation status attribute

After validation, events that match an event specification contain the reserved `tealium_event_spec_status` string attribute in their payload.

The following table describes the possible validation results:

| Status | Description |
|---|---|
| `PASS` | The event matches an event specification and passes validation. |
| `FAIL` | The event matches an event specification and fails validation. |
| Not present | The event does not match an event specification, so the system does not add the attribute to the payload. |

The `tealium_event_spec_status` attribute is reserved. If an incoming event already contains this attribute, the system removes the value before processing to prevent spoofing.

To use the validation status in downstream systems, define `tealium_event_spec_status` as an [event attribute](https://docs.tealium.com/manage-es-attributes/). No enrichment is required.

After you define the attribute, you can use it in connectors, event feeds, and other features that support event attributes.

## View event specification statistics

![](https://docs.tealium.com/images/server-side/event-health-table.png)

The **Event Health** window displays aggregate statistics across event specifications and statistics for individual event specifications. Select a time frame to view statistics for that period.

The **Event Health** window displays the following statistics:

* **Total Volume**  
The total number of events received in the selected time frame.
* **Valid Events**  
The number of events that match an active event specification and pass validation.
* **Invalid Events**  
The number of events that match an event specification but fail validation. To resolve validation errors, update the installation code that sends the events or adjust the event specification.
* **No Spec**  
The number of events that do not match an event specification. These events either lack the `tealium_event` attribute or have a value that does not match an existing event specification.

For information about the conditions that determine whether an event is valid or invalid, see [Event validation](#event-validation).

The **Defined Events** table lists all existing event specifications and displays the **Total Volume**, **Valid Events**, **Invalid Events**, and **No Spec** statistics for each specification.

## View event specification details

Click an event specification in the **Defined Events** table to view its details.

The top of the page displays statistics for the event specification, including the total volume of events matching the specification and the percentages of valid, invalid, and no-spec events.

The **Definitions** table lists the expected attributes, their data types, and whether each attribute is required.

### Code sample

From the event specification details window, click **Code** and select your data source to view the base code and examples for the event specification.

The following example shows the tracking code for the `video_complete` event for a data source named `My iOS App`:

![](https://docs.tealium.com/images/server-side/whiteui-eventstream-eventspecifications-viewcode.png)

## Event specifications in live events

After you create an event specification and implement the tracking code, use the live events chart to view incoming events in real time and evaluate their data quality.

For more information, see [Live events](https://docs.tealium.com/about-live-events/#filter-by-specification-status).