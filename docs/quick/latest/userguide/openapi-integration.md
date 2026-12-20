

# OpenAPI Specification integration

With OpenAPI Specification integration, you can create custom integrations based on OpenAPI schemas. This allows you to connect to any API that provides an OpenAPI specification. For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## What you can do
<a name="openapi-integration-capabilities"></a>

OpenAPI Specification integration provides schema-based connectivity to help you work with custom APIs.

**Connector**  
Performs actions based on OpenAPI specifications, including API calls, resource management, and interaction with custom services through actions generated from the provided schema.

**Schema-based configuration**  
Import OpenAPI specifications to automatically generate available actions and actions. Support for JSON schema validation and parameter mapping.

## Before you begin
<a name="openapi-integration-prerequisites"></a>

Before you set up OpenAPI Specification integration, make sure you have the following:
+ OpenAPI specification (version 3.0.0 or higher) for your target API.
+ API authentication credentials (API key, OAuth, or other).
+ AWS Quick Author or higher.
+ API documentation and endpoint access.

## Prepare OpenAPI specification and authentication
<a name="openapi-integration-preparation"></a>

Before setting up the integration in AWS Quick, prepare your OpenAPI specification and authentication credentials. Your OpenAPI specification must meet specific requirements for successful integration.

### Basic requirements
<a name="openapi-integration-basic-requirements"></a>

Your OpenAPI specification must meet these basic requirements.
+ **OpenAPI version** - Version 3.0.0 or higher is required.
+ **File format** - JSON format only (application/json).
+ **File size limit** - Maximum 1 MB for the entire OpenAPI specification.
+ **Operation limit** - Minimum 1 and maximum 100 API operations per connector.

### Required schema fields
<a name="openapi-integration-required-fields"></a>

Your OpenAPI specification must include these required sections.

**openapi**  
The OpenAPI version being used (must be "3.0.0" or higher).

**info**  
Service information including title, description, and version.

**servers**  
Base URL and server information for API connectivity.

**paths**  
API endpoint definitions with HTTP methods and operations.

### Supported authentication schemes
<a name="openapi-integration-authentication-schemes"></a>

Prepare authentication credentials based on the supported authentication methods in OpenAPI specifications.

**OAuth 2.0**  
Supports both Authorization Code Grant and Client Credentials Grant flows. Requires authorizationUrl, tokenUrl, and scopes definitions in the security scheme.

**API Key**  
API key authentication passed in query parameters or headers.

**No authentication**  
Default option when no security schemes are defined in the specification.

**Note**  
Unsupported authentication schemes in the OpenAPI specification will be ignored, and the connector will default to no authentication.

#### OAuth scopes that AWS Quick requests
<a name="openapi-integration-oauth-scopes"></a>

When you sign in to an OAuth 2.0 connector, you grant the scopes that AWS Quick requests from the provider. Knowing how AWS Quick chooses these scopes helps you request only the access that your operations need.

AWS Quick chooses the scopes from your OpenAPI specification as follows:

1. AWS Quick reads the scopes in each operation's own `security` field and keeps the ones that also appear in the `scopes` map of the security scheme.

1. AWS Quick combines the scopes of all operations in the specification.

1. AWS Quick requests the combined scopes.

If no operation lists any scopes, AWS Quick requests every scope in the `scopes` map of the security scheme instead.

AWS Quick doesn't read a `security` field at the root of the specification. To request only the scopes that your operations need, add a `security` field to each operation and list the scopes that the operation needs.

To check which scopes you're asked to grant, sign in to the connector and look at the `scope` parameter in the URL of the provider's authorization page.

