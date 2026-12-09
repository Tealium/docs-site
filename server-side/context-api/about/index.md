---
title: About Context API (formerly Moments API)
description: Context API is a high-performance, configurable endpoint that retrieves a targeted slice of live visitor context for real-time personalization, AI systems, and cross-channel experiences.
url: https://docs.tealium.com/server-side/context-api/about/
---

<blockquote>
Contact your account manager to enable Context API for your account.
</blockquote>


Context API is a composable Customer Data Platform (CDP) API that retrieves a fast, targeted slice of live visitor context. Instead of returning a full visitor profile, it returns only the audiences, badges, and attributes your app, service workflow, or AI system needs for a specific decision or experience. Integrate Context API into your Tealium client-side applications, wherever `utag.js` is installed, in Tealium for Mobile, or into any agentic AI framework such as LangChain via the [managed MCP server](#mcp-server).

## How it works

Context API uses configurations called _engines_ that let you customize API responses to retrieve only the data you need for current visitors. For example, instead of retrieving an entire visitor profile, Context API retrieves only the audience, badge, and attribute data you select in the engine configuration.

After you configure the engine, Context API creates a unique endpoint that you integrate into your workflow.

### Use cases

Context API can be used any time you need real-time visitor data for personalized experiences, including:

* Personalization (first-page and beyond), including anonymous visitor lookup before an active session is established.
* Next best action in combination with data enrichment logic.
* Customer service and cross-channel experiences using visitor ID lookups across devices and channels.
* AI and agent-based systems via the managed MCP server.
* Enterprise-grade API management and compliance.

For example, when a visitor returns to your website or app, a request is made to the unique Context API endpoint for visitor data. Context API is optimized to provide only the data you need, so the API sends a real-time, streamlined response back to your app. With that critical data, you can activate additional logic to trigger personalized experiences for your visitor.

### Engines

Context API engines let you configure the visitor data to store in each unique endpoint and the domains allowed to access those endpoints.

When you configure an engine, you select only the audiences, badges, and attributes necessary for your use case. The Context API engine shows you the JSON response as you build it, which lets you verify the accuracy and scope of your requests. 

Data for visitors becomes available after you enable the engine and visitors log active sessions and generate events in the system. For example, when a visitor visits your site, Context API determines if the new visitor events impact the audiences, badges, and attributes defined in your engine configuration. Data is written to a unique data store for each engine only when visitor data needs to be updated.

Engines update their data stores in real-time, so the API endpoint data remains up-to-date as visitors interact with your brand.

By default, you can enable up to 10 engines per profile so that you can create a customized engine for each specific business case. If you need to enable additional engines, contact Tealium Support.

### Reads and writes

A _read_ is a request to retrieve visitor data from an engine. A read is counted towards your quota regardless of whether data is found. If Tealium rejects a read due to rate limiting, you are not charged.

A _write_ is an update to visitor profile data stored by Context API for an engine. For stitched visitors, Context API executes a separate write for each associated visitor ID, such as anonymous IDs and configured visitor ID values. The total number of writes depends on the number of engines and the number of associated visitor IDs linked to the stitched visitor.

For example, a visitor visits a site from two devices, which results in two anonymous IDs:

* Desktop anonymous ID `tealium_visitor_id` = `abc123`.
* Mobile anonymous ID `tealium_visitor_id` = `bcd234`.

These result in two visitor profiles, A and B:

![](https://docs.tealium.com/images/server-side/visitor-stitching-example-first-visit.png)
![](https://docs.tealium.com/images/server-side/visitor-stitching-example-second-visit.png)  

The visitor's email address is `user@example.com`, which populates the configured visitor ID attribute and is used to stitch the profiles associated with both devices into a new master profile (C).

![](https://docs.tealium.com/images/server-side/visitor-stitching-profile-c-created.png)

If the account has a single engine and the visitor has an attribute that qualifies it for writing, the system writes that data one time for each visitor profile:

* If visitor ID lookups are enabled, 3 writes (3 visitor profiles × 1 engine).
* If visitor ID lookups are disabled, 2 writes (2 visitor profiles × 1 engine).

![](https://docs.tealium.com/images/server-side/moments-api/moments-api-visitor-stitching-1.png)

If the account has five identically configured engines and the visitor has an attribute that qualifies it for writing, the system writes that data five times for each visitor profile:

* If visitor ID lookups are enabled, 15 writes (3 visitor profiles × 5 engines).
* If visitor ID lookups are disabled, 10 writes (2 visitor profiles × 5 engines).

![](https://docs.tealium.com/images/server-side/moments-api/moments-api-visitor-stitching-2.png)

For more information about visitor stitching, see [about-visitor-stitching](https://docs.tealium.com/about-visitor-stitching/).

### Endpoints

Context API creates a unique endpoint for each engine. Visitor data is returned as a JSON object. 

Tealium has benchmarked the average Context API endpoint performance at 60 ms for payload sizes of 1 kB and smaller. 

To retrieve visitor data, configure a [Tag Management Advanced JavaScript Code Extension](https://docs.tealium.com/advanced-javascript-code-extension/) to make a request to the [Context API endpoint](https://docs.tealium.com/context-api-endpoint/). 


<blockquote>
Data is not available for visitors that have not had an active session since turning on the engine.
</blockquote>


### MCP server

The Context API managed MCP server provides AI systems and LLMs with secure, real-time access to visitor profile data using the Model Context Protocol (MCP). Because Tealium hosts and manages the server, there is no infrastructure to deploy or maintain. AI agents connect to the server to retrieve targeted customer context for personalization, analytics, and automation. 

The server supports both anonymous ID and visitor ID attribute lookups, matching the same retrieval methods available through the standard endpoint.

For more information, see [context-api-mcp-server](https://docs.tealium.com/context-api-mcp-server/).

### Visitor identifiers

Context API endpoints support GET requests that use the Tealium anonymous ID, a visitor ID attribute, or a string attribute to retrieve visitor data.

* **Anonymous ID**: A unique and anonymous value assigned to a visitor on each visit to a site or each use of an app. The anonymous ID tracks a visitor over multiple visits from the same browser or app, but not across different browsers or devices.
* **Visitor ID attribute**: A special attribute type in CDP that gets its value from a user identifier and is used in visitor stitching.
* **String attribute**: Any visitor-scoped string attribute selected as a lookup key in the engine configuration, such as a phone number or account number. String attribute lookups do not stitch visitor profiles. For more information, see [Configure a secondary visitor lookup](https://docs.tealium.com/context-api-manage-engines/#configure-a-secondary-visitor-lookup).

For more information, see [Anonymous IDs, user identifiers, and visitor ID attributes](https://docs.tealium.com/anonymous-user-visitor-id-attributes/).

### Governance


<blockquote>
Authentication and Allow PII are only available by request. If you are interested in trying these features, [contact support](https://docs.tealium.com/support/).
</blockquote>


Context API includes built-in controls for secure, production-grade deployment:

* **Authentication**: Set each engine to **Public** or **Require Authentication**. Authenticated engines accept only requests with a valid bearer token from the Developer Portal. Recommended for engines that return PII or restricted data. For more information, see [dev-portal-subscriptions](https://docs.tealium.com/dev-portal-subscriptions/).
* **PII access controls**: Attributes marked as [restricted data](https://docs.tealium.com/about-restricted-data/) are excluded from API responses by default. Authenticated engines can include restricted attributes when **Allow PII** is enabled in the engine configuration.
* **Domain allow lists**: Restrict which domains can query your engine endpoints.
* **Filter rules**: Restrict which visitors are written to and readable from an engine. For details, see [Filter rule](#filter-rule).
* **Permissions**: Control who can create, edit, or delete engines using role-based access.
* **Purge data**: Make outdated engine data inaccessible at any time without affecting visitor records.

For details, see [Domain allowlist](#domain-allowlist), [Permissions](#permissions), and [Purge data](#purge-data).

## Limits

The Context API has the following default limits:

* Read rate limit per profile across all engines: 200 requests/second/profile
* Maximum enabled engines per profile: 10
* Maximum size of Context API data that can be stored per visitor per engine: 1 kB 
<blockquote>
If your visitor attribute data exceeds the data store limit, it is not stored for that visitor.
</blockquote>

* Data available in Context API endpoint: 30-day retention if no new events are processed

If you need higher limits for your use case, contact your Tealium account manager.

## Purge data

Context API lets you make outdated engine data inaccessible using the purge data feature.

The following examples describe situations in which you may want to purge data from an endpoint:

* Renaming or deleting an audience, badge, or attribute included in your engine configuration.
* Changing the personally identifiable information (PII) status of an attribute. If you change the PII status of an attribute, sensitive information may still be stored in the API endpoint.
* Removing an audience, badge, or attribute from an engine configuration.
* Turning off **Allow PII** on an engine. Restricted attributes are removed from future responses immediately, but previously stored data remains in the engine until you purge. Purging makes that data inaccessible.

If an audience, badge, or attribute used in an engine is deleted from CDP or the engine configuration, that item is no longer populated in the endpoint moving forward. Engine data that contains the removed attributes are unchanged. In general, if removing a dependency causes breaking changes in your endpoint integration, you may want to purge the engine data. 


<blockquote>
Purging data only affects Context API engine data. Visitor records are not affected.
</blockquote>


For more information about purging engine data, see [Manage Context API engines > Purge data](https://docs.tealium.com/context-api-manage-engines/#purge-data). 

## Domain allowlist


<blockquote>
We recommend creating a domain allowlist only after you test the API endpoint.
</blockquote>


An allowlist prevents untrusted domains from making requests to your Context API endpoints. Add specific domains to the allowlist when you configure the engine. 

Context API allows or restricts calls to the endpoint by comparing the domain in the `Referer` HTTP request header to the allowlist defined in the Context API engine:

* Domains match: The request is processed.
* Domains do not match: The request is not processed and returns a 403 error.

If you do not list any domains, all domains are allowed.

### Subdomains

When you add a domain to the allow list, all of its subdomains are automatically included. For example, if you allow `example.com`, any subdomain that matches `*.example.com` is included.

## Permissions

Context API functionality is managed through the following permission levels:

* **Create, edit, delete engines and purge engine data** 
  * Editor or publisher legacy permissions 
  * Write or delete access in platform permissions  
* **View engine list**
  * Viewer legacy permissions or read access in platform permissions

## Filter rule

A filter rule is an optional condition you configure in the **Details** tab of each engine. When active, it limits which visitors are written to and read from that engine.

Use a filter rule for consent enforcement, to guarantee that only consented visitors are accessible, or for cost control, to reduce billable write volumes on test or limited-scope engines.

By default, all visitors are written and readable. Adding a filter rule changes both behaviors:

* **Writes**: Only visitors whose visitor attributes match the rule conditions trigger a write to the engine.
* **Reads**: The engine returns only visitors that match the filter. Visitors that do not match return a 404, even if a write previously occurred for that visitor.

Filter rules are built using visitor attributes only. Visit and event attributes are not available as conditions, and the **has changed** operator is not available.


<blockquote>
The **Filter Rule** section is only visible after the profile has been migrated to versioned storage. If you have legacy engines, complete the [migration](https://docs.tealium.com/context-api-manage-engines/#migrate-engine-configuration) before configuring a filter rule.
</blockquote>


For steps to add or remove a filter rule, see [Add a filter rule](https://docs.tealium.com/context-api-manage-engines/#add-a-filter-rule).

## Context API compared with Data Layer Enrichment API

Both Context API and [Data Layer Enrichment API](https://docs.tealium.com/data-layer-enrichment-public-api/) let you retrieve live visitor data, but the use cases, configurations, and implementations are different. Refer to the following comparison to learn more about the differences between these two visitor profile data retrieval methods.

| | **Context API**| **Data Layer Enrichment API**|
|---|---|---|
|**Use case**| Real-time access to current visitor data for first-page personalization and beyond.| Live visitor data available in real-time to near-real-time after an initial processed event.|
|**Rates**| 200 requests/second | - |
|**Active visitor session required** | No | Yes|
|**Available data**| Audience, badge, or [supported attribute data types](https://docs.tealium.com/context-api-endpoint/#objects).<br> Names and IDs of audiences and badges available. | Attributes other than visitor IDs, funnels, and timelines, listed by attribute IDs. For badges and audiences, names are available.<br>For badge names, combine with [Profile Definition API](https://docs.tealium.com/get-profile-definition-api/).|
|**Lookup ID**| Tealium anonymous ID, visitor ID attribute value, or string attribute value | Tealium anonymous ID|
|**Authenticated endpoint**| Optional. Engines can require authentication via the Developer Portal. | No|
|**Access to PII** | Optional. Restricted attributes can be included on authenticated engines with **Allow PII** enabled. | No |
|**Custom response object** | Yes | No|
|**Implementation**|API| API or Tealium Collect tag|

## Get started

A workflow using Context API includes the following steps:

1. Consider what audiences, badges, and attributes you need to create personalized experiences.
1. Create a Context API engine to populate your customized endpoint with the visitor data you need.
1. Integrate the endpoint into your Tealium client-side applications, wherever utag.js is installed, or in Tealium for Mobile. 
1. Gather and activate your data.
