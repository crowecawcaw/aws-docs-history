

# Checking and reusing responses in AWS Quick

When AWS Quick answers, it shows the sources behind each claim and the steps it took to reach the answer. Use them to decide whether to trust an answer before you act on it. When the answer is right, you can copy it, react to it, or keep the files that Quick made for you.

## Checking sources
<a name="review-source-citation"></a>

Quick cites its sources in the response. A citation pill follows each claim and shows the title of its source, such as a webpage, a file, or a document in a space. When more than one source supports a claim, the pill adds a count, for example **\+1** for two sources. Each pill has a preview with the passage that Quick used and where it came from, for example the URL of a webpage. If the pill holds more than one source, the arrows in the preview move between them. To open the source itself, choose the pill.

To see every source at once, choose **Sources** on the response. The **Sources** panel groups the sources by type, such as webpages, files, and knowledge bases. Use the panel to check the response against the original material, or to read further. Citations show where information came from. For an answer built from a dataset or a dashboard, you can also see how Quick calculated the result. For more information, see [Checking how an answer was derived](working-with-your-data.md#chat-explanations).

When your memories shaped a response, the **Sources** panel lists those memories too. If a memory helped, choose **Boost**. If it didn't, choose **Remove**. For more information about memories, see [How memories work](knowledge-graph.md#chat-memory).

## Seeing the steps Quick took
<a name="response-events"></a>

Each response shows how many steps Quick took, such as **13 steps**. The steps show its reasoning, followed by groups of actions such as searching the web, reading files, and building a document.

**To see the steps for a response**

1. On the response, choose the step count.

1. To list each action in a group, choose **Toggle tool details**.

The steps depend on your request. A question about a file you uploaded shows different steps than a request that searches the web.

## Working with files Quick creates
<a name="artifact-panel"></a>

When Quick creates a file for you, such as a Word document, a spreadsheet, or a presentation, it links the file in the response. It also opens the file in the **Session tabs** panel, so you can review the file while you keep chatting. Each file gets its own tab, and you can keep several open and switch between them. If you close the panel, choose **Open {{file name}} in session tabs** in the response, or choose **Session tabs** in the conversation.

On the tab, you can keep or share the file:
+ To save a copy to your computer, choose **Download file**.
+ To share the file with others, choose **Share file**. This option appears only if you have permission to share, and not in [incognito conversations](managing-your-conversations.md#incognito-mode).
+ To add the file to a space so that you and your team can use it later, on the **Tab actions** menu, choose **Add to space**.

You can point Quick at the part of a file that you want to change.

**To change part of a file**

1. Choose **Enable selection mode**.

1. Select the parts that you want to change, such as text, images, or tables.

Quick adds your selection as context for your next message, so the message only needs to describe the change. For more information about the files Quick creates and how to edit them, see [Create documents and business visuals](document-and-visual-creation.md).

## Copying and reacting to a response
<a name="copy-responses"></a>

To use an answer somewhere else, choose **Copy** on the response. Quick copies the response as text, with its formatting kept as Markdown. You can also enter **/copy** in the message box to copy the most recent response.

You can react to a response with an emoji.

**To react to a response**

1. On the response, choose **Add reaction**.

1. Choose an emoji.

If you ask your administrator or a support team for help with a response, choose **Copy conversation details** first. Quick copies the conversation and response identifiers so that your administrator or support team can find the conversation.