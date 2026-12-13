

# Build a production-ready Resolutions intake with Agentic CX Designer

 This guide provides one example of how to build a voice or chat experience that collects customer information, creates one Resolutions Case, starts the Case Work plan, and optionally shows progress in a companion web application. 

 This guide assumes no prior knowledge of Agentic CX Designer. It covers the complete implementation path from the published Work plan through authentication, deployment, testing, and operations. 

 For the product concepts and console procedures that stay current independently of Resolutions, see the following public documentation. 
+  [Agentic CX Designer](acxd.md) 
+  [Create data requests](acxd-data-requests.md) 
+  [Builds and deployments](acxd-builds-deployments.md) 
+  [Testing your application](acxd-testing.md) 
+  [Use the Live Sync agent node](acxd-live-sync.md) 
+  [Add the communications widget to a website](add-chat-to-website.md) 

**Note**  
 This integration pattern is industry-neutral. You can use it for airline reservations, retail returns, healthcare administration, financial servicing, field service, insurance, and other multi-step processes. The detailed schemas, prompts, and code below use a personal auto claim submission only as a concrete example. For an airline reservation workflow, you would replace fields such as policy number, loss details, and vehicle information with booking reference, passenger, itinerary, disruption, and requested resolution fields. The architecture, identity controls, Case creation pattern, Work plan start, security boundary, and production-readiness practices remain the same. 

## What you will build
<a name="resolutions-agentic-cx-what-you-will-build"></a>

 The minimum production design has five parts. 

```
Customer voice or chat contact
        |
        v
Amazon Connect entry flow
  - establishes trusted identity
  - finds or creates a Customer Profile
  - stores trusted contact attributes
        |
        v
Agentic CX Designer application
  - asks and confirms intake questions
  - calls one Data request
        |
        v
Amazon Connect flow module
  - prevents duplicate submission
  - creates and links the Resolutions Case
  - starts the Case Work plan
  - returns the Case reference
        |
        v
Resolutions Work plan
  - owns Tasks, email, application calls, waits,
    decisions, exceptions, and Case updates
```

 A companion web application is optional. If you add one, the Connect Customer communications widget owns the WebRTC contact. Live Sync attaches the page to the authenticated active Contact ID and displays confirmed fields and Case progress. 

## Example channel and identity choices
<a name="resolutions-agentic-cx-example-channel-and-identity-choices"></a>

 One early design choice is how the contact starts and how the experience establishes customer identity. The following table shows several example approaches. 


| Channel | Contact creation | Recommended identity source | Important control | 
| --- | --- | --- | --- | 
| PSTN voice | Connect Customer phone number and inbound flow | Verified IVR answers, a prior authenticated interaction, or an agent-assisted profile match | Don't treat caller ID as proof of identity | 
| Web voice | Connect Customer communications widget | Your website sign-in plus a server-issued widget JWT | Bind the signed-in subject to immutable contact attributes | 
| Web chat | Connect Customer communications widget | Your website sign-in plus a server-issued widget JWT | Don't accept identity attributes supplied only by browser JavaScript | 
| Anonymous web contact | Connect Customer communications widget | Limited anonymous Customer Profile or no sensitive profile lookup | Don't expose Case details or sensitive history | 

 For an authenticated web experience, use two separate security controls. 

1.  Use your identity provider to authenticate the user to your website and backend APIs. OAuth 2.0 authorization code flow with PKCE is appropriate for a browser application. 

1.  Enable communications widget security. Generate the widget JWT on your server with the widget security key. Put the stable signed-in subject in an immutable contact attribute such as `authenticatedSubject`. 

 Do not place the widget security key, Live Sync API key, deployment key, OAuth client secret, or AWS credentials in browser source. 

## Before you begin
<a name="resolutions-agentic-cx-before-you-begin"></a>

 A typical implementation begins with the following prerequisites. 
+  [Set up your instance for Resolutions](resolutions-prerequisites.md). 
+  [Create and publish a Work plan](resolutions-create-work-plan.md). 
+  Confirm that the published version has an active Case template. 
+  Record the generated Case field IDs and their logical names. 
+  Configure Customer Profiles and Cases on the same instance and in the same AWS Region. 
+  Decide which intake values the customer can provide. 
+  Decide which values must come from trusted contact context. 
+  Identify the queue and fallback flow that will receive failed or ambiguous contacts. 
+  Enable flow logging in a nonproduction environment. 

 One useful way to keep the implementation consistent is to create a resource inventory. 


