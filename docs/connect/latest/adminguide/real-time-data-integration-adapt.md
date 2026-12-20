

# Customize the guide

The stack's views are customer-managed views. You edit them in the UI builder: standard components, such as the account's **Account phone** and **Billing city** fields, take a dynamic value, and the Customer information heading, the Recent cases rows, and the Contacts rows are template string components, which you change by editing their expressions. Common changes, and where each is made:


**Changes to the account and case guide**  

| To | Change | 
| --- | --- | 
| Rearrange the screen, or show a field the guide already reads but doesn't show, such as the account's owner or a recent case's owner (`Owner.Name`) | The view only, in the UI builder or with the Connect assistant. See [Build views with the UI builder](no-code-ui-builder.md) and [Use the Connect assistant in the UI builder](connect-assistant-ui-builder.md). | 
| Show another field or record, including fields of your custom objects | In your copy of the step module that shows the view, add an External Tool block before the view's **Show view** block that calls `getRecord` with the object's API name, the record ID, and a `fields` list, copy the values you need into flow attributes, and pass them to the view under a key of your own in the **Show view** block; then show them in your copy of the view. See [Example: add your own Salesforce operations](real-time-data-integration-salesforce.md). | 
| Write a Task, a custom object, or a custom field | Call the target's `createRecord` or `updateRecord` operation with the object's API name, such as `Task` or `Shipment__c`, and the fields to write; see [Example: add your own Salesforce operations](real-time-data-integration-salesforce.md). | 
| Add an operation the Salesforce target doesn't have | Add an OpenAPI or AWS Lambda target that describes it; see [Connect another system with an API](real-time-data-integration-rest.md). | 
| Add another system, such as orders | Add a target for it to the same gateway, and call it from your copy of the step module whose screen shows its data. | 
| Use other case statuses | Your org's Case Status picklist. The guide reads the API names of the first 10 statuses, in sort order, and Update case offers those 10. | 
| Show a different guide per queue or customer type | Your inbound flow: branch with a **Check contact attributes** block before the **Set event flow** block. | 

The guide's tool calls work within these limits:
+ Each call is synchronous, with an 8-second limit.
+ A result over 32 KB takes the block's error branch.
+ Each call replaces the previous call's result, so copy any value you need later into a flow attribute, or into a persisted flow attribute if another step needs it. Connect Customer stores a contact attribute on the contact record, so keep record IDs there and nothing else.

For time limits, asynchronous calls, and retries, see [Flow block in Connect Customer: External Tool](external-tool.md). For writes you add, use an operation that is safe to repeat, such as an upsert by external ID.

Make your changes on copies under your own names. The stack creates the guide's views, flows, and flow modules, and any 1.x update can change any of them; an update that changes one writes it from the template, which discards changes made to it in the Connect Customer admin website, in the UI builder, or with the Connect assistant.

The guide flow sets up the contact, runs the guide's steps, and shows the guide's error screen. Each step of the guide is a flow module that shows its own views, so to show your copy of a view, you copy the step module that shows it and name your copy in that step's template parameter.

When you set a step's parameter to your module, the guide flow runs your module for that step on every contact it takes. The steps and their parameters are in [Replace a step of the guide with your own module](#real-time-data-integration-steps).

**To copy the views you change**

1. Decide which views to copy. You copy each view you change.

   To change the account view, copy both `{{stack-name}}-view-main` and `{{stack-name}}-view-main-batched`. The guide shows the second one after **Create case**, and after **New customer** creates a first case. It also shows it after a **Save** in Edit customer or Edit contact, and when a contact arrives with only `contactEmail`.

   To change Edit customer or Edit contact, copy both it and its batched copy, `{{stack-name}}-view-edit-customer-batched` or `{{stack-name}}-view-edit-contact-batched`. The guide shows the batched copy from the account view of a contact that arrived with only `contactEmail`.

   A batched view reads the same data as its original, from other positions in the result. The table of the main view's and the batched view's paths, later in this section, lists them.

1. Expand *The view copy script*, later in this section, and copy the script.

