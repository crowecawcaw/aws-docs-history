

# Proxy server configuration

If your SAP instances access the internet through an HTTP proxy server, provide the proxy address during deployment. Launch Wizard for SAP configures the proxy settings on each deployed instance for SAP media downloads from Amazon S3, operating system package installation and registration, and AWS API calls.

If your instances have direct internet access through a NAT gateway, you can skip this page.

## When to use a proxy
<a name="_when_to_use_a_proxy"></a>

Use a proxy when your security policy requires all outbound internet traffic to pass through a centralized inspection point, or when your VPC does not have a NAT gateway. Common scenarios include:
+ Environments where a transparent or explicit proxy is required by corporate security policy
+ VPCs that use VPC endpoints for AWS services but require a proxy for non-AWS destinations (such as SUSE or Red Hat registration servers)
+ Shared services architectures where outbound traffic is routed through a central egress VPC

## Deployment parameters
<a name="_deployment_parameters"></a>

Specify the following parameters during deployment:


| Parameter | Description | 
| --- | --- | 
|  `ProxyServerAddress`  | The HTTP proxy URL in the format `http://<host>:<port>` (for example, `http://proxy.example.com:3128`). Launch Wizard for SAP configures this as the system-wide proxy on each instance. | 
|  `NoProxy`  | A comma-separated list of domains, IP addresses, or CIDR ranges that should bypass the proxy. At minimum, include `localhost,127.0.0.1,169.254.169.254` to ensure IMDS and local services are not proxied. Add your VPC CIDR range and any internal DNS domains. | 

These parameters are available for all deployment patterns in both the console wizard and the API specification file.

## What Launch Wizard for SAP configures
<a name="_what_launch_wizard_for_sap_configures"></a>

When you provide a proxy address, Launch Wizard for SAP sets the following on each deployed instance:
+  `http_proxy` and `https_proxy` environment variables
+  `no_proxy` environment variable with your bypass list
+ Package manager proxy configuration (zypper for SUSE, yum/dnf for RHEL)
+  AWS CLI proxy configuration

After deployment, verify that the proxy is working by connecting to the instance using Session Manager and confirming that outbound requests (such as `curl https://scc.suse.com` for SUSE registration) succeed.