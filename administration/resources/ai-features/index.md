---
title: Tealium AI features
description: Tealium offers AI features to enhance your experience in the product interface.
url: https://docs.tealium.com/administration/resources/ai-features/
---
## Introduction

Tealium AI features are designed to enhance your experience by providing intelligent assistance within the product interface. These features are released independently, allowing for incremental updates and improvements.

An account admin controls which AI features are available and which profiles can use each one from AI Settings.

## AI Settings

Use AI Settings to manage AI features for the account. When a feature is on, the admin selects the profiles that can use it. When a feature is off, the feature is unavailable in all profiles. AI Settings stages changes until the admin clicks **Save**.

### Requirements

Access to AI Settings requires the following:

* Account admin role

### Access AI Settings

To open AI Settings, click your initials in the upper-right corner and select **AI Settings**.

### Manage an AI feature

To turn an AI feature on and select the profiles that can use it:

1. Open **AI Settings**.
1. Set the toggle for the feature to **On**. The **Assign to Profiles** slideout opens.
1. Select the profiles that can use the feature. To narrow the list, use the search box. To select every eligible profile, select the checkbox in the column header.
1. Click **Done** to stage the selection.
1. Click **Save** to apply all staged changes to the account.

To turn a feature off, set the toggle to **Off** and click **Save**. Turning a feature off makes it unavailable in all profiles. Turning the feature back on restores the previous profile selection.

Only eligible profile types appear in the profile picker for each feature. For example, AI Enrichments is only available for server-side profiles.

### Edit assigned profiles

To edit the profiles assigned to a feature:

1. Open **AI Settings**.
1. Next to the feature, click the profile selector (shown as **N profiles enabled**). The **Assign to Profiles** slideout opens.
1. Update your selection.
1. Click **Done**, then click **Save**.

### View AI Settings as a non-admin

Non-admin users can open AI Settings to see which AI features are available in the current profile. The page is read-only and displays this message: `AI features available in the profile you're working in. Contact an Account Admin to request changes.`

To change which features are available in a profile, contact an account admin.

## Features

Tealium AI features include the following.