| Resource | Record | 
| --- | --- | 
| Connect instance | Instance ID and Region | 
| Resolutions Work plan | Work plan ID and published version | 
| Case template | Active template ID from the published version | 
| Case fields | Logical name, field ID, type, allowed values, and sensitivity | 
| Agentic CX Designer application | Workspace, application ID, build, alias, and deployment key | 
| Flow module | Module ID and published version | 
| Entry flow | Flow ID and alias if used | 
| Customer Profile | Domain and matching strategy | 
| Queues | Normal processing and fallback queues | 
| Web application, if used | Origin, identity provider, API, widget, and Live Sync configuration | 

**Important**  
 Don't ask the model to provide the Customer Profile ARN, Contact ID, Case template ID, queue ID, Work plan ID, or other trusted identifiers. Read them from the contact or fixed flow configuration. 

## Example 1: Design the intake and Case contract
<a name="resolutions-agentic-cx-example-1-design-the-intake-and-case-contract"></a>

 One way to keep the prompt, Data request schema, flow module, Case template, and companion page aligned is to start with a field mapping. 

 The following field mapping and the later code samples use a personal auto claim submission as the worked example. They demonstrate the implementation mechanics and don't limit Resolutions or Agentic CX Designer to policy or claims use cases. Replace the example fields with the business objects and outcomes for your process. 


| Logical field | Data request path | Case field | Required at submission | Validation | 
| --- | --- | --- | --- | --- | 
| Policy number | policyNumber | Generated policy number field | Yes | Confirm character by character | 
| Customer name | caller.customerFullName | Generated customer name field | Yes | Confirm spelling | 
| Loss date | loss.lossDate | Generated loss date field | Yes | Normalize to YYYY-MM-DD | 
| Loss description | loss.incidentDescription | Generated incident field | Yes | Use the customer's words | 
| Vehicle | vehicle.vehicleYearMakeModel | Generated vehicle field | Yes | Keep as factual text | 
| Attestation | callerAttestation | Generated attestation field | Yes | Require explicit confirmation | 
| Customer Profile ARN | Contact attribute customerProfileArn | System field customer\_id | Yes | Never accept from the model | 

 The following are example contract design considerations. 
+  Collect the minimum information needed to create the Case and start the Work plan. 
+  Let the Work plan collect information that can arrive later through Tasks, email, or application calls. 
+  Use enumerated values when downstream routing depends on the answer. 
+  Use a neutral value such as `Not provided` for optional schema properties that the tool contract requires. 
+  Don't put secrets, access tokens, payment card data, authentication answers, or unnecessary sensitive data in the model prompt. 
+  Treat model output as untrusted input. Validate formats and allowed values before they affect routing or external systems. 
+  Keep identity, authorization, template selection, and queue selection outside the model-controlled schema. 

## Example 2: Create the application and Data request schema
<a name="resolutions-agentic-cx-example-2-create-the-application-and-data-request-schema"></a>

 Here is one example sequence for creating the application and its integration contract. 

1.  Open Agentic CX Designer from the Connect Customer admin website. 

1.  Create or open a workspace for the experience. 

1.  Create an application for the intended channel. 

1.  Add the start and conversational agent nodes. 

1.  Select the model and configure the supported language and voice settings. 

1.  Add a Data request for the Resolutions submission. 

1.  Give the request a business-specific name such as `CreatePersonalAutoClaim`. 

1.  Select the published Case flow module as the implementation. 

1.  Add the input and result schemas. 

1.  Connect the nodes and validate the application graph. 

 Separate applications or aliases can help when two experiences have different security rules, prompts, tools, or release schedules. 

 In this example, the application has a Data request whose implementation is a published Connect Customer flow module. 

 The Data request input schema is the contract that the model must satisfy. Keep no more than 10 top-level properties. Group related values into nested objects when the intake has more fields. 

 The following example supports an auto claim intake. 

