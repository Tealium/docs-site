---
title: Google Ads Data Manager
description: Connect Tealium to Google Ads through Google Data Manager to send Customer Match audiences and conversion events.
url: https://docs.tealium.com/server-side-connectors/google-ads-data-manager/
---
Tealium sends audience and conversion data to Google Ads through the Google Data Manager API. To use the Data Manager API connectors, create a product link that adds Tealium as a connected product in your Google Ads account.

## About the product link

A product link in Google Ads Data Manager authorizes Tealium, as a Google data partner, to upload data to your Google Ads account. After you create the link, Tealium uploads data with its own partner credentials. Ongoing uploads do not depend on a user's Google sign-in.

When you link Tealium in Google Ads, you select a use case: **Audiences** or **Conversions**. The use case controls which type of data Tealium uploads to your account.

You can link a Google Ads customer account or a manager account (an account that manages other Google Ads accounts). A manager-account link covers the manager account and the client accounts under it.

## Choose a connector

Select the connector that matches the use case you chose in Google Ads.

| Use case | Connector | Description |
|---|---|---|
| Audiences | [Google Ads Customer Match](https://docs.tealium.com/google-ads-customer-match-connector/) | Add users to and remove users from Customer Match lists. |
| Conversions | [Google Ads Data Manager Conversions](https://docs.tealium.com/google-ads-data-manager-conversions-connector/) | Send online and offline conversion events, including conversion data, ad identifiers, and user identifiers. |

For product link steps, see the following sections:

* [Google Ads Customer Match: Link Google Ads to Tealium](https://docs.tealium.com/google-ads-customer-match-connector/#link-google-ads-to-tealium)
* [Google Ads Data Manager Conversions: Link Tealium to Google Ads](https://docs.tealium.com/google-ads-data-manager-conversions-connector/#link-tealium-to-google-ads)

The Google Ads Customer Match connector also supports creating the product link from Tealium.

## Migrate existing Customer Match actions

The legacy Google Ads Customer Match actions use the older Google Ads API and are deprecated:

* Add User to Remarketing List
* Remove User from Remarketing List

To move these actions to the Data Manager API, see [Migrate Google Ads Customer Match actions to the Google Data Manager API](https://docs.tealium.com/google-data-manager-api-migration-guide/).

## About data handling and consent

The Google Ads Customer Match connector requires user identifiers that are normalized and hashed with SHA-256. Map values that are already hashed, or map plain-text values and the connector normalizes and hashes them. The connector removes invalid pre-hashed values before sending the request.

The Google Ads Data Manager Conversions connector passes mapped consent values to Google without modification.

You are responsible for collecting and managing consent, and for sending only appropriate data to Google.
