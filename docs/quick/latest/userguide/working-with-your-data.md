

# Working with your data in AWS Quick chat

AWS Quick answers from the data that you have access to, from the web, and from its own knowledge. For any conversation, you can point it at specific spaces, files, or folders. When an answer includes numbers from your data, you can see how Quick worked them out and correct it in your next message.

## Scoping response generation to specific data
<a name="data-filter"></a>

The default agent, **Quick**, can use the spaces and integrations that you have access to, along with its underlying large language model (LLM), to answer your prompts. To focus a conversation on your team's data, add one or more spaces to it.

**To add spaces to a conversation**

1. In the message box, choose **Add context** (**\+**).

1. Choose **Spaces**.

1. In the **Spaces** dialog, select one or more spaces.

1. Choose **Apply**.

### Agents with linked spaces and connections
<a name="agents-with-linked-spaces-and-connections"></a>

An agent's owner can link spaces and connections to the agent. The agent uses its linked spaces and connections as its primary source for requests in its domain, but it isn't limited to them. It can still use other spaces and integrations that you have access to, and its LLM knowledge. To keep an agent's answers focused on its linked resources, say so in the agent's instructions.

## Chatting with a space
<a name="chat-with-spaces"></a>

A space holds the documents, dashboards, datasets, topics, knowledge bases, and actions that your team shares. When you attach a space, Quick looks there first for your data. To attach a space, follow the steps in [Scoping response generation to specific data](#data-filter). After you apply your choice, the **Spaces** item in **Add context** shows how many spaces are attached.

While spaces are attached, Quick searches them for your data. It searches the rest of your account only when you ask it to, or when nothing in the attached spaces matches. In that case, it tells you that the results came from outside the spaces that you attached. It can still answer general questions from its own knowledge. Attached spaces apply to the current conversation only, so a new conversation starts with none.

To ground a conversation in a knowledge base, attach a space that contains it. For more information, see [Organize, collaborate, and share resources with spaces in AWS Quick](working-with-spaces.md) and [Knowledge](knowledge.md).

## Uploading files
<a name="file-uploads"></a>

To ask about a document, spreadsheet, or image, attach it to your message.

**To upload files**

1. In the message box, choose **Add context**.

1. Choose **Upload files**.

1. Select the files.

You can also drag files into the conversation or paste them into the message box. Each file shows as a card in the message box until you send it, and Quick cites the files that it used in its response.

You can upload the following types of files:
+ Documents – Word (`.doc`, `.docx`), PDF (`.pdf`), PowerPoint (`.ppt`, `.pptx`), text (`.txt`, `.rtf`), Markdown (`.md`, `.markdown`), and webpages (`.html`, `.htm`)
+ Spreadsheets and data – Excel (`.xls`, `.xlsx`), CSV (`.csv`), JSON (`.json`, `.jsonl`, `.ndjson`), XML (`.xml`, `.xslt`), YAML (`.yaml`, `.yml`), and captions (`.vtt`)
+ Email – Outlook (`.msg`) and `.eml`
+ Images – PNG (`.png`) and JPEG (`.jpeg`, `.jpg`)
+ Code – JavaScript (`.js`), Java (`.java`), and Python (`.py`)
+ Archives – ZIP (`.zip`)

On the web, images must be PNG or JPEG. If you attach a GIF or WebP image, Quick asks you to convert it first. Audio and video files aren't supported.

Before Quick sends a file, it checks the file against your organization's data loss prevention (DLP) rules. If the check flags a file as sensitive, you see a warning that you acknowledge before Quick sends the file. If the check blocks a file, remove the file to continue.

For the maximum file and image sizes, see [Usage limits](usage-limits.md). To work with a larger set of files, or to share them with your team, upload them to a space instead. For more information, see [Organize, collaborate, and share resources with spaces in AWS Quick](working-with-spaces.md).

## Giving Quick access to local folders
<a name="chat-local-folders"></a>

In the desktop app, you can let Quick read, edit, and search the files in folders on your computer. On the web, **Local folders** shows the folders that Quick can already use, and adding a folder needs the desktop app. For more information, see [Local folder access](knowledge.md#knowledge-web-local-folders).

**To add a local folder in the desktop app**

1. In the message box, choose **Add context**.

1. Choose **Local folders**.

1. Choose **Manage folders**.

## Searching the web
<a name="web-search"></a>

When your question needs current or public information, Quick searches the web and cites the pages that it used as sources. You can keep a conversation off the web.

**To turn off web search for a conversation**

1. In the message box, choose **Add context**.

1. Turn off **Web search**.

If **Web search** isn't on the menu, web search is turned off for you. An administrator can turn it off for the whole account.

## Reviewing what Quick can use
<a name="all-data-and-apps"></a>

To see everything that Quick can draw on in a conversation, choose **Manage data sources and connections** in the chat header. The **All data and apps** panel lists the agent workspace (spaces and local folders), your skills, your connections, and your coding agents. From the panel, you can add spaces, local folders, skills, and connections. For more information, see [Teach agents with skills](working-with-skills.md) and [Work with integrations in AWS Quick](working-with-integrations.md).

## Asking about datasets
<a name="chatting-with-datasets"></a>

You can ask about a dataset in plain language. Quick writes a SQL query for your question, runs it against the dataset, and answers with the result. Name the dataset in your question, or attach the space that holds it. To create a dataset, see [Creating datasets](creating-data-sets.md).

Chat supports the following dataset types:
+ SPICE datasets
+ Direct Query datasets against Amazon Redshift, Amazon Athena, Amazon Aurora PostgreSQL, Amazon S3 Tables, Databricks, and Snowflake

Chat doesn't support Direct Query datasets against other data sources. For the size quotas of SPICE datasets, see [SPICE quotas for imported data](data-source-limits.md#spice-limits).

## Asking about topics
<a name="chatting-with-topics"></a>

A topic connects several datasets and describes how they relate. When you ask about a topic, Quick uses its relationships, metadata, and custom instructions to write one query across the datasets and return one answer. To point Quick at a topic, name it in your question.

For a legacy topic, Quick queries a single dataset in the topic, so it can't answer a question that spans datasets.

You can also open a topic and choose its chat icon. For more information about creating and configuring topics, see [Working with AWS Quick Sight Topics](topics.md).

## Checking how an answer was derived
<a name="chat-explanations"></a>

**Explain** is for answers built from structured data. It appears only when Quick queried a dataset or read a dashboard to answer you. To check the logic without re-creating it yourself, choose **Explain** in the actions for the answer. The **Explanation** panel summarizes how Quick reached the result. For answers from documents, spaces, knowledge bases, or the web, check the citations instead. For more information, see [Checking sources](checking-and-reusing-responses.md#review-source-citation).

A section appears only when it has something to show. The panel can show the following sections:
+ **Assumptions** – How Quick interpreted the words in your question, such as which column it used, and which filters it applied or left out.
+ **Sources** – The datasets or dashboards that Quick used.
+ **Calculations** – Each calculation that Quick performed, in plain language and as a formula.
+ **Limitations** – What the answer doesn't account for, such as a small sample.

When the answer came from a SQL query, you can see the query in the **Explanation** panel.

**To see the SQL query for an answer**

1. In the **Explanation** panel, choose **Sources**.

1. Choose the source.

1. Choose **SQL**.

If an assumption is wrong, correct it in your next message. Quick runs the query again and gives you a new answer with its own explanation.

### Example: correcting an assumption
<a name="chat-explanations-dashboards"></a>

Suppose that you ask for the average power output of each turbine in a wind turbine dataset. In the **Explanation** panel, **Assumptions** shows that Quick averaged the `power_output_kw` column for each `turbine_id`. **Limitations** notes that the readings weren't split by operational status, so a turbine that was idle shows a low average. You reply, "Only include readings where the turbine status shows it was operating." Quick runs the query again with that filter and returns the new averages.