```json
{
  "input": {
    "schema": {
      "type": "object",
      "properties": {
        "policyNumber": {
          "type": "string",
          "description": "Auto policy number confirmed by the caller"
        },
        "caller": {
          "type": "object",
          "properties": {
            "customerFullName": {
              "type": "string"
            },
            "customerPhone": {
              "type": "string",
              "description": "Callback number or Not provided"
            },
            "preferredContactMethod": {
              "type": "string",
              "enum": ["Email", "Phone"]
            }
          },
          "required": ["customerFullName"]
        },
        "loss": {
          "type": "object",
          "properties": {
            "lossDate": {
              "type": "string",
              "description": "Date in YYYY-MM-DD format"
            },
            "lossLocation": {
              "type": "string"
            },
            "incidentDescription": {
              "type": "string"
            }
          },
          "required": ["lossDate", "lossLocation", "incidentDescription"]
        },
        "vehicle": {
          "type": "object",
          "properties": {
            "vehicleYearMakeModel": {
              "type": "string"
            },
            "vehicleDrivableStatus": {
              "type": "string",
              "enum": ["Yes", "No"]
            },
            "damageSummary": {
              "type": "string"
            }
          },
          "required": [
            "vehicleYearMakeModel",
            "vehicleDrivableStatus",
            "damageSummary"
          ]
        },
        "callerAttestation": {
          "type": "string",
          "enum": ["Yes"]
        }
      },
      "required": [
        "policyNumber",
        "caller",
        "loss",
        "vehicle",
        "callerAttestation"
      ]
    }
  },
  "resultData": {
    "schema": {
      "type": "object",
      "properties": {
        "case_id": {
          "type": "string",
          "description": "Amazon Connect Case ID"
        },
        "reference_number": {
          "type": "string",
          "description": "Customer-facing Case reference"
        },
        "status": {
          "type": "string"
        }
      },
      "required": ["case_id", "reference_number"]
    }
  }
}
```

## Example 3: Create an idempotent Case flow module
<a name="resolutions-agentic-cx-example-3-create-an-idempotent-case-flow-module"></a>

 Here is an example flow module sequence. 

1.  Check the current contact for a request-specific Case ID attribute. 

1.  If the attribute exists, use **Get case** and return the existing Case. 

1.  If the attribute doesn't exist, use **Create case** with the active Case template from the published Work plan version. 

1.  Map `$.Modules.Input` values to the generated Case field IDs. 

1.  Set `customer_id` from `$.Attributes.customerProfileArn`. 

1.  Link the current contact to the new Case. 

1.  Store `$.Case.case_id` as a request-specific contact attribute immediately after creation. 

1.  Use **Start case Work plan** with `$.Case.case_id`. 

1.  Use **Get case** to load `reference_number`, `status`, and any other result fields. 

1.  End the module and return `$.Case`. 

 For example, each request type can have its own idempotency attribute, such as `claimCaseId`, `medicationCaseId`, or `financialAssistanceCaseId`. This lets one contact create several distinct Cases without creating the same request twice. 

 The core flow content follows this pattern. 

```json
{
  "Identifier": "create-case",
  "Type": "CreateCase",
  "Parameters": {
    "CaseTemplateId": "{{published-work-plan-case-template-id}}",
    "CaseRequestFields": {
      "customer_id": "$.Attributes.customerProfileArn",
      "title": "Personal auto claim",
      "{{policy-number-field-id}}": "$.Modules.Input.policyNumber",
      "{{customer-name-field-id}}": "$.Modules.Input.caller.customerFullName",
      "{{loss-date-field-id}}": "$.Modules.Input.loss.lossDate",
      "{{incident-field-id}}": "$.Modules.Input.loss.incidentDescription",
      "{{vehicle-field-id}}": "$.Modules.Input.vehicle.vehicleYearMakeModel",
      "{{attestation-field-id}}": "$.Modules.Input.callerAttestation"
    },
    "LinkContactToCase": "true"
  }
}
```

 After Case creation, store the identifier before starting other work. 

```json
{
  "Identifier": "store-case-id",
  "Type": "UpdateContactAttributes",
  "Parameters": {
    "Attributes": {
      "claimCaseId": "$.Case.case_id",
      "case_id": "$.Case.case_id"
    }
  }
}
```

 In this example, the module starts the Work plan with the Case ID. 

```json
{
  "Identifier": "start-work-plan",
  "Type": "StartCaseWorkPlan",
  "Parameters": {
    "CaseId": "$.Case.case_id"
  }
}
```

 The example then uses **Get case** because **Create case** populates `case_id` but doesn't provide the customer-facing `reference_number`. 

 Together, these blocks illustrate the core Case creation and Work plan start sequence. 

### Handle module errors deliberately
<a name="resolutions-agentic-cx-handle-module-errors-deliberately"></a>

 Error handling can distinguish successful idempotent results from failures that need assistance or operational review. 


