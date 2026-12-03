---
title: Skeepers Surveys Tag Setup Guide
description: This article describes how to set up the Skeepers Surveys tag in your tag management account.
url: https://docs.tealium.com/client-side-tags/skeepers-surveys-tag/
---
Skeepers Surveys (formerly MyFeelBack) displays targeted website surveys based on visitor attributes and browsing behavior. The tag loads the Skeepers deployment script so that surveys display according to the trigger rules in your Skeepers account.

## Tag tips

* This tag fires on view events only.
  * On the first view event, the tag loads the Skeepers deployment tag script.
  * On later view events, such as page changes in a single-page application, the tag updates the page data and re-checks survey triggers without reloading the script.
  * The tag ignores link events.
* The page domain must match the domain of your Skeepers deployment. If the domains do not match, surveys do not display.
* Skeepers does not provide a consent API. To control when this tag loads, apply a consent category to the tag. For more information, see [About consent management](https://docs.tealium.com/about-consent-management/).
* Skeepers stores attribute values in the visitor's browser. Do not map email addresses or names. Map pseudonymous identifiers instead.
* Load one Skeepers Surveys tag per page. If your site already loads Skeepers with a Custom Container tag or a hard-coded deployment tag, remove the existing Skeepers tag or code in the same publish that adds this tag.
* Set **Privacy Mode** in the tag configuration, not in page code.
* If your site uses a Content Security Policy, allow `*.skeepers.io`, `*.myfeelback.com`, and `c7hn3ry3r4.execute-api.us-east-1.amazonaws.com`.

## Tag configuration

Go to the tag marketplace to add a new tag. For more information, see [About tags](https://docs.tealium.com/about-tags/).

When adding the tag, configure the following settings:

* **Actor ID**: (Required) Your Skeepers Actor ID. The Actor ID is the value between `/actor/` and `/action` in the deployment tag script URL. For example, `https://actor.cxr.skeepers.io/actor/{ActorID}/action`.
* **Privacy Mode**: Turns off browsing history and the cross-subdomain cookie when set to **True**. The default value is **False**.
* **Cross-Subdomain Cookie**: Shares the Skeepers visitor cookie across your subdomains. The default value is **True**. When **Privacy Mode** is set to **True**, Skeepers does not share the cookie, regardless of this setting.

## Load rules

Load the tag on all pages or set conditions for when your tag loads. For more information, see [About load rules](https://docs.tealium.com/about-load-rules/).

## Data mappings
Data mappings send values from data layer variables to the corresponding variables in the vendor tag. For more information, see [About data mappings](https://docs.tealium.com/about-data-mappings/).

The available categories are:

### Configuration

Select a destination to override a value set in the tag configuration.

| Variable | Type | Description |
|:---------|:-----|:------------|
| `actor_id` | String | Overrides the Actor ID set in the tag configuration. |

### Standard

| Variable | Type | Description |
|:---------|:-----|:------------|
| `page_url` | String | The page path used in visited-page conditions. Defaults to the current page path. |
| `lang` | String | The survey language as an ISO 639-1 code, optionally with a country code. For example, `fr` or `nl-BE`. |

### Attributes

Enter the attribute system name exactly as it appears in your Skeepers Tracking settings. The tag sends the mapped value to Skeepers as a visitor attribute with that name. The tag ignores the reserved names `_context`, `__proto__`, `constructor`, and `prototype`.

| Variable | Description |
|:---------|:------------|
| `attr.###` | Visitor attribute. Replace `###` with the attribute system name (for example, `attr.customer_segment`). |

### Page Properties

Enter the name of the page property to store in the visitor browsing history.

| Variable | Description |
|:---------|:------------|
| `page_prop.###` | Page property. Replace `###` with the property name (for example, `page_prop.product_type`). |
