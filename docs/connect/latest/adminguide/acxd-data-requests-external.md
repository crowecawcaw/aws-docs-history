

# External implementation

Use an *External* implementation when the data request should call a real API or webhook.

When configuring an external implementation, define details such as:
+ HTTP method
+ Endpoint URL
+ URL parameters
+ Headers
+ Request payload
+ Response structure

External and MCP implementations share configuration for Production and Development endpoints, dynamic headers, and using Secrets instead of hardcoding credentials. For more information, see [Implementation types](acxd-data-requests.md#acxd-data-requests-implementations).