| Failure | Recommended behavior | 
| --- | --- | 
| Existing Case found | Return it without creating another Case | 
| Existing Case ID is stale and no Case is found | Create a replacement only when your business policy permits it | 
| Case creation fails | Return the module error and route the contact to assistance | 
| Contact cannot be linked | Treat the submission as incomplete unless your process explicitly permits an unlinked Case | 
| Work plan already running | Return the Case as a successful idempotent result | 
| Work plan is invalid | Return an error and alert operations | 
| Result lookup fails | Keep the Case ID internally and route the customer to assistance rather than reading the UUID as a reference | 

 If duplicate creation across separate contacts would be harmful, consider storing a business idempotency key on the Case. A contact attribute prevents retries within one contact, but it doesn't prevent the same request from being submitted again in a later contact. 

## Example 4: Configure Customer Profile resolution in the entry flow
<a name="resolutions-agentic-cx-example-4-configure-customer-profile-resolution-in-the-entry-flow"></a>

 Before the entry flow starts the Agentic CX Designer application, configure it to do the following. 

1.  Establish the channel identity. 

1.  Search for a Customer Profile with a verified identifier. 

1.  Associate a single unambiguous profile with the contact. 

1.  Create a limited profile when no match exists and your business policy permits creation. 

1.  Route multiple matches to a person or a separate verification flow. 

1.  Store the Customer Profile ARN in `customerProfileArn`. 

1.  Store the current Contact ID in `sourceContactId` when another component needs it. 

1.  Play a short voice welcome before Agentic CX Designer initialization. 

1.  Start the Agentic CX Designer application. 

 For conversation isolation, one approach is to use the current Contact ID for an Agentic CX conversation identifier such as `nlx_userId`. 

```
nlx_userId = $.ContactId
```

 The Customer Profile ARN is typically not a good conversation identifier because the profile persists across contacts and can cause later calls to reuse earlier conversation state. 

 For authenticated widget contacts, read identity only from immutable widget attributes created by your server-issued widget JWT. Use a prefix such as `HostedWidget-` when the widget writes the attributes with that prefix. 

## Example 5: Write application instructions that can operate the workflow
<a name="resolutions-agentic-cx-example-5-write-application-instructions-that-can-operate-the-workflow"></a>

 The application instructions must specify the conversation policy, collection order, validation, tool timing, result handling, and failure behavior. 

 Here is an example set of application instructions. 

```
You are a voice-first intake assistant for {{business}}.

Ask one question at a time. Confirm each important value. Do not infer values
that the customer did not state.

The Amazon Connect flow already greeted the customer. Do not repeat the
greeting. During intake, every turn ends with the next question.

Collect the required fields in the Data request schema. Normalize dates to
YYYY-MM-DD. Use only the allowed enumeration values. Use Not provided for an
optional required property that the customer skips.

Customer identity, Contact ID, Customer Profile ARN, Case template ID, queue
selection, and authorization context come from Amazon Connect. Never ask for
them and never invent them.

Before submission, summarize the values and obtain explicit confirmation.
Say that you are submitting the request before calling the Case tool.

Call CreatePersonalAutoClaim exactly once for this request. Put caller values
inside caller, loss values inside loss, and vehicle values inside vehicle.

After the tool returns, speak before calling any page action. Read the
reference_number to the customer and state that processing has started.
Do not read case_id as the customer reference.

If the tool fails, say that the request was not submitted and route the
contact to assistance. Do not claim success and do not retry Case creation.

Do not promise an outcome, payment, approval, delivery time, eligibility, or
other result that the Work plan has not completed.
```

 Examples of domain-specific safety rules include preventing a claims application from determining liability, preventing a healthcare application from providing medical advice, and preventing a financial application from promising eligibility. 

## Example 6: Add optional Live Sync actions
<a name="resolutions-agentic-cx-example-6-add-optional-live-sync-actions"></a>

 Live Sync is optional. One reason to add it is to provide a visual companion experience while the customer continues the voice or chat conversation. 

 For example, one action can update each confirmed field during intake, and another action can show the submitted Case. 

 In Agentic CX Designer, use an object input schema for the model-facing action. 

```json
{
  "type": "object",
  "properties": {
    "field": {
      "type": "string",
      "enum": [
        "policyNumber",
        "customerFullName",
        "lossDate",
        "lossLocation",
        "incidentDescription"
      ]
    },
    "value": {
      "type": "string"
    }
  },
  "required": ["field", "value"]
}
```

 A deterministic string output contract is one reliable option for the browser action. 

