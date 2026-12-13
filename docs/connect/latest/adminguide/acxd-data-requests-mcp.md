

# MCP implementation

Use an *MCP* implementation when the external service exposes one or more tools through an MCP server.

When configuring an MCP implementation, you provide the MCP endpoint details, such as:
+ HTTP method
+ Production endpoint URL
+ Headers, such as an authorization header
+ Dynamic header behavior, if needed

After the MCP implementation is configured, use **Sync** to retrieve the available tools from the MCP server. Synced tools appear in the **Tools** section of the data request.

From the **Tools** section, you can:
+ Review available MCP tools
+ Enable or disable individual tools
+ Expand a tool to review its description
+ Inspect expected arguments
+ Review available input schema details
+ See whether the tool declares an output schema

Each tool can include a description and an argument schema that explains what information the tool expects.

External and MCP implementations share configuration for Production and Development endpoints, dynamic headers, and using Secrets instead of hardcoding credentials. For more information, see [Implementation types](acxd-data-requests.md#acxd-data-requests-implementations).