1. For each view, run the view copy script at the prompt in your instance's Region. The script asks for the instance's Region, the instance alias, the stack's view, such as **connect-sf-real-time-view-main**, and a name for the copy. Then it creates the copy as a published view and prints its ARN.

**To create your copy of the step module**

1. In the Connect Customer admin website, create a flow module under your own name, for your copy of the step module that shows the view. The table in [Replace a step of the guide with your own module](#real-time-data-integration-steps) lists which step shows each view.

   Leave external invocation off. A module that shows views can't be a tool for an AI agent, and it works only in a flow that runs as a guide.

1. Give the module the step's input, output fields, and branches. They are the required string input `entry`, the string output fields `next` and `entry`, and the branches `Next` and `Error`.

1. Copy every block of the stack's step module, such as `{{stack-name}}-account-360-step-account-view`, into your module. For instructions, see [Copy and paste flows in Connect Customer](copy-paste-contact-flows.md).

1. In each **Show view** block of your module that shows a view you copied, choose your copy of the view.

1. Publish the module.

1. Create a version of the module.

1. Create an alias of the module.

**To use your copy in the guide**

1. Find your module's alias ARN, which is the module's ARN followed by a colon and the alias ID. To list the module's alias IDs, run the following command at the prompt in your instance's Region. Replace {{instance-id}} and {{module-id}} with your instance's ID and your module's ID.

   ```
   aws connect list-contact-flow-module-aliases --instance-id {{instance-id}} \
       --contact-flow-module-id {{module-id}} \
       --query "ContactFlowModuleAliasSummaryList[].[AliasName,AliasId]" --output text
   ```

1. Set the step's parameter, such as `AccountViewModuleArn`, to the alias ARN with a stack update. For more information, see [Change a stack parameter](real-time-data-integration-maintain.md#real-time-data-integration-change-parameter).

1. Make your changes to your copies of the views, in the UI builder or with the Connect assistant, as the following procedures describe. When you copied a view and its batched copy, make the matching change in both.

1. Test your changes with a test chat or a test call.

The Find the customer step, not the Account view step, shows the account view right after **New customer**, and the account view and edit forms after an edit that the agent started there. To show your copies of the account view and edit views there too, copy the Find the customer step module in the same way, and set `FindCustomerModuleArn`.

**Example: your own case view**

To show a case view of your own, for example with the case's owner on it, change the Case view step:

1. Copy `{{stack-name}}-view-case-view` with the view copy script, and add the field in your copy in the UI builder. If the case view's data doesn't hold the field yet, add it as in the table above.

1. Create a flow module of your own with the step's input, output fields, and branches, and copy every block of `{{stack-name}}-account-360-step-case-view` into it.

1. In your copy, open the **Show view** block that shows `{{stack-name}}-view-case-view` and choose your copy of the view. Leave the block that shows `{{stack-name}}-view-case-error` as it is, unless you copied that view too.

1. Publish the module.

1. Create a version of the module.

1. Create an alias of the module.

1. Set `CaseViewModuleArn` to the module's alias ARN with a stack update, as in the procedure to use your copy in the guide.

The guide then opens your case view wherever it opens a case: from the account view, from a search, and when the contact arrives with a case. Your copy keeps the step's working values in flow attributes and persisted flow attributes, as the stack's module does. The names of these attributes can change in any version. After an upgrade, copy the stack's Case view module again and repeat your change.

## The view copy script
<a name="real-time-data-integration-code-view-copy-script"></a>

```
(
  umask 077; D=$(mktemp -d); trap 'rm -rf "$D"' EXIT
  R=${AWS_REGION:-us-east-1}
  printf 'Region of your Connect Customer instance [%s]: ' "$R"; read -r REGION; REGION=${REGION:-$R}
  printf 'Instance alias: '; read -r ALIAS
  ID=$(aws connect list-instances --region "$REGION" --query "InstanceSummaryList[?InstanceAlias=='$ALIAS'].Id" --output text | grep -m 1 .)
  [ -n "$ID" ] || { echo "No instance named $ALIAS in $REGION; nothing was created."; exit 1; }
  printf "The stack's view to copy [connect-sf-real-time-view-main]: "; read -r VIEW; VIEW=${VIEW:-connect-sf-real-time-view-main}
  printf 'Name for your copy [%s-copy]: ' "$VIEW"; read -r NAME; NAME=${NAME:-$VIEW-copy}
  VID=$(aws connect list-views --region "$REGION" --instance-id "$ID" --type CUSTOMER_MANAGED \
    --query "ViewsSummaryList[?Name=='$VIEW'].Id" --output text | grep -m 1 .)
  [ -n "$VID" ] || { echo "No view named $VIEW in $ALIAS; nothing was created."; exit 1; }
  aws connect describe-view --region "$REGION" --instance-id "$ID" --view-id "$VID" \
    --query 'View.Content.{Template: Template, Actions: Actions}' --output json > "$D/content.json" || exit 1
  aws connect create-view --region "$REGION" --instance-id "$ID" --name "$NAME" --status PUBLISHED \
    --content "file://$D/content.json" --query View.Arn --output text
)
```

Your copy of a step module still calls the stack's other flow modules by their `v1` aliases, so a stack update can change what your copy does, and deleting the stack breaks it. To keep behavior of your own, call modules you build, as in [Extend the guide with flow modules](real-time-data-integration-modules.md).

Each view reads the data that its step module's **Show view** block passes to it, under short keys. A dynamic field in the UI builder refers to a value by its path under the key. In the stack's account view, Customer information is a loop over `$.R.compositeResponse[0].body.records`, and each field inside it uses a path relative to the record, such as `/.Phone`. The following table lists the keys of the main view, `{{stack-name}}-view-main`.

The guide shows the same account view from a second view, `{{stack-name}}-view-main-batched`. It shows it after **Create case**, after **New customer** creates a first case, and after a **Save** in Edit customer or Edit contact. It also shows it when a contact arrives with only `contactEmail`. The batched view has the same keys. Its `R` is the Composite response of the write, or of Read the account by email, so the same data sits at other positions:


**Paths of the main view and the batched view**  

| Data | Main view (`view-main`) | Batched view (`view-main-batched`) | 
| --- | --- | --- | 
| The account, its cases and contacts | `$.R.compositeResponse[0]` | `$.R.compositeResponse[2]` | 
| The named case | `[1]` | `[3]` | 
| The org's case statuses | `[2]` | None | 
| The account's case counts | `[3]` | `[4]` | 
| The found Salesforce Contact | `[4]` | `[5]` | 
| The write and its read-back | None | `[0]`, `[1]` | 

On an arrival with only `contactEmail`, Read the account by email fills the batched view's positions in the same way, with three differences. Position `[0]` holds the accounts the email matched, and `[1]` the org's case statuses. Position `[3]` holds the check of the account's ID, in place of the named case.

A dynamic field copied unchanged from the main view shows the wrong data.

The main view's keys:


**Data keys of the main view**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `R` | The Read the account module's result, in `compositeResponse`:<br />+ `[0]`, the account with up to six of its other cases and its six newest contacts other than the Salesforce Contact the guide found. Open cases come first, and then the newest.<br />+ `[1]`, the case in `foundCase`, which the module reads from the contact's persisted flow attributes, or its contact attributes.<br />+ `[2]`, the org's first 10 case statuses by sort order.<br />+ `[3]`, the account's open and closed case counts.<br />+ `[4]`, the Salesforce Contact the guide found, with its `Id`, `Name`, `FirstName`, `LastName`, `Email`, `Phone`, and `LastModifiedDate`, or no record when there is none. | `$.R.compositeResponse[0].body.records[0].Name`, the account's name | 
| `U` | Fixed values that the stack's guide sets on the account view: `Case` and `Kind` are `none`, `Status` and `Number` are empty, and `Comment` is `no`. The result of an Update case **Save** is in the case view's `U`. | `$.U.Kind`, which is `none` | 
| `NC` | The number of the case the agent just created, or `-` | `$.NC` | 
| `N` | The search note to show (`Note` and `Text`), and whether the search card opens expanded (`SO`) or collapsed (`SC`) | `$.N.Note`, such as `nocase` | 
| `FV` | Where the account came from: `contact` for the contact's attributes, otherwise a search | `$.FV` | 
| `SW` | How the account was found, for the banner: `From`, the number of matches `N`, the search `By`, the value `V`, and the matched contact's ID `C` | `$.SW.By`, such as `CaseNumber` | 
| `IC` | The status icons, as images | `$.IC.positive` | 
| `CL` | The account view's email lookup, for the **Contact:** row and **Add a contact**: its result `S` (`found`, `shared`, `none`, `refused`, `failed`, or `-` for no lookup; a later version may add values), the email looked up `V`, and whether **Add a contact** shows open (`O`) or collapsed (`C`) | `$.CL.S`, such as `none` | 

The case view's keys:


**Data keys of the case view**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `R` | The Read a case module's result, in `records`: the case's fields, its contact's name, email, and phone, its account's details, and its four newest comments, four newest emails, and six newest files, one more of each than the case view shows, so that it can show **(3\+)** or **(5\+)**; a trimmed read has no description and none of these lists | `$.R.records[0].CaseNumber` | 
| `T` | Whether the read was trimmed (`Trimmed`) or full (`Full`), and whether Update case is offered (`CanUpdate`) | `$.T.CanUpdate` | 
| `U` | The result of the last Save: `Nothing`, `Refused`, `Kind`, `Status`, `Number`, and `Comment` | `$.U.Status` | 
| `W` | `Result`, which the stack's guide sets to `none` | `$.W.Result` | 
| `V` | Why this case is shown (`Why`), such as `contact` or `search` | `$.V.Why` | 
| `S` | The org's case statuses for the status list, `V0` to `V9`, and which of them to show, `Show1` to `Show10` | `$.S.V0` | 

The find views, **Customer not found** and its version with **New customer**, read these keys:


**Data keys of the find views**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `N` | The note to show (`Note`), the contact's ID (`Contact`), the account already shown (`Open`), and whether the search and customer cards show (`FC`). `FC` is `true` on every find view except the one with **We couldn't look up this contact's record**, after your own Find the record module fails, where it is `false` and the cards are hidden | `$.N.Note` | 
| `CC` | The contact's channel, from the `customerChannel` attribute | `$.CC` | 
| `CN` | The caller's number, from the `customerPhone` attribute | `$.CN` | 
| `NV` | On the find view with **New customer**, after a failed create: the values the agent entered in the form, which fill it again | `$.NV.ncname` | 
| `NR` | On the same view: the Create a customer module's result, with Salesforce's error | `$.NR.compositeResponse[0].body[0].errorCode` | 

The possible matches view reads these keys:


**Data keys of the possible matches view**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `M` | The matches, in `records`, or in `searchRecords` for a name, phone, or email search: the Find the customer module's result, or the guide's read of the accounts the Find the record module returned | `$.M.records` | 
| `Q` | The value the agent searched for | `$.Q` | 
| `RV` | `yes` when the stack uses your own Find the record module, otherwise `no` | `$.RV` | 

The All cases view reads these keys:


**Data keys of the All cases view**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `R` | The List cases module's result, in `compositeResponse`: `[0]` a page of up to ten cases, open cases first and then the newest; `[1]` the account's open and closed case counts | `$.R.compositeResponse[0].body.records[0].CaseNumber` | 
| `LO` | The number of cases before this page, from the step's `listOffset` flow attribute | `$.LO` | 
| `IC` | The status icons, as images | `$.IC.positive` | 

The All contacts view reads these keys:


**Data keys of the All contacts view**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `R` | The List the account's contacts module's result, in `compositeResponse`: `[0]` a page of up to ten of the account's Salesforce Contacts, newest first, with the account's name; `[1]` the account's number of Contacts | `$.R.compositeResponse[0].body.records[0].Name` | 
| `LO` | The number of Contacts before this page, from the step's `contactsOffset` attribute | `$.LO` | 
| `FC` | The ID of the Salesforce Contact the guide found, from `matchedContactId`, or `-` | `$.FC` | 

The edit views are **Edit customer**, **Edit contact**, and the kept view, which shows a refused save again with the values the agent entered. They read these keys:


**Data keys of the edit views**  

| Key | What it holds | Example path | 
| --- | --- | --- | 
| `R` | In **Edit customer** and **Edit contact**: the Read the account module's result, as in the main view. **Edit customer**'s boxes read the account with paths relative to the record, such as `/.Name` and `/.LastModifiedDate` | `$.R.compositeResponse[0].body.records[0].Contacts.records[0].LastName` | 
| `S` | In **Edit contact**: which contact the screen edits, `Show0` to `Show4` for a **Contacts** row from step `[0]`, or `Show5` for the Salesforce Contact the guide found, from step `[4]`. In the kept view: whether it edits the account (`A`) or a contact (`C`) | `$.S.Show0` | 
| `NR` | In the kept view: the Update a record module's result, with its `reason` or Salesforce's message | `$.NR.compositeResponse[0].body[0].message` | 
| `K` | In the kept view: the values the agent entered, `Name`, `Phone`, `BillingCity`, `FirstName`, `LastName`, and `Email`, with the record's ID (`Id`), its name when the screen opened (`RecName`), and its last modified date as read (`At`) | `$.K.LastName` | 

## Edit a view in the UI builder
<a name="real-time-data-integration-views-builder"></a>

1. Log in to the Connect Customer admin website with an account that has the **Channels and flows - Views** permission.

1. Choose **UI Management**, **Views**, and open your copy of the view, for example **connect-sf-real-time-view-main-copy**.

1. Change the layout on the canvas. To show a value from your system, select a component, and on the **Properties** tab choose the dynamic icon (the lightning bolt) to fill it at runtime. See [Build views with the UI builder](no-code-ui-builder.md).

1. Choose **Save**, and then **Publish**. Only published versions appear in the **Show view** block. The stack's step modules name each view without a version, so they show the latest published version. If your copy of a step module names a view version, choose the new version in its **Show view** block, publish the module, and point its alias at a new version.

1. Check the view with a test chat or a test call; see [Test the guide with the inbound flow](real-time-data-integration-start.md#real-time-data-integration-test-chat).

## Edit a view with the Connect assistant
<a name="real-time-data-integration-views-assistant"></a>

You need the **Channels and flows - Views** and **AI agent designer - AI agents** permissions, and the Connect assistant enabled on your instance. See [Use the Connect assistant in the UI builder](connect-assistant-ui-builder.md).

1. Open the view in the UI builder, as in the previous procedure.

1. Choose **Connect Assistant** in the toolbar.

1. Describe the change, for example **Show each open case's priority on its card**.

1. Review the change on the canvas, and check that each dynamic field refers to a key that the step module's **Show view** block passes, from the data key tables in [Customize the guide](real-time-data-integration-adapt.md).

1. Choose **Save**, and then **Publish**, and test the view.

## Replace a step of the guide with your own module
<a name="real-time-data-integration-steps"></a>

The guide flow, `{{stack-name}}-account-360-guide`, runs the guide as four steps. Each step is a flow module that the stack creates in its nested stack `GuideModules`, and each one shows its own views and handles what the agent does on them. The guide flow shows no view of its own except the guide's error screen. When a step ends, it names the step to run next, and the guide flow runs it.


**The guide's steps**  

| Step and its `next` value | Module and parameter | What it does | Views it shows, each `{{stack-name}}-view-` and the name below | 
| --- | --- | --- | --- | 
| Arrival, `Arrival` | `step-arrival`, `ArrivalModuleArn` | Runs when the contact arrives and after the error screen's **Try again**. Calls Find the record, or your module in `FindRecordModuleArn`. When several accounts match, it shows **Which record is this?**, and Name the matches, or your module in `MatchNamesModuleArn`, reads the names on it. | `matches` | 
| Account view, `Account` | `step-account-view`, `AccountViewModuleArn` | Reads and shows the account in the contact's `accountId` attribute, with **Refresh**, **Create case**, **Add a contact**, **Edit customer**, **Edit contact**, **Select**, **See all cases**, and **See all contacts**. | `main`, `main-batched`, `case-created`, `case-failed`, `case-retry`, `cases`, `contacts`, `edit-customer`, `edit-contact`, `edit-customer-batched`, `edit-contact-batched`, `edit-kept` | 
| Case view, `Case` | `step-case-view`, `CaseViewModuleArn` | Reads the org's case statuses and the case in the contact's `caseId` attribute, and shows the case view, with **Update case**. | `case-view`, `case-error` | 
| Find the customer, `FindCustomer` | `step-find-customer`, `FindCustomerModuleArn` | Shows the find screen and runs its searches, shows possible matches and the not-found screen, creates a customer with **New customer** and shows the account view right after it, and opens the record the agent picks. | `find`, `find-new`, `matches`, `main`, `main-batched`, `case-retry`, `edit-customer`, `edit-contact` | 

Each module's name is `{{stack-name}}-account-360-` followed by the name in the table. To change what one step shows or does, copy its module and change your copy. Then set the step's parameter to your copy's alias ARN with a stack update. The procedures to create your copy of the step module and use it in the guide show how. The stack's guide flow then runs your module for that step, and stack updates keep the guide flow and the other steps current. Leave a parameter empty to use the stack's own module. Stack updates never change your module. Only the stack's own Arrival uses `FindRecordModuleArn` and `MatchNamesModuleArn`, so with your own Arrival module they have no effect. The stack's Arrival module holds the Find the record and Name the matches modules it calls. It also holds whether the Account view step is the stack's own. A copy of Arrival keeps what those three were when you copied it. A copy made for the stack's own Account view step sends entry values that only that step handles. So copy Arrival again after you change `FindRecordModuleArn`, `MatchNamesModuleArn`, or `AccountViewModuleArn`.

Your step module must meet these requirements:

Module  
Publish your module, with a version and an alias, in the instance that `InstanceArn` names, and set the parameter to the alias ARN: `arn:aws:connect:{{region}}:{{account}}:instance/{{instance-id}}/flow-module/{{module-id}}:{{alias-id}}`. Leave external invocation off: a module that shows views can't be a tool for an AI agent, and it works only in a flow that runs as a guide.

Input  
Your module takes one required string, `entry`. The guide passes the step's own value, or other values of its own. Each step's own value is as follows:  
+ `arrival` for Arrival
+ `show` for Account view
+ `open` for Case view
+ `search` for Find the customer
Treat an empty value, and any value your module doesn't know, as the step's own value.

Branches  
Your module has the branches `Next` and `Error`. The guide goes on from `Next`; any other ending shows the guide's error screen. When the stack creates or updates the guide flow, Connect Customer checks the flow's **Invoke flow module** block against your module, so the update fails if your module has no input `entry`.

Output fields  
Your module sets two string output fields on `Next`: `next`, the step the guide runs next (`Arrival`, `Account`, `Case`, `FindCustomer`, or `End`, which ends the guide); and `entry`, the value the guide passes to that step. Leave `entry` empty to start that step at its own value.

Contact attributes  
Your module runs on the guide's contact and can read its attributes, among them `accountId`, `caseId`, and `contactEmail` from [How the guide finds the record](real-time-data-integration-start.md#real-time-data-integration-find-record). Before Arrival runs, the guide copies the contact's arriving `caseId` to `arrivalCaseId` and sets `caseId` to `-`, so a module of your own for Arrival reads the arriving case from `arrivalCaseId`. Before your module ends with `next` `Account`, `accountId` must hold the account to show; before `Case`, `caseId` must hold the case and `accountId` its account. These are the only contact attributes the guide writes: `accountId` and `caseId` on the customer's contact, and `accountId`, `caseId`, `arrivalCaseId`, and `newCaseId` on the guide's own contact. `newCaseId` holds `pending` from when the agent submits a case until the create returns, then the new case's ID; it stays `pending` if the create fails, and holds only the last case created.

Persisted flow attributes  
The steps keep the rest of the guide's state in flow attributes, which stay inside one module run, and in persisted flow attributes, which every module on the contact shares. If your module calls one of the stack's data modules, set these persisted flow attributes first: in a **Set contact attributes** block, set attributes on **Flow** and choose the namespace **Persisted flow attributes** ([Set contact attributes](set-contact-attributes.md)):  
+ `pickedId`: the record ID that Identify a record checks
+ `resolvedAccount1` to `resolvedAccount5`: the Account IDs that Name the matches reads
+ `newCaseId`: the case that Read a created case reads
+ `matchedContactId`: the Salesforce Contact that Read the account, Update a record, Create a case, and Create a case with details read by its ID, and that the two case creates tie a case to, or `-` for none. The guide sets it to the Salesforce Contact it holds, including one that the account view's email lookup found. It holds `-` when Read the account finds none on the account.
+ `foundCase`: the case number that Read the account, Update a record, and the two case creates read, or `-` for none
+ `caseOrigin`: the case Origin that Create a case sets
Read the account, Update a record, Create a case, and Create a case with details read the persisted flow attribute first, and the contact attribute of the same name when the persisted one is empty, missing, or can't be read, so your flows that set these as contact attributes keep working.

Errors  
When your module ends on `Error`, sets a `next` value that isn't in the list, or fails, the guide shows its error screen, `{{stack-name}}-view-error`. Its **Try again** runs Arrival again. A module runs without end if it names itself as the next step, or names a step that names it back, every time without showing a view. End each path on a view, on `End`, or on `Error`.

Through 1.x, this contract stays the same. It covers the input `entry`, the branches `Next` and `Error`, and the output fields `next` and `entry` and their values. It also covers the attributes `accountId`, `caseId`, `contactEmail`, and `arrivalCaseId`, and the names of the persisted flow attributes the data modules read. A copy of a stack's step module also reads other flow attributes and persisted flow attributes and passes other `entry` values between the stack's steps. Those can change in any version. So after an upgrade, copy the stack's step module again and repeat your changes. The guide flow starts some of those persisted flow attributes, such as `contactLookup`, `acOpen`, and `acShut`, which the Account view step reads. So also update a copy of the guide flow from the upgraded flow. For more information, see [Upgrade the template](real-time-data-integration-update.md).

In two places the guide passes a step a value of its own, so a module of your own that treats it as the step's own value behaves differently from the stack's module:
+ Arrival: the guide also runs Arrival after the **Try again** on **Customer not found** and when the arrival's case can't be read, each with a value of its own. A module that treats those values as `arrival` runs its lookup again there instead of showing **Customer not found**.
+ Find the customer: where the guide passes a value of its own, a module that treats it as `search` shows its find screen there instead.

The account view right after **New customer**, and the account view after an edit that the agent started there, are part of Find the customer, so `AccountViewModuleArn` doesn't change them.

**The names on Which record is this?**

When several accounts match, Arrival reads their names with the stack's Name the matches module. To read them another way, for example from another system, build a module with this contract and set `MatchNamesModuleArn` to its alias ARN:

1. It takes no input. It reads the account IDs from the contact's persisted flow attributes `resolvedAccount1` to `resolvedAccount5`, which Arrival sets; the slots after the last match repeat `resolvedAccount1`. To test your module from a flow of your own, set them in a **Set contact attributes** block, on **Flow**, in the **Persisted flow attributes** namespace.

1. It ends on a branch named `Results`, with the output fields `records`, a list of up to five objects, each with `Id`, `Name`, and `AccountNumber`, in the order to show them, and `totalSize`, a number: how many rows `records` holds.

1. A `totalSize` of 0, or any other branch, shows **Customer not found**.