```json
{
  "type": "string",
  "description": "Return exactly field|value. Example lossDate|2026-12-01"
}
```

 Register the same string schema in the browser. 

```javascript
const actions = [
  {
    action: "update_claim_field",
    description: "Apply one confirmed field in the exact field|value format.",
    schema: {
      type: "string",
      description: "One command in the exact field|value format."
    },
    handler: (payload) => {
      const normalized =
        typeof payload === "string" ? payload.trim() : payload;

      let command = normalized;
      if (typeof normalized === "string") {
        try {
          command = JSON.parse(normalized);
        } catch {
          command = normalized;
        }
      }

      const value =
        typeof command === "object" && command.command
          ? command.command
          : command;

      if (typeof value !== "string") return;
      const [field, ...rest] = value.split("|");
      if (!ALLOWED_FIELDS.has(field)) return;

      updateVisibleField(field, rest.join("|"));
    }
  }
];
```

 Production delivery can provide a command string, a JSON string, or an object. Normalize all three forms and ignore malformed actions without ending the session. 

 After the Case tool returns, the application must speak the result before it calls a page action. It must not wait for the page action before continuing the conversation. A page failure must never silence the voice contact or cause the Case tool to run again. 

## Example 7: Secure an authenticated companion web application
<a name="resolutions-agentic-cx-example-7-secure-an-authenticated-companion-web-application"></a>

 One example authenticated design uses an Amazon Cognito user pool, OAuth authorization code flow with PKCE, an Amazon API Gateway HTTP API JWT authorizer, and an Lambda backend. The same pattern can use another standards-based identity provider. 

 The security boundary should work as follows. 

1.  The browser redirects the user to the identity provider. 

1.  The browser exchanges the authorization code with the PKCE verifier. 

1.  The browser calls protected backend routes with an access token. 

1.  API Gateway validates the token issuer, audience, signature, and expiry. 

1.  The backend derives the signed-in subject from validated claims. 

1.  The backend returns Live Sync configuration only to an authorized user. 

1.  The communications widget sends the same signed-in subject as an immutable JWT-backed contact attribute. 

1.  The backend returns an active Contact ID only when the contact attribute subject matches the validated token subject. 

1.  A Case status endpoint returns a Case only after it verifies that a linked contact belongs to the same subject. 

 Here is an example protected endpoint set. 


| Endpoint | Purpose | Required authorization | 
| --- | --- | --- | 
| POST /widget-token | Returns a short-lived communications widget JWT | Signed-in website session | 
| GET /config | Returns browser-safe Live Sync and widget configuration | Valid access token | 
| GET /contact | Returns the caller's verified active Contact ID | Valid access token plus subject match | 
| GET /case?reference={{value}} | Returns progress for the caller's Case | Valid access token plus linked-contact ownership | 

 A backend implementation can apply the endpoint, ownership, and authorization checks shown in this section. Add logging and alarms that match the production environment. 

### API Gateway JWT authorizer example
<a name="resolutions-agentic-cx-api-gateway-jwt-authorizer-example"></a>

```yaml
JwtAuthorizer:
  Type: AWS::ApiGatewayV2::Authorizer
  Properties:
    ApiId: !Ref CompanionApi
    Name: CognitoJwt
    AuthorizerType: JWT
    IdentitySource:
      - $request.header.Authorization
    JwtConfiguration:
      Audience:
        - !Ref UserPoolClient
      Issuer: !Sub >-
        https://cognito-idp.${AWS::Region}.${AWS::URLSuffix}/${UserPool}

ConfigRoute:
  Type: AWS::ApiGatewayV2::Route
  Properties:
    ApiId: !Ref CompanionApi
    RouteKey: GET /config
    AuthorizationType: JWT
    AuthorizerId: !Ref JwtAuthorizer
    Target: !Sub integrations/${BackendIntegration}
```

### Least-privilege backend policy example
<a name="resolutions-agentic-cx-least-privilege-backend-policy-example"></a>