For more information about operation and root `security` fields, see [Security Requirement Object](https://spec.openapis.org/oas/v3.0.3#security-requirement-object) on the OpenAPI Initiative website.

## Set up OpenAPI Specification integration
<a name="openapi-integration-setup"></a>

After preparing your OpenAPI specification and authentication credentials, follow these steps to create your OpenAPI Specification integration.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **OpenAPI Specification**.

1. On the Add Schema page, select **Import Schema** and choose a schema to import.

1. Select **Next**.

### Expected results
<a name="openapi-integration-setup-results"></a>

After successful setup, your OpenAPI Specification integration appears in the integrations list with dynamically generated actions based on your schema. The integration is available for use in AWS Quick workflows, automations, and AI agents, with tasks corresponding to the endpoints defined in your OpenAPI specification.

To finish, authorize and publish the connector as described in the following section.

### Authorize and publish the connector
<a name="openapi-integration-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. Fill in the integration details including name and description.

1. Review the available actions generated from your OpenAPI specification.

1. Select **Create and continue**.

1. Choose users to share the integration with.

1. Click **Next**.

## Format and pattern requirements
<a name="openapi-integration-format-requirements"></a>

Your OpenAPI specification must follow these format requirements.
+ **Path patterns** - Must follow the pattern: `^/[^/]*(/[^/]*)*$` and begin with a forward slash (/).
+ **Operation IDs** - Must follow the pattern: `^[a-zA-Z0-9_ ]{1,256}$`.
+ **Descriptions** - Required for all operations and parameters, maximum 5000 characters.
+ **Content type** - Only application/json is supported for request and response bodies.

## Unsupported features
<a name="openapi-integration-unsupported-features"></a>

The following OpenAPI features are not supported and will cause validation errors.
+ **Array types** - Schemas with array types (for example, `{"type": "array", "items": {"string"}}`) are not supported.
+ **Composition keywords** - allOf, oneOf, anyOf, and not keywords are not supported.
+ **Circular references** - Circular or cyclic references ($ref inside of $ref) are not supported.
+ **Complex nested structures** - Avoid deeply nested object structures when possible.

## Schema best practices
<a name="openapi-integration-best-practices"></a>

Follow these best practices when creating your OpenAPI specification.

### Write effective descriptions
<a name="openapi-integration-description-guidelines"></a>

Use these guidelines to write clear and helpful descriptions.
+ **Operation descriptions** - Describe what the operation does, when to use it, and how it behaves.
+ **Parameter descriptions** - Concisely explain the parameter's purpose and impact on operation behavior.
+ **Self-contained content** - Ensure descriptions provide sufficient guidance without external references.
+ **Dependency clarity** - Make dependencies between operations explicit in descriptions.
+ **Operation references** - Use operationId when referring to other operations, not API paths.

### Parameter structure recommendations
<a name="openapi-integration-parameter-structure"></a>

Structure your parameters for optimal usability.
+ **Flatten complex objects** - Instead of nested objects, use separate parameters (for example, start\_date, start\_time, end\_date, end\_time).
+ **Use standard formats** - Use standard format values like "date-time" or "date" for ISO-8601 dates and times.
+ **Clear parameter names** - Use descriptive parameter names that clearly indicate their purpose.
+ **Required field marking** - Properly mark parameters as required or optional based on API behavior.

## Supported extensions
<a name="openapi-integration-extensions"></a>

We support custom OpenAPI extensions to enhance the user experience.

### x-amzn-form-display-name
<a name="openapi-integration-x-amzn-form-display-name"></a>

Use at the parameter level to override the default field name displayed in confirmation forms. Currently supported for request body parameters only.

```
"x-amzn-form-display-name": "User Name"
```

### x-amzn-operation-type
<a name="openapi-integration-x-amzn-operation-type"></a>

Define whether an operation should be treated as "read" or "write". By default, GET methods are "read" operations and all other HTTP methods are "write" operations.

```
"x-amzn-operation-type": "read"
```

## Schema validation and error handling
<a name="openapi-integration-validation-process"></a>

When you upload an OpenAPI specification, we perform comprehensive validation.
+ **File size validation** - Ensures the specification doesn't exceed 1 MB.
+ **Operation count validation** - Verifies between 1-100 operations are defined.
+ **Schema structure validation** - Checks for required fields and proper formatting.
+ **Security scheme validation** - Validates supported authentication methods.
+ **Content type validation** - Ensures only application/json is used.

Validation errors appear below the schema editor and must be resolved before the integration can be created. Common validation issues include:
+ Missing required fields (openapi, info, servers, paths).
+ Invalid path patterns or operation IDs.
+ Unsupported schema features (arrays, composition keywords).
+ Missing or overly long descriptions.
+ Circular references in schema definitions.

## Manage OpenAPI Specification integration
<a name="openapi-integration-management"></a>

After you create your OpenAPI Specification integration, you can manage it through several options.

### Share integration
<a name="openapi-integration-sharing"></a>

You can share OpenAPI Specification connectors with other users in your organization.

1. From the OpenAPI integration details page, choose **Share**.

1. Configure sharing options:
   + **Share with specific users** - Enter user names or email addresses.
   + **Share with organization** - Make available to all users in your organization.

1. Set permission levels for shared access.

1. Choose **Share integration** to apply the sharing settings.

### Delete integration
<a name="openapi-integration-deletion"></a>

Follow these steps to permanently remove your OpenAPI integration.

1. From the OpenAPI integration details page, choose **Delete**.

1. Review the deletion impact, including any workflows or automations using this integration.

1. Type the integration name to confirm deletion.

1. Choose **Delete integration** to permanently remove it.

## Troubleshoot OpenAPI Specification integration
<a name="openapi-integration-troubleshooting"></a>

Use these troubleshooting tips to resolve common OpenAPI Specification integration issues.

### Schema validation errors
<a name="openapi-integration-schema-validation-errors"></a>

Ensure your OpenAPI specification follows the correct format and includes all required fields. Use an OpenAPI validator to check your schema before importing.

### No tasks generated
<a name="openapi-integration-no-tasks-generated"></a>

Verify that your OpenAPI specification includes path definitions with HTTP methods and operation IDs. Actions are generated based on the operations defined in your schema.

### Authentication failures
<a name="openapi-integration-authentication-failures"></a>

Check that the authentication scheme defined in your OpenAPI specification matches the actual API requirements and that credentials are properly configured.

### Action execution failures
<a name="openapi-integration-action-execution-failures"></a>

Review the action parameters and ensure they match the parameter definitions in your OpenAPI specification, including required fields and data types.