<blockquote>
You may not see all features in AI Settings. Some features are only available to select customers. If you are interested in a feature that is not available in your account, [contact support](https://docs.tealium.com/support/).
</blockquote>


### AI Assistant - Knowledge Base

The AI Assistant answers questions about how to configure and use Tealium products based on official documentation. The AI Assistant is available for tag management profiles. For server-side profiles, the AI Assistant is available only when Tealium Studio is not turned on.

In addition to general queries, the AI Assistant includes preconfigured buttons for advanced tasks:

* **Latest Profile Version Summary**: Provides a summary of configuration changes made to the profile in the latest published version. Works for both client-side and server-side profiles.
* **Find an Attribute**: Assists in locating server-side attributes based on natural language searches. For example, to find any attributes that use rolling sum enrichments or any attributes referenced by badges.

Access the AI Assistant by clicking the icon at the right side of the top header, as shown below.

![](https://docs.tealium.com/images/administration/ai-assistant-icon.png)

#### Ask a question

The AI Assistant provides a simple interface for asking questions, as shown in the following figure.

![](https://docs.tealium.com/images/administration/ai-assistant-initial-screen.png)

After you ask a question, the AI Assistant provides an answer. You may need to scroll down to see the complete response. A **Sources** link is included at the end of the response, which provides links to related documentation on [docs.tealium.com](https://docs.tealium.com/).

To get help from the AI Assistant, enter your question in the text box at the bottom of the screen. The question and the results are displayed.

The following example shows the results of asking "How do I create a new attribute?".

![](https://docs.tealium.com/images/administration/ai-assistant-example-question.png)

The following example shows an expanded **Sources** link at the end of the response:

![](https://docs.tealium.com/images/administration/ai-assistant-sources-link.png)

### Productivity Agents


<blockquote>
Productivity Agents is only available to select customers. If you are interested in trying this feature, [contact support](https://docs.tealium.com/support/).
</blockquote>


Productivity Agents is a collection of AI writing assistants that help you work faster in Tealium. Turning Productivity Agents on makes all agents in the collection available in the selected profiles. An account admin selects which profiles can use Productivity Agents in AI Settings.

The collection includes the following agents:

#### Functions AI assistant

The functions writer is a context-aware AI assistant built into the functions code editor. It generates JavaScript code, trigger rules, and test payloads for any function type based on plain-language descriptions.

The functions writer is part of Productivity Agents. For more information, see [Functions writer AI assistant](https://docs.tealium.com/functions-writer/).

![](https://docs.tealium.com/images/server-side/functions-ai-assistant.png)

#### AI Note Generation

The AI Note Generation feature (also known as NoteGen Agent, Note Generator) generates note suggestions for supported configuration components, such as Tag Management variables and Customer Data Platform (CDP) audiences. The user clicks **AI Note** to generate a suggested note for the selected component.

![](https://docs.tealium.com/images/administration/notegen.png)

Click **AI Note** below the **Notes** field to generate a note for the selected configuration component.

![](https://docs.tealium.com/images/administration/notegen-accept.png)

Click **Accept** to use that note.

AI Note Generation is currently available for the following configuration components:

* Tag Management variables
* CDP audiences

AI Note Generation for additional configuration components will be added in the future.

#### SQL writer

The SQL writer AI assistant generates SQL queries from plain-language prompts against cloud data source tables, views, schemas, or databases.

The SQL writer is available in the advanced query configuration when creating or editing a cloud data source and is part of Productivity Agents. For more information, see [Manage a cloud data source](https://docs.tealium.com/manage-cloud-data-source/#sql-writer).

![](https://docs.tealium.com/images/administration/sql-writer-ai-assistant.png)

### Tealium Studio


<blockquote>
Tealium Studio is only available by request. If you are interested in trying this feature, [contact support](https://docs.tealium.com/support/).
</blockquote>


Tealium Studio is a conversational AI interface for exploring and understanding the objects in your server-side profiles. An account admin grants additional access through Platform Permissions.

For more information, see [Studio](https://docs.tealium.com/ai-studio/).

### Tealium Configuration MCP


<blockquote>
Tealium Configuration MCP is only available to select customers. If you are interested in trying this feature, [contact support](https://docs.tealium.com/support/).
</blockquote>


Tealium Configuration MCP allows external AI agents to access and interact with your server-side profile through the Model Context Protocol (MCP). Tealium Configuration MCP is available for server-side profiles.

For more information, see [About Tealium Configuration MCP](https://docs.tealium.com/about-config-mcp/).

### AI Enrichments


<blockquote>
AI Enrichments is only available to select customers. If you are interested in trying this feature, [contact support](https://docs.tealium.com/support/).
</blockquote>


AI Enrichments applies AI processing to visitor and event data and routes AI-generated attributes back into the data pipeline. AI Enrichments is available for server-side profiles.

For more information, see [AI enrichments](https://docs.tealium.com/ai-enrichments/).

### AI recommendations


<blockquote>
AI recommendations is only available to select customers. If you are interested in trying this feature, [contact support](https://docs.tealium.com/support/).
</blockquote>


AI recommendations analyzes your attributes and visitor data to suggest audiences to create. It applies an industry-specific knowledge base to generate each recommendation. Each recommendation includes suggested conditions, an explanation of why the audience was recommended, next best actions, and an estimated audience size.

An account admin selects which profiles can use AI recommendations in AI Settings.

![](https://docs.tealium.com/images/server-side/audiences/ai-recommendations-tab.png)

For more information, see [AI audience recommendations](https://docs.tealium.com/ai-audience-recommendations/).

----

## Terms of Service for the Tealium AI Assistant

**Effective Date: November 6, 2025**

This Terms of Service ("TOS") governs your use of the AI Assistant, which is provided and operated by Tealium Inc. ("Tealium"). By using the AI Assistant, you agree that you: (a) are authorized by your employer to use services that include artificial intelligence-enabled technologies, and (b) will comply with these terms. 

1. **Purpose and Functionality.** The AI Assistant is an AI-powered chatbot designed to answer questions about how to use and configure Tealium’s software-as-a-service products. The AI Assistant is built on the AWS Bedrock platform. **The results are not reviewed by a human.** Therefore, use of the AI Assistant is not a substitute for professional advice.

1. **Ability to Opt Out; Additional Questions.** If, for any reason, you do not want to use the AI Assistant, you can contact your Tealium representative for assistance with opting out. You can also email legal@tealium.com to opt out or to ask any questions about this TOS.

1. **User Responsibilities.**
By using the AI Assistant, you agree that you will:  
    * Use it only for lawful purposes.
    * Not input any data that you collect or orchestrate through the use of Tealium’s services (which may be called “Customer Data” or something similar in your master services agreement with Tealium), as the AI Assistant is not designed for processing such information.
    * Not input any other personal data. Personal data means information that relates to an identified or identifiable individual, such as a name, email address, phone number, location data, or IP address. The AI Assistant is not designed for processing such information.

1. **Data Protection and Privacy.**  
    * The AI Assistant processes user interactions in accordance with applicable laws and regulations, including, without limitation, the GDPR, the CCPA, and the European Union Artificial Intelligence Act (the “EU AI Act”).
    * Conversations are not used for model training, but may be monitored for compliance reasons. Conversations are deleted every 30 days.

1. **Compliance with the EU AI Act**  
    * The AI Assistant is classified as a limited-risk AI system under the EU AI Act.
    * Users are informed that they are interacting with AI.
    * Transparency measures ensure that responses are generated autonomously without human review.

1. **Additional thoughts about the AI Assistant**  
    * As with any AI system, Tealium cannot and does not guarantee the accuracy or reliability of AI Assistant responses.
    * Tealium is not liable for any harm arising from reliance on AI Assistant responses.
    * We are still here to help if the AI Assistant doesn’t answer your question. Never hesitate to reach out to your Tealium representative if you need additional help. 

1. **Modifications to the TOS.** Tealium reserves the right to update these Terms of Service. Users will be notified of significant changes.