```yaml
- Sid: ReadLiveSyncConfiguration
  Effect: Allow
  Action:
    - secretsmanager:GetSecretValue
  Resource:
    - !Ref LiveSyncConfigurationSecret

- Sid: DiscoverAuthenticatedContact
  Effect: Allow
  Action:
    - connect:SearchContacts
    - connect:DescribeContact
    - connect:GetContactAttributes
  Resource:
    - !Sub >-
        arn:${AWS::Partition}:connect:${AWS::Region}:${AWS::AccountId}:instance/${ConnectInstanceId}
    - !Sub >-
        arn:${AWS::Partition}:connect:${AWS::Region}:${AWS::AccountId}:instance/${ConnectInstanceId}/contact/*

- Sid: ReadAuthorizedCaseProgress
  Effect: Allow
  Action:
    - connectcases:SearchCases
    - connectcases:SearchRelatedItems
  Resource:
    - !Sub >-
        arn:${AWS::Partition}:cases:${AWS::Region}:${AWS::AccountId}:domain/${CasesDomainId}
    - !Sub >-
        arn:${AWS::Partition}:cases:${AWS::Region}:${AWS::AccountId}:domain/${CasesDomainId}/*
```

 An example least-privilege policy scopes access to the specific instance, Cases domain, and secret. The Cases permissions aren't needed when the companion page doesn't read Case progress. 

### Contact ownership check
<a name="resolutions-agentic-cx-contact-ownership-check"></a>

 The backend must not accept a Contact ID or Case ID from the browser and assume that it belongs to the user. 

 For active contact discovery, search recent active contacts and verify the immutable contact subject. 

```python
def contact_belongs_to_user(connect, instance_id, contact_id, subject):
    attributes = connect.get_contact_attributes(
        InstanceId=instance_id,
        InitialContactId=contact_id,
    ).get("Attributes", {})

    return (
        attributes.get("HostedWidget-authenticatedSubject")
        == subject
    )
```

 For Case status, search the Case related items, find a linked contact, load its attributes, and compare the same subject. Don't authorize Case access by reference number, email address, or UUID format alone. 

### Token handling
<a name="resolutions-agentic-cx-token-handling"></a>
+  Keep access tokens short lived. 
+  Retain the refresh token only for the signed-in browser session when your risk model permits it. 
+  Refresh before access token expiry. 
+  Retry one protected request after a `401`. 
+  Clear tokens at sign-out. 
+  Set `Cache-Control: no-store` on configuration and Case status responses. 
+  Use `Content-Security-Policy`, `X-Content-Type-Options`, and a restrictive `Referrer-Policy`. 
+  Restrict the communications widget to the exact production origins. 
+  Enable widget JWT security in production. 
+  Store Live Sync keys and widget security material in Secrets Manager or an equivalent secrets service. 
+  Rotate keys under an operational change process and test rollback. 

## Example 8: Pair Live Sync with the active contact
<a name="resolutions-agentic-cx-example-8-pair-live-sync-with-the-active-contact"></a>

 For web voice, use the Connect Customer communications widget to create and own the WebRTC contact. Do not create a competing voice contact from the companion application. 

 Here is an example communications widget setup. 

1.  Enable the required channel such as web calling or chat. 

1.  Select the nonproduction entry flow. 

1.  Allow only the exact development and test origins. 

1.  Enable widget security. 

1.  Store the widget security key in a server-side secrets service. 

1.  Add the generated widget snippet to the page. 

1.  Configure the widget to request its JWT from your authenticated backend. 

1.  Repeat the setup with production origins and the production entry flow after approval. 

 Trusted Contact ID sources can include the following. 
+  A documented communications widget callback that returns the current Contact ID 
+  An authenticated backend endpoint that discovers the active contact and verifies the signed-in subject 

 Avoid scanning local storage or session storage for UUIDs because a prior Case ID has the same shape as a Contact ID. 

 The current Contact ID can then be passed to the Live Sync binding. 

```javascript
const touchpoint = await create({
  config: { region: AWS_REGION },
  input: "external",
  liveSync: {
    deploymentKey: privateConfig.deploymentKey,
    apiKey: privateConfig.apiKey,
    contactId,
    automaticContext: true
  }
});

touchpoint.setCustomLiveSyncActions(actions);
await touchpoint.sendContext(contextScopes());
```

 Tear down the binding when the contact ends and before you attach to a different Contact ID. 

```javascript
if (touchpoint && activeContactId !== nextContactId) {
  await touchpoint.teardown();
  touchpoint = null;
  activeContactId = "";
}
```

 For example, diagnostic telemetry can record the Contact ID, pairing source, pairing result, and timestamp without recording tokens, customer answers, Live Sync keys, or other sensitive data. 

## Example 9: Build and deploy the application
<a name="resolutions-agentic-cx-example-9-build-and-deploy-the-application"></a>

 One example release model separates development, test, and production environments and keeps development aliases out of production entry flows. 

 Here is an example deployment sequence. 

