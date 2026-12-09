---
title: Manage Context API engines
description: Create and configure Context API engines, including access controls and attribute selection.
url: https://docs.tealium.com/server-side/context-api/manage/
---

<blockquote>
Context API must be enabled for your account before you can create engines. [Contact support](https://docs.tealium.com/support/) to enable it.
</blockquote>


## Create an engine


<blockquote>
Ensure profile changes have been published before selecting engine attributes.
</blockquote>



<blockquote>
The **Filter Rule** field in the details screen is only visible after the profile has been migrated to versioned storage. For more information, see [Migrate engine configuration](#migrate-engine-configuration).
</blockquote>


To create an engine, complete the following steps:

1. Go to **Activate > Context API** and click **+ New Engine**.
1. In the **Details** screen, configure the following engine details:
    * **Name**: Enter a name for the engine.
    * **Enable Engine**: Toggle the engine on and off. The engine endpoint is off by default. Data for visitors becomes available after you enable the engine and visitors log active sessions and generate events in the system.
    
<blockquote>
Authentication and Allow PII are only available by request. If you are interested in trying these features, [contact support](https://docs.tealium.com/support/).
</blockquote>

    * **Authentication**: Controls whether requests to this endpoint require authentication.
        * **Public** (default): Any caller with the engine ID can call the endpoint.
        * **Require Authentication**: Only authenticated clients can call the engine. Unauthenticated requests return a 401 error. Callers must subscribe to the Context API in the Developer Portal and include a bearer token in the `Authorization` header. For more information, see [dev-portal-subscriptions](https://docs.tealium.com/dev-portal-subscriptions/).
    * **Allow PII**: Available only when **Require Authentication** is selected. When on, restricted (PII-marked) attributes are available for selection in the **Response** screen alongside standard attributes. Nothing is selected automatically.
        * Turning off **Allow PII** removes all restricted attributes from the engine immediately. A confirmation dialog lists the affected attributes before the change takes effect. These attributes cannot be restored.
        * Turning off **Allow PII** does not delete previously saved PII. To make previously stored data inaccessible, purge the engine data after turning off **Allow PII**. For more information, see [Purge data](#purge-data).
        * Switching back to **Public** turns off **Allow PII** automatically and triggers the same confirmation dialog.
    * **Secondary Visitor Lookups**: Set to **On** to add visitor ID attribute and string attribute lookups to this engine's endpoint, in addition to the Tealium anonymous ID lookup. For more information, see [Configure a secondary visitor lookup](#configure-a-secondary-visitor-lookup).
    * **Filter Rule**: Optionally add a rule to limit which visitors are written to and read from this engine. For more information, see [About Context API: Filter rule](https://docs.tealium.com/about-context-api/#filter-rule).
    * **Domain Allow List**: Specify domains that can use this endpoint. For more information, see [About Context API: Domain allow list](https://docs.tealium.com/about-context-api/#domain-allowlist).
1. Click **Next**.
1. In the **Response** screen, select the audiences, badges, and attributes to include in the engine. Verify your selections using the **Example Response** panel. 
<blockquote>
If you use the **Select all current and future audiences** feature, if an audience is deleted later, it could still be included in the Context API engine until you purge the engine data or the data expires.
</blockquote>

1. Select whether to use the ID (UID) or name for audiences and visitor attributes in the payload. Using audience, badge, and attribute names instead of IDs in large responses  may impact payload size.
1. Click **Next** to create the engine.
1. On the **Summary** screen, review endpoint details, including the unique endpoint URL.
1. Click **Done**, then click **Save and Publish** to apply the engine configuration.

Visitor data is collected after the engine is enabled and your visitors have active sessions.

## Edit engine

To edit an engine, go to the Context API screen and click the engine you want to update. From the edit screen, you can update the engine details and response configuration, purge engine data, toggle engines on and off, and adjust authentication and PII settings.

Turning off **Allow PII** from the edit screen triggers the same confirmation dialog described in [Create an engine](#create-an-engine).


<blockquote>
Click **Save and Publish** after editing an engine to apply your changes.
</blockquote>


### Add a filter rule


<blockquote>
The **Filter Rule** section is only visible after the profile has been migrated to versioned storage. If you do not see it, see [Migrate engine configuration](#migrate-engine-configuration).
</blockquote>


A filter rule limits which visitors are written to and read from an engine. For a conceptual overview, see [About Context API: Filter rule](https://docs.tealium.com/about-context-api/#filter-rule).

To add a filter rule to an existing engine:

1. Go to **Activate > Context API** and click the engine you want to update.
1. In the **Details** tab, go to the **Filter Rule** section.
1. Click **+ Add Rule**.
1. In the rule builder, configure the conditions using visitor attributes. Only visitor attributes are available. The **has changed** operator is not available.
1. Click **Save**.

After the filter rule is active, only visitors that match the conditions are written to and returned from the engine. Visitors that do not match return a 404 on read.

To remove a filter rule, open the **Filter Rule** section, click the drop-down arrow next to **+ Add Rule**, and select **Remove rule**.

### Configure a secondary visitor lookup

Secondary visitor lookups add two ways to retrieve a visitor from the engine endpoint beyond the Tealium anonymous ID:

* **Visitor ID attribute**: Retrieve a visitor by the value of a visitor ID attribute.
* **String attribute**: Retrieve a visitor by the value of a visitor-scoped string attribute, such as a phone number or account number.

Both lookups use the same request shape. For more information, see [Context API endpoint: Attribute value lookup](https://docs.tealium.com/context-api-endpoint/#attribute-value-lookup).

To configure a secondary visitor lookup:

1. Go to **Activate > Context API** and click the engine you want to update.
1. In the **Settings** tab, set the **Secondary Visitor Lookups** toggle to **On**.
1. In the **String Attributes** drop-down, select one or more visitor-scoped string attributes to use as lookup keys. Attributes marked as PII are not available for selection, even when **Allow PII** is on.
1. Click **Save and Publish**.


<blockquote>
Use string attributes with unique values per visitor. If multiple visitors share the same value, the lookup returns the visitor most recently written to the engine.
</blockquote>


Profiles that use cloud data activation (zero-copy) do not have a **Secondary Visitor Lookups** section.

Setting **Secondary Visitor Lookups** to **Off** hides the **String Attributes** drop-down but keeps the selection. Setting the toggle back to **On** restores the same attributes.

## Purge data

We recommend purging engine data in the following situations:

* Renaming or deleting an audience, badge, or attribute included in your engine configuration.
* Removing an audience, badge, or attribute from an engine configuration.
* Turning off **Allow PII** on an engine. Restricted attributes are removed from future responses immediately, but previously stored data remains in the engine until you purge. Purging makes that data inaccessible.

For more information about purging data, see [About Context API: Purge data](https://docs.tealium.com/about-context-api/#purge-data).

Context API provides two ways for you to purge engine data when needed:

1. In the **Context API** screen, click the action menu next to the engine you want to purge data from and select **Purge Data**.
1. In the **Edit Engines** screen, click **Purge Data** from the slideout actions.

After a data purge, previously stored engine data is no longer returned.

## Migrate engine configuration

Starting September 30, 2026, Context API engine configurations are moving into the standard save and publish workflow. After migration, engine configuration changes are versioned and roll back with your profile.

To help you migrate your legacy configuration, a migration pop-up appears when you log in. The pop-up explains the migration and gives you the option to migrate or dismiss the message and migrate later.

The migration pop-up appears when all of the following conditions are met:

* You have publish permissions on the profile.
* The profile is on its current published version.
* There are no other pending unsaved changes.

Users without publish permissions are not prompted to migrate and can continue using Context API as normal. To complete the migration, a user with publish permissions must accept the prompt and click **Save and Publish**.

If you select **Not now**, the prompt closes and reappears on future page loads until you complete the migration.

To migrate your engine configuration:

1. When the migration prompt appears, click **Migrate engines**.
1. Click **Save and Publish** to apply the changes and complete the migration.


<blockquote>
Accepting the migration prompt moves your existing engine configuration to the save and publish workflow. No engines are deleted or replaced. Engine configuration is versioned going forward from the point of migration. Changes made before migration are not retroactively versioned.
</blockquote>


New engines are versioned on profiles that have already completed migration. New engines added to profiles that have not yet migrated are not versioned until migration is complete.