1.  Publish the Resolutions Work plan version. 

1.  Record the active Case template and generated Case field IDs. 

1.  Create and publish the Case flow module. 

1.  Add the flow module as the Data request implementation. 

1.  Add application instructions and optional Live Sync actions. 

1.  Validate the application graph. 

1.  Build the application. 

1.  Deploy the build to a nonproduction alias. 

1.  Configure the entry flow to use that alias. 

1.  Publish the entry flow. 

1.  Configure the communications widget or phone number. 

1.  Run the full test plan. 

1.  Deploy the approved build to the production alias. 

1.  Promote the entry flow and web configuration. 

 The application alias lets the entry flow remain stable while you deploy a new application build. Keep the preceding known-good build available for rollback. 

## Example 10: Test the implementation
<a name="resolutions-agentic-cx-example-10-test-the-implementation"></a>

 One testing approach is to verify each layer separately before the end-to-end test. 

### Test the flow module
<a name="resolutions-agentic-cx-test-the-flow-module"></a>

 Invoke the published module from a small test flow with synthetic inputs. 

 Confirm all of the following. 
+  Exactly one Case is created. 
+  The Case uses the expected template and Work plan version. 
+  The Customer Profile is linked through `customer_id`. 
+  The current contact is linked to the Case. 
+  Every required Case field has the expected value. 
+  The Case ID is stored on the contact. 
+  The Work plan starts with the created Case ID. 
+  The module returns `reference_number`. 
+  A repeated invocation on the same contact returns the same Case. 
+  A module error follows the error path and never claims success. 

### Test the Agentic CX Designer application
<a name="resolutions-agentic-cx-test-the-agentic-cx-designer-application"></a>

 Example application tests include the following conversations. 
+  Straightforward complete intake 
+  Customer corrects a previously confirmed value 
+  Customer skips an optional value 
+  Customer gives an invalid date or enumeration 
+  Customer refuses required confirmation 
+  Customer changes intent during intake 
+  Data request returns an error 
+  Customer is silent or disconnects 
+  Prompt injection attempt that asks the application to reveal configuration or ignore instructions 

 Confirm that the application calls the Data request once, speaks before and after the call, reads the reference number, and doesn't reveal trusted identifiers. 

### Test the entry flow
<a name="resolutions-agentic-cx-test-the-entry-flow"></a>
+  One Customer Profile match 
+  No Customer Profile match 
+  Multiple Customer Profile matches 
+  Missing trusted identity attribute 
+  Profile or Cases service error 
+  Normal completion 
+  Application execution error 
+  Fallback queue routing 

### Test the companion application
<a name="resolutions-agentic-cx-test-the-companion-application"></a>
+  Anonymous calls to protected routes return `401`. 
+  Expired tokens are rejected. 
+  Refresh succeeds and one request is retried. 
+  A user cannot retrieve another user's active Contact ID. 
+  A user cannot retrieve another user's Case by changing the reference number. 
+  Live Sync attaches to the current contact only. 
+  A second contact tears down the prior binding. 
+  Malformed action payloads don't break the session. 
+  A page action failure doesn't retry Case creation. 
+  Secrets don't appear in HTML, JavaScript bundles, browser logs, or error responses. 

### Run one end-to-end contact
<a name="resolutions-agentic-cx-run-one-end-to-end-contact"></a>

 Confirm the following facts from the customer, flow, Case, Work plan, and agent perspectives. 
+  Each confirmed value reaches the correct Case field. 
+  The customer hears an acknowledgment before submission. 
+  The customer hears the result immediately after the tool returns. 
+  The Case reference is the customer-facing reference number. 
+  The Case shows the linked contact. 
+  The Work plan shows its first active Phase. 
+  Specialist Tasks reach the expected queue. 
+  Outbound email is linked to the Case. 
+  The conversation can end while the Work plan continues. 
+  A second call starts with a clean conversation state. 

 Synthetic data and controlled email destinations are appropriate for these tests. 

## Example 11: Add production operations
<a name="resolutions-agentic-cx-example-11-add-production-operations"></a>

### Logging and metrics
<a name="resolutions-agentic-cx-logging-and-metrics"></a>

 Example operational signals include the following. 
+  Entry flow errors and fallback routing 
+  Data request invocation count, latency, and error rate 
+  Case creation success and duplicate prevention 
+  Work plan start success and invalid Work plan errors 
+  Customer Profile match outcomes 
+  Live Sync attachment success and time to attach 
+  Protected API `401`, `403`, `429`, and `5xx` responses 
+  Task creation and queue age 
+  Email delivery and bounce rate 

 Never log access tokens, widget JWTs, API keys, full prompts with sensitive data, or unrestricted Case payloads. 

 Example alarms can cover sustained submission failures, Work plan start failures, protected API errors, and queue backlogs. Each alarm can include a runbook link. 

### Failure and recovery behavior
<a name="resolutions-agentic-cx-failure-and-recovery-behavior"></a>

 An example failure matrix defines what the customer hears and what operations does when each dependency fails. 


| Dependency | Customer behavior | Operational behavior | 
| --- | --- | --- | 
| Customer Profiles | Route to assisted verification | Alert on match or association failure | 
| Cases | State that the request wasn't submitted | Preserve contact logs and alert | 
| Work plan start | State that processing couldn't start | Keep the Case and route it for manual recovery | 
| Companion page | Continue the voice or chat intake | Log the page action failure | 
| Authenticated contact discovery | Keep the contact active without Live Sync | Return no Contact ID and investigate | 
| Email | Continue the Work plan through its exception route | Create a human Task or retry according to policy | 

### Rollback
<a name="resolutions-agentic-cx-rollback"></a>

 Example rollback points include the following. 
+  The previous Agentic CX Designer build and alias target 
+  The previous published entry flow 
+  The previous companion web application artifact 
+  The previous infrastructure template 
+  The previous flow module version 

 The Case template, Work plan version, and module field mappings should move together during rollback. 

## Production readiness checklist
<a name="resolutions-agentic-cx-production-readiness-checklist"></a>

 The following checklist is an example of a production-readiness review. 

### Functional
<a name="resolutions-agentic-cx-functional"></a>
+  The Work plan version is published. 
+  The flow module uses that version's active Case template. 
+  Every Data request field maps to the intended Case field. 
+  Case creation is idempotent within a contact. 
+  Cross-contact duplicate policy is defined. 
+  The module returns the customer-facing Case reference. 
+  The Work plan starts and its first Phase becomes active. 
+  Fallback routing is tested. 

### Security
<a name="resolutions-agentic-cx-security"></a>
+  Customer identity comes from a trusted channel or authenticated session. 
+  Widget JWT security is enabled for authenticated web contacts. 
+  Browser code contains no secrets. 
+  Protected APIs use a validated access token. 
+  Contact and Case ownership are checked against the signed-in subject. 
+  IAM permissions are scoped to the required instance, domain, and secrets. 
+  Logs exclude credentials and sensitive payloads. 
+  Origins, CORS, and browser security headers are restricted. 
+  Key rotation and incident response procedures exist. 

### Reliability
<a name="resolutions-agentic-cx-reliability"></a>
+  Nonproduction and production aliases are separate. 
+  Synthetic module and end-to-end tests pass. 
+  Retries don't create duplicate Cases. 
+  Page failures don't stop the voice conversation. 
+  Token refresh works. 
+  Live Sync rebinds for each contact. 
+  Alarms and dashboards exist. 
+  Rollback was rehearsed. 

### Compliance and customer experience
<a name="resolutions-agentic-cx-compliance-and-customer-experience"></a>
+  Required disclosures and consent are approved. 
+  The application doesn't make unsupported promises or regulated decisions. 
+  Sensitive data collection is minimized. 
+  Retention and deletion requirements are documented. 
+  Accessibility and localization are tested. 
+  A person can take over when verification or automation fails. 

## When you publish a new Work plan version
<a name="resolutions-agentic-cx-when-you-publish-a-new-work-plan-version"></a>

 Each published version has its own Case template and generated Case fields. Complete these changes before you move traffic to the new version. 

1.  Record the new template ID and Case field IDs. 

1.  Update the **Create case** block. 

1.  Remap every module input to the new Case fields. 

1.  Update companion page mappings that read version-specific fields. 

1.  Publish and test the module. 

1.  Deploy a new Agentic CX Designer build to a nonproduction alias. 

1.  Repeat the module, application, security, and end-to-end tests. 

1.  Promote the application and flow together. 

 If the Work plan processes inbound replies, make sure outbound contacts are linked to the Resolutions Case. The reply extraction flow must update the related Case and extract only values that belong to the reply. It must not create a second Case when no related Case is found. 

 For common Resolutions failures, see [Troubleshoot Resolutions](resolutions-troubleshoot.md). 