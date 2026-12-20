

# IP address and port requirements for WorkSpaces Personal

To connect to your WorkSpaces, the network that your WorkSpaces clients are connected to must have certain ports open to the IP address ranges for the various AWS services (grouped in subsets). These address ranges vary by AWS Region. These same ports must also be open on any firewall running on the client. For more information about the AWS IP address ranges for different Regions, see [AWS IP Address Ranges](https://docs.aws.amazon.com/general/latest/gr/aws-ip-ranges.html) in the *Amazon Web Services General Reference*.

For additional architecture diagrams, see [Best Practices for Deploying Amazon WorkSpaces](https://docs.aws.amazon.com/whitepapers/latest/best-practices-deploying-amazon-workspaces/best-practices-deploying-amazon-workspaces.html).

## Ports for client applications
<a name="client-application-ports"></a>

The WorkSpaces client application requires outbound access on the following ports:

Port 53 (UDP)  
This port is used to access DNS servers. It must be open to your DNS server IP addresses so that the client can resolve public domain names. This port requirement is optional if you are not using DNS servers for domain name resolution.

Port 443 (UDP and TCP)  
This port is used for client application updates, registration, and authentication. The desktop client applications support the use of a proxy server for port 443 (HTTPS) traffic. To configure a proxy server, do one of the following in the client application:  
+ Windows (new client experience): Choose the **Amazon WorkSpaces** drop-down, **Settings**, **Connections**. For **Use a Proxy Server**, choose **Set up**.
+ Windows (classic client experience) and macOS: Choose **Settings**, **Manage Connection Settings**. Under **Proxy Setting**, choose **Customize proxy server for WorkSpaces**, and then enter the IP address and port of the proxy server.
This port must be open to the following IP address ranges:  
+ The `AMAZON` subset in the `GLOBAL` Region.
+ The `AMAZON` subset in the Region that the WorkSpace is in.
+ The `AMAZON` subset in the `us-east-1` Region.
+ The `AMAZON` subset in the `us-west-2` Region.
+ The `S3` subset in the `us-west-2` Region.

Port 4172 (UDP and TCP)  
This port is used for streaming the WorkSpace desktop and health checks for PCoIP WorkSpaces. This port must be open to the PCoIP Gateway and to the health check servers in the Region that the WorkSpace is in. For more information, see [Health check servers](#health_check) and [PCoIP gateway servers](#gateway_IP).  
For PCoIP WorkSpaces, the desktop client applications don't support proxy servers or TLS decryption and inspection for port 4172 traffic in UDP (for desktop traffic). They require a direct connection to port 4172. 

Source port 50002 (UDP)  
The PCoIP client application sends UDP streaming traffic from local source port 50002 to port 4172 on the PCoIP gateway servers. Make sure that the client's local firewall and your network allow outbound UDP traffic from source port 50002 to destination port 4172. If this traffic is blocked, users might see a black screen when they connect to their WorkSpaces.  
If your firewall uses stateful filtering, return traffic is allowed automatically. If your firewall uses stateless filtering, also allow inbound UDP traffic from source port 4172 to local port 50002.

Port 4195 (UDP and TCP)  
This port is used for streaming the WorkSpace desktop and health checks for DCV WorkSpaces. This port must be open to the DCV Gateway IP address ranges and the health check servers in the Region that the WorkSpace is in. For more information, see [Health check servers](#health_check) and [DCV gateway servers](#gateway_WSP).  
For DCV WorkSpaces, the WorkSpaces Windows client application (version 5.1 or later) and macOS client application (version 5.4 or later) support the use of HTTP proxy servers for port 4195 TCP traffic, but the use of a proxy is not recommended. TLS decryption and inspection are not supported. For more information, see **Configure device proxy server settings for internet access** for [ Windows WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_device_proxy), [ Amazon Linux WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_device_proxy_linux), and [ Ubuntu WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_device_proxy_ubuntu).

**Note**  
If your firewall uses stateful filtering, ephemeral ports (also known as dynamic ports) are automatically opened to allow return communication. If your firewall uses stateless filtering, you must open ephemeral ports explicitly to allow return communication. The required ephemeral port range that you must open varies depending on your configuration.
Proxy server function is not supported for UDP traffic. If you choose to use a proxy server, the API calls that the client application makes to the Amazon WorkSpaces services are also proxied. Both API calls and desktop traffic should pass through the same proxy server.
WorkSpaces client applications first try to stream over UDP (QUIC) for the best performance. If the client network allows only TCP, the client application uses TCP. The client application connects over TCP port 4195 or 443. If port 4195 is blocked, it connects over port 443.

## Ports for Web Access
<a name="web-access-ports"></a>

WorkSpaces Web Access requires outbound access for the following ports:

Port 53 (UDP)  
This port is used to access DNS servers. It must be open to your DNS server IP addresses so that the client can resolve public domain names. This port requirement is optional if you are not using DNS servers for domain name resolution.

Port 80 (TCP)  
This port is used for initial connections to `https://clients.amazonworkspaces.com`, which then switch to HTTPS. It must be open to all IP address ranges in the `EC2` subset in the Region that the WorkSpace is in. 

Port 443 (TCP)  
This port is used for registration and authentication using HTTPS. It must be open to all IP address ranges in the `EC2` subset in the Region that the WorkSpace is in.

Port 4195 (TCP)  
For WorkSpaces that are configured for DCV, this port is used for streaming the WorkSpaces desktop traffic. This port must be open to the DCV Gateway IP address ranges. For more information, see [DCV gateway servers](#gateway_WSP).  
DCV web access supports the use of a proxy server for port 4195 TCP traffic, but it's not recommended. For more information, see **Configure device proxy server settings for internet access** for [ Windows WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_device_proxy), [ Amazon Linux WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_device_proxy_linux), or [ Ubuntu WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_device_proxy_ubuntu).

**Note**  
If your firewall uses stateful filtering, ephemeral ports (also known as dynamic ports) are automatically opened to allow return communication. If your firewall uses stateless filtering, you must open ephemeral ports explicitly to allow return communication. The required ephemeral port range that you must open varies depending on your configuration.
Web Access streams over TCP only, because web browsers use TCP-based WebSocket connections. Web Access connects over TCP port 4195 or 443. If port 4195 is blocked, Web Access connects over port 443.

Typically, the web browser randomly selects a source port in the high range to use for streaming traffic. WorkSpaces Web Access does not have control over the port that the browser selects. You must ensure that return traffic to this port is allowed.

## Domains and IP addresses to add to your allow list
<a name="allowlisted_ports"></a>

For the WorkSpaces client application to be able to access the WorkSpaces service, you must add the following domains and IP addresses to the allow list on the network from which the client is trying to access the service.


**Domains and IP addresses to add to your allow list**  

| Category | Domain or IP address | 
| --- | --- | 
| CAPTCHA |  https://opfcaptcha-prod.s3.amazonaws.com/  | 
| Client Auto-update |  +  https://d2td7dqidlhjx7.cloudfront.net/ <br />+  In the AWS GovCloud (US-West) Region: <br />https://d2td7dqidlhjx7.cloudfront.net/prod/pdt/windows/WorkSpacesAppCastx64.xml   | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) |  +  https://skylight-client-ds.us-east-1.amazonaws.com  <br />+  https://skylight-client-ds.us-west-2.amazonaws.com <br />+  https://skylight-client-ds.ap-south-1.amazonaws.com <br />+  https://skylight-client-ds.ap-northeast-2.amazonaws.com <br />+  https://skylight-client-ds.ap-southeast-1.amazonaws.com <br />+  https://skylight-client-ds.ap-southeast-2.amazonaws.com <br />+  https://skylight-client-ds.ap-northeast-1.amazonaws.com <br />+  https://skylight-client-ds.ca-central-1.amazonaws.com <br />+  https://skylight-client-ds.eu-central-1.amazonaws.com <br />+  https://skylight-client-ds.eu-west-1.amazonaws.com  <br />+  https://skylight-client-ds.eu-west-2.amazonaws.com <br />+  https://skylight-client-ds.eu-west-3.amazonaws.com <br />+  https://skylight-client-ds.sa-east-1.amazonaws.com <br />+  https://skylight-client-ds.af-south-1.amazonaws.com <br />+  https://skylight-client-ds.il-central-1.amazonaws.com <br />+  In the AWS GovCloud (US-West) Region: <br />https://skylight-client-ds.us-gov-west-1.amazonaws.com <br />+  In the AWS GovCloud (US-East) Region: <br />https://skylight-client-ds.us-gov-east-1.amazonaws.com  <br />+  https://skylight-client-ds.eu-west-2.api.aws <br />+  https://skylight-client-ds.eu-west-3.api.aws <br />+  https://skylight-client-ds.eu-west-1.api.aws <br />+  https://skylight-client-ds.us-east-1.api.aws <br />+  https://skylight-client-ds.ap-southeast-1.api.aws <br />+  https://skylight-client-ds.sa-east-1.api.aws <br />+  https://skylight-client-ds.ap-northeast-1.api.aws <br />+  https://skylight-client-ds.us-west-2.api.aws <br />+  https://skylight-client-ds.ap-southeast-2.api.aws <br />+  https://skylight-client-ds.ap-south-1.api.aws <br />+  https://skylight-client-ds.af-south-1.api.aws <br />+  https://skylight-client-ds.eu-central-1.api.aws <br />+  https://skylight-client-ds.ap-northeast-2.api.aws <br />+  https://skylight-client-ds.il-central-1.api.aws <br />+  https://skylight-client-ds.ca-central-1.api.aws <br />+  https://skylight-client-ds.us-gov-east-1.api.aws <br />+  https://skylight-client-ds.us-gov-west-1.api.aws   | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) |  +  https://ws-client-service.us-east-1.amazonaws.com <br />+  https://ws-client-service.us-west-2.amazonaws.com <br />+  https://ws-client-service.ap-south-1.amazonaws.com <br />+  https://ws-client-service.ap-northeast-2.amazonaws.com <br />+  https://ws-client-service.ap-southeast-1.amazonaws.com <br />+  https://ws-client-service.ap-southeast-2.amazonaws.com <br />+  https://ws-client-service.ap-northeast-1.amazonaws.com <br />+  https://ws-client-service.ca-central-1.amazonaws.com <br />+  https://ws-client-service.eu-central-1.amazonaws.com <br />+  https://ws-client-service.eu-west-1.amazonaws.com <br />+  https://ws-client-service.eu-west-2.amazonaws.com <br />+  https://ws-client-service.eu-west-3.amazonaws.com <br />+  https://ws-client-service.sa-east-1.amazonaws.com <br />+  https://ws-client-service.af-south-1.amazonaws.com <br />+  https://ws-client-service.il-central-1.amazonaws.com <br />+  In the AWS GovCloud (US-West) Region: <br />https://ws-client-service.us-gov-west-1.amazonaws.com <br />+  In the AWS GovCloud (US-East) Region: <br />https://ws-client-service.us-gov-east-1.amazonaws.com  <br />+  https://ws-client-service.eu-west-2.api.aws <br />+  https://ws-client-service.eu-west-3.api.aws <br />+  https://ws-client-service.eu-west-1.api.aws <br />+  https://ws-client-service.us-east-1.api.aws <br />+  https://ws-client-service.ap-southeast-1.api.aws <br />+  https://ws-client-service.sa-east-1.api.aws <br />+  https://ws-client-service.ap-northeast-1.api.aws <br />+  https://ws-client-service.us-west-2.api.aws <br />+  https://ws-client-service.ap-southeast-2.api.aws <br />+  https://ws-client-service.ap-south-1.api.aws <br />+  https://ws-client-service.af-south-1.api.aws <br />+  https://ws-client-service.eu-central-1.api.aws <br />+  https://ws-client-service.ap-northeast-2.api.aws <br />+  https://ws-client-service.il-central-1.api.aws <br />+  https://ws-client-service.ca-central-1.api.aws <br />+  https://ws-client-service.us-gov-east-1.api.aws <br />+  https://ws-client-service.us-gov-west-1.api.aws   | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/{{<region>}}/{{<directory ID>}}  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  US East (N. Virginia) — https://d2h1yryv1jxiq.cloudfront.net/ <br />+  US West (Oregon) — https://d1fq42e1gi7rtq.cloudfront.net/ <br />+  Asia Pacific (Mumbai) — https://d1ctsk4u02kky7.cloudfront.net/ <br />+  Asia Pacific (Seoul) — https://dyoj3cw6iktvg.cloudfront.net <br />+  Asia Pacific (Singapore) — https://d1525ef92caquk.cloudfront.net/ <br />+  Asia Pacific (Sydney) — https://dodwxjr2amr8p.cloudfront.net/ <br />+  Asia Pacific (Tokyo) — https://d3v7kcib8ir2e1.cloudfront.net/ <br />+  Canada (Central) — https://d1ebdk07rro1qy.cloudfront.net/ <br />+  Europe (Frankfurt) — https://d39q4y7cndearu.cloudfront.net/ <br />+  Europe (Ireland) — https://d2127w6wvrc6l3.cloudfront.net/ <br />+  Europe (London) — https://df4ahgpxbxqy2.cloudfront.net/ <br />+  Europe (Paris) — https://d24tzz516n675d.cloudfront.net/ <br />+  South America (São Paulo) — https://d2nezqurrjvain.cloudfront.net/ <br />+  Africa (Cape Town) — https://dr6ry0pwaoy23.cloudfront.net <br />+  Israel (Tel Aviv) — https://d2kmf63k5sit88.cloudfront.net  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  US East (N. Virginia) — https://d32i4gd7pg4909.cloudfront.net/ <br />+  US West (Oregon) — https://d18af777lco7lp.cloudfront.net/ <br />+  Asia Pacific (Mumbai) — https://d78hovzzqqtsb.cloudfront.net/ <br />+  Asia Pacific (Seoul) — https://dtyv4uwoh7ynt.cloudfront.net/ <br />+  Asia Pacific (Singapore) — https://d3qzmd7y07pz0i.cloudfront.net/ <br />+  Asia Pacific (Sydney) — https://dwcpoxuuza83q.cloudfront.net/ <br />+  Asia Pacific (Tokyo) — https://d2c2t8mxjhq5z1.cloudfront.net/ <br />+  Canada (Central) — https://d2wfbsypmqjmog.cloudfront.net/ <br />+  Europe (Frankfurt) — https://d1whcm49570jjw.cloudfront.net/ <br />+  Europe (Ireland) — https://d3pgffbf39h4k4.cloudfront.net/ <br />+  Europe (London) — https://d16q6638mh01s7.cloudfront.net/ <br />+  Europe (Paris) — https://d2lc8jazaf6zm5.cloudfront.net/ <br />+  South America (São Paulo) — https://d2lh2qc5bdoq4b.cloudfront.net/ <br />+  Africa (Cape Town) — https://di5ygl2cs0mrh.cloudfront.net/ <br />+  Israel (Tel Aviv) — https://d1a3pnge9on3sx.cloudfront.net  <br />+  Customer directory settings: <br />https://s3.amazonaws.com/workspaces-client-properties/prod/pdt/<directory ID> <br />+  Login page graphics for customer directory level co-branding: <br />https://workspace-client-assets-pdt.s3-us-gov-west-1.amazonaws.com <br />+  CSS file to style the login pages: <br />https://s3.amazonaws.com/workspaces-clients-css/workspaces\_v2.css <br />+  JavaScript file for the login pages: <br />Not applicable  <br />+  Customer directory settings: <br />https://s3.amazonaws.com/workspaces-client-properties/prod/osu/<directory ID> <br />+  Login page graphics for customer directory level co-branding: <br />https://workspace-client-assets-pdt.s3-us-gov-east-1.amazonaws.com <br />+  CSS file to style the login pages: <br />https://s3.amazonaws.com/workspaces-clients-css/workspaces\_v2.css <br />+  JavaScript file for the login pages: <br />Not applicable   | 
| Forrester Log Service  |  https://fls-na.amazon.com/  | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.ap-southeast-2.signin.aws<br />+ https://smartcard.ap-southeast-2.apps.signin.aws<br />+ https://smartcard.ap-northeast-1.signin.aws<br />+ https://smartcard.ap-northeast-1.apps.signin.aws<br />+ https://smartcard.eu-west-1.signin.aws<br />+ https://smartcard.eu-west-1.apps.signin.aws<br />+ https://smartcard.us-east-1.signin.aws<br />+ https://smartcard.us-east-1.apps.signin.aws<br />+ https://smartcard.us-west-2.signin.aws<br />+ https://smartcard.us-west-2.apps.signin.aws<br />+ https://smartcard.us-gov-east-1.signin-fips.amazonaws-us-gov.com<br />+ https://smartcard.us-gov-east-1.apps.signin-fips.amazonaws-us-gov.com<br />+ https://smartcard.us-gov-west-1.signin-fips.amazonaws-us-gov.com<br />+ https://smartcard.us-gov-west-1.apps.signin.aws-us-gov.com<br />+ https://smartcard.signin.amazonaws-us-gov.com  | 
| User Login Pages | + https://af-south-1.signin.aws<br />+ https://af-south-1.signin.aws.amazon.com<br />+ https://af-south-1.sso.signin.aws<br />+ https://af-south-1.apps.signin.aws<br />+ https://ap-south-1.signin.aws<br />+ https://ap-south-1.signin.aws.amazon.com<br />+ https://ap-south-1.sso.signin.aws<br />+ https://ap-south-1.apps.signin.aws<br />+ https://ap-southeast-1.signin.aws<br />+ https://ap-southeast-1.signin.aws.amazon.com<br />+ https://ap-southeast-1.sso.signin.aws<br />+ https://ap-southeast-1.apps.signin.aws<br />+ https://ap-southeast-2.signin.aws<br />+ https://ap-southeast-2.signin.aws.amazon.com<br />+ https://ap-southeast-2.sso.signin.aws<br />+ https://ap-southeast-2.apps.signin.aws<br />+ https://ap-northeast-1.signin.aws<br />+ https://ap-northeast-1.signin.aws.amazon.com<br />+ https://ap-northeast-1.sso.signin.aws<br />+ https://ap-northeast-1.apps.signin.aws<br />+ https://ap-northeast-2.signin.aws<br />+ https://ap-northeast-2.signin.aws.amazon.com<br />+ https://ap-northeast-2.sso.signin.aws<br />+ https://ap-northeast-2.apps.signin.aws<br />+ https://ca-central-1.signin.aws<br />+ https://ca-central-1.signin.aws.amazon.com<br />+ https://ca-central-1.sso.signin.aws<br />+ https://ca-central-1.apps.signin.aws<br />+ https://eu-central-1.signin.aws<br />+ https://eu-central-1.signin.aws.amazon.com<br />+ https://eu-central-1.sso.signin.aws<br />+ https://eu-central-1.apps.signin.aws<br />+ https://eu-west-1.signin.aws<br />+ https://eu-west-1.signin.aws.amazon.com<br />+ https://eu-west-1.sso.signin.aws<br />+ https://eu-west-1.apps.signin.aws<br />+ https://eu-west-2.signin.aws<br />+ https://eu-west-2.signin.aws.amazon.com<br />+ https://eu-west-2.sso.signin.aws<br />+ https://eu-west-2.apps.signin.aws<br />+ https://eu-west-3.signin.aws<br />+ https://eu-west-3.signin.aws.amazon.com<br />+ https://eu-west-3.sso.signin.aws<br />+ https://eu-west-3.apps.signin.aws<br />+ https://il-central-1.signin.aws<br />+ https://il-central-1.signin.aws.amazon.com<br />+ https://il-central-1.sso.signin.aws<br />+ https://il-central-1.apps.signin.aws<br />+ https://sa-east-1.signin.aws<br />+ https://sa-east-1.signin.aws.amazon.com<br />+ https://sa-east-1.sso.signin.aws<br />+ https://sa-east-1.apps.signin.aws<br />+ https://us-east-1.signin.aws<br />+ https://us-east-1.signin.aws.amazon.com<br />+ https://us-east-1.sso.signin.aws<br />+ https://us-east-1.apps.signin.aws<br />+ https://us-west-2.signin.aws<br />+ https://us-west-2.signin.aws.amazon.com<br />+ https://us-west-2.sso.signin.aws<br />+ https://us-west-2.apps.signin.aws<br />+ https://us-gov-east-1.signin-fips.amazonaws-us-gov.com<br />+ https://us-gov-east-1.sso.signin-fips.aws-us-gov.com<br />+ https://us-gov-east-1.apps.signin-fips.aws-us-gov.com<br />+ https://us-gov-west-1.signin-fips.amazonaws-us-gov.com<br />+ https://us-gov-west-1.apps.signin.aws-us-gov.com<br />+ https://signin.amazonaws-us-gov.com<br />https://{{access-alias}}.awsapps.com/{{access-alias}} is your directory's access URL alias, or the directory ID (for example, d-1234567890) if you didn't create an alias. To find this value, see **Access URL** under **Application access URL** in your directory's details in the AWS Directory Service console.<br />In the AWS GovCloud (US-West) and AWS GovCloud (US-East) Regions:<br />https://login.us-gov-home.awsapps.com/directory/{{access-alias}}/{{access-alias}} is your directory's access URL alias, or the directory ID (for example, d-1234567890) if you didn't create an alias. To find this value, see **Access URL** under **Application access URL** in your directory's details in the AWS Directory Service console. | 
| WS Broker |  +  https://ws-broker-service.us-east-1.amazonaws.com <br />+  https://ws-broker-service-fips.us-east-1.amazonaws.com <br />+  https://ws-broker-service.us-west-2.amazonaws.com <br />+  https://ws-broker-service-fips.us-west-2.amazonaws.com <br />+  https://ws-broker-service.ap-south-1.amazonaws.com <br />+  https://ws-broker-service.ap-northeast-2.amazonaws.com <br />+  https://ws-broker-service.ap-southeast-1.amazonaws.com <br />+  https://ws-broker-service.ap-southeast-2.amazonaws.com <br />+  https://ws-broker-service.ap-northeast-1.amazonaws.com <br />+  https://ws-broker-service.ca-central-1.amazonaws.com <br />+  https://ws-broker-service.eu-central-1.amazonaws.com <br />+  https://ws-broker-service.eu-west-1.amazonaws.com <br />+  https://ws-broker-service.eu-west-2.amazonaws.com <br />+  https://ws-broker-service.eu-west-3.amazonaws.com <br />+  https://ws-broker-service.sa-east-1.amazonaws.com <br />+   https://ws-broker-service.af-south-1.amazonaws.com <br />+   https://ws-broker-service.il-central-1.amazonaws.com <br />+  https://ws-broker-service.us-gov-west-1.amazonaws.com <br />+  https://ws-broker-service-fips.us-gov-west-1.amazonaws.com <br />+  https://ws-broker-service.us-gov-east-1.amazonaws.com <br />+  https://ws-broker-service-fips.us-gov-east-1.amazonaws.com  <br />+  https://ws-broker-service.eu-west-3.api.aws <br />+  https://ws-broker-service.eu-west-2.api.aws <br />+  https://ws-broker-service.eu-west-1.api.aws <br />+  https://ws-broker-service.us-east-1.api.aws <br />+  https://ws-broker-service.us-west-2.api.aws <br />+  https://ws-broker-service.eu-central-1.api.aws <br />+  https://ws-broker-service.ap-northeast-1.api.aws <br />+  https://ws-broker-service.ap-northeast-2.api.aws <br />+  https://ws-broker-service.ap-southeast-1.api.aws <br />+  https://ws-broker-service.ap-southeast-2.api.aws <br />+  https://ws-broker-service.sa-east-1.api.aws <br />+  https://ws-broker-service.ap-south-1.api.aws <br />+  https://ws-broker-service.af-south-1.api.aws <br />+  https://ws-broker-service.ca-central-1.api.aws <br />+  https://ws-broker-service.il-central-1.api.aws <br />+  https://ws-broker-service.us-gov-west-1.api.aws <br />+  https://ws-broker-service.us-gov-east-1.api.aws <br />+  https://ws-broker-service-fips.us-west-2.api.aws <br />+  https://ws-broker-service-fips.us-east-1.api.aws <br />+  https://ws-broker-service-fips.us-gov-west-1.api.aws <br />+  https://ws-broker-service-fips.us-gov-east-1.api.aws   | 
| WorkSpaces API Endpoints |  +  https://workspaces.us-east-1.amazonaws.com <br />+  https://workspaces-fips.us-east-1.amazonaws.com <br />+  https://workspaces.us-west-2.amazonaws.com <br />+  https://workspaces-fips.us-west-2.amazonaws.com <br />+  https://workspaces.ap-south-1.amazonaws.com <br />+  https://workspaces.ap-northeast-2.amazonaws.com <br />+  https://workspaces.ap-southeast-1.amazonaws.com <br />+  https://workspaces.ap-southeast-2.amazonaws.com <br />+  https://workspaces.ap-northeast-1.amazonaws.com <br />+  https://workspaces.ca-central-1.amazonaws.com <br />+  https://workspaces.eu-central-1.amazonaws.com <br />+  https://workspaces.eu-west-1.amazonaws.com <br />+  https://workspaces.eu-west-2.amazonaws.com <br />+  https://workspaces.eu-west-3.amazonaws.com <br />+  https://workspaces.sa-east-1.amazonaws.com <br />+  https://workspaces.af-south-1.amazonaws.com <br />+  https://workspaces.il-central-1.amazonaws.com <br />+  https://workspaces.us-gov-west-1.amazonaws.com <br />+  https://workspaces-fips.us-gov-west-1.amazonaws.com <br />+  https://workspaces.us-gov-east-1.amazonaws.com <br />+  https://workspaces-fips.us-gov-east-1.amazonaws.com  <br />+  https://workspaces.eu-west-3.api.aws <br />+  https://workspaces.eu-west-2.api.aws <br />+  https://workspaces.eu-west-1.api.aws <br />+  https://workspaces.us-east-1.api.aws <br />+  https://workspaces.us-west-2.api.aws <br />+  https://workspaces.eu-central-1.api.aws <br />+  https://workspaces.ap-northeast-1.api.aws <br />+  https://workspaces.ap-northeast-2.api.aws <br />+  https://workspaces.ap-southeast-1.api.aws <br />+  https://workspaces.ap-southeast-2.api.aws <br />+  https://workspaces.sa-east-1.api.aws <br />+  https://workspaces.ap-south-1.api.aws <br />+  https://workspaces.af-south-1.api.aws <br />+  https://workspaces.ca-central-1.api.aws <br />+  https://workspaces.il-central-1.api.aws <br />+  https://workspaces.us-gov-west-1.api.aws <br />+  https://workspaces.us-gov-east-1.api.aws <br />+  https://workspaces-fips.us-west-2.api.aws <br />+  https://workspaces-fips.us-east-1.api.aws <br />+  https://workspaces-fips.us-gov-west-1.api.aws <br />+  https://workspaces-fips.us-gov-east-1.api.aws   | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains:<br />+  https://euc-sso-sm.us-east-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm-fips.us-east-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.us-west-2.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm-fips.us-west-2.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.ap-south-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.ap-northeast-2.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.ap-southeast-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.ap-southeast-2.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.ap-northeast-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.ca-central-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.eu-central-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.eu-west-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.eu-west-2.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.eu-west-3.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.sa-east-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.af-south-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.il-central-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.us-gov-west-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm-fips.us-gov-west-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm.us-gov-east-1.amazonaws.com/v1/report-heartbeat <br />+  https://euc-sso-sm-fips.us-gov-east-1.amazonaws.com/v1/report-heartbeat  | 


**Domains and IP addresses to add to your allow list for PCoIP**  

| Category | Domain or IP address | 
| --- | --- | 
| PCoIP Session Gateway (PSG) | [PCoIP gateway servers](#gateway_IP) | 
| Session Broker (PCM) |  +  https://skylight-cm.us-east-1.amazonaws.com <br />+  https://skylight-cm-fips.us-east-1.amazonaws.com <br />+  https://skylight-cm.us-west-2.amazonaws.com <br />+  https://skylight-cm-fips.us-west-2.amazonaws.com <br />+  https://skylight-cm.ap-south-1.amazonaws.com <br />+  https://skylight-cm.ap-northeast-2.amazonaws.com <br />+  https://skylight-cm.ap-southeast-1.amazonaws.com <br />+  https://skylight-cm.ap-southeast-2.amazonaws.com <br />+  https://skylight-cm.ap-northeast-1.amazonaws.com <br />+  https://skylight-cm.ca-central-1.amazonaws.com <br />+  https://skylight-cm.eu-central-1.amazonaws.com <br />+  https://skylight-cm.eu-west-1.amazonaws.com <br />+  https://skylight-cm.eu-west-2.amazonaws.com <br />+  https://skylight-cm.eu-west-3.amazonaws.com <br />+  https://skylight-cm.sa-east-1.amazonaws.com <br />+  https://skylight-cm.af-south-1.amazonaws.com <br />+  https://skylight-cm.il-central-1.amazonaws.com <br />+  https://skylight-cm.us-gov-west-1.amazonaws.com <br />+  https://skylight-cm-fips.us-gov-west-1.amazonaws.com <br />+  https://skylight-cm.us-gov-east-1.amazonaws.com <br />+  https://skylight-cm-fips.us-gov-east-1.amazonaws.com  <br />+  https://skylight-cm.us-east-1.api.aws <br />+  https://skylight-cm.us-west-2.api.aws <br />+  https://skylight-cm.eu-west-3.api.aws <br />+  https://skylight-cm.eu-west-2.api.aws <br />+  https://skylight-cm.eu-west-1.api.aws <br />+  https://skylight-cm.eu-central-1.api.aws <br />+  https://skylight-cm.ap-northeast-1.api.aws <br />+  https://skylight-cm.ap-northeast-2.api.aws <br />+  https://skylight-cm.ap-southeast-1.api.aws <br />+  https://skylight-cm.ap-southeast-2.api.aws <br />+  https://skylight-cm.ap-south-1.api.aws <br />+  https://skylight-cm.sa-east-1.api.aws  <br />+  https://skylight-cm.af-south-1.api.aws <br />+  https://skylight-cm.ca-central-1.api.aws <br />+  https://skylight-cm.il-central-1.api.aws <br />+  https://skylight-cm.us-gov-west-1.api.aws <br />+  https://skylight-cm.us-gov-east-1.api.aws <br />+  https://skylight-cm-fips.us-west-2.api.aws <br />+  https://skylight-cm-fips.us-east-1.api.aws <br />+  https://skylight-cm-fips.us-gov-west-1.api.aws <br />+  https://skylight-cm-fips.us-gov-east-1.api.aws   | 
| Web Access TURN Servers for PCoIP |  +  turn:\*.us-east-1.rdn.amazonaws.com <br />+  turn:\*.us-west-2.rdn.amazonaws.com <br />+  Web Access isn't currently available in the Asia Pacific (Mumbai) Region. <br />+  turn:\*.ap-northeast-2.rdn.amazonaws.com <br />+  turn:\*.ap-southeast-1.rdn.amazonaws.com <br />+  turn:\*.ap-southeast-2.rdn.amazonaws.com <br />+  turn:\*.ap-northeast-1.rdn.amazonaws.com <br />+  turn:\*.ca-central-1.rdn.amazonaws.com <br />+  turn:\*.eu-central-1.rdn.amazonaws.com <br />+  turn:\*.eu-west-1.rdn.amazonaws.com <br />+  turn:\*.eu-west-2.rdn.amazonaws.com <br />+  turn:\*.sa-east-1.rdn.amazonaws.com <br />+  Web Access isn't currently available in the Africa (Cape Town) Region. <br />+  Web Access isn't currently available in the Israel (Tel Aviv) Region.   | 


**Domains and IP addresses to add to your allow list for DCV**  

| Category | Domain or IP address | 
| --- | --- | 
| DCV Session Gateway (WSG) |  [DCV gateway servers](#gateway_WSP)  | 
| Web Access TURN Servers for DCV |  [DCV gateway servers](#gateway_WSP)  | 

## Health check servers
<a name="health_check"></a>

The WorkSpaces client applications perform health checks over ports 4172 and 4195. These checks validate whether TCP or UDP traffic streams from the WorkSpaces servers to the client applications. For these checks to finish successfully, your firewall policies must allow outbound traffic to the IP addresses of the following Regional health check servers.


| Region | Health check hostname | IP addresses | 
| --- | --- | --- | 
| US East (N. Virginia) | IPv4:<br />drp-iad.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.us-east-1.api.aws | IPv4:<br />3.209.215.252<br />3.212.50.30<br />3.225.55.35<br />3.226.24.234<br />34.200.29.95<br />52.200.219.150<br />IPv6:<br />2600:1f18:74e9:4400::/56 | 
| US West (Oregon) | IPv4:<br />drp-pdx.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.us-west-2.api.aws | IPv4:<br />34.217.248.177<br />52.34.160.80<br />54.68.150.54<br />54.185.4.125<br />54.188.171.18<br />54.244.158.140<br />IPv6:<br />2600:1f14:278e:5700::/56 | 
| Asia Pacific (Mumbai) | IPv4:<br />drp-bom.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.ap-south-1.api.aws | IPv4:<br />13.127.57.82<br />13.234.250.73<br />IPv6:<br />2406:da1a:502:b800::/56 | 
| Asia Pacific (Seoul) | IPv4:<br />drp-icn.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.ap-northeast-2.api.aws | IPv4:<br />13.124.44.166<br />13.124.203.105<br />52.78.44.253<br />52.79.54.102<br />IPv6:<br />2406:da12:c8c:4900::/56 | 
| Asia Pacific (Singapore) | IPv4:<br />drp-sin.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.ap-southeast-1.api.aws | IPv4:<br />3.0.212.144<br />18.138.99.116<br />18.140.252.123<br />52.74.175.118<br />IPv6:<br />2406:da18:991:4a00::/56 | 
| Asia Pacific (Sydney) | IPv4:<br />drp-syd.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.ap-southeast-2.api.aws | IPv4:<br />3.24.11.127<br />13.237.232.125<br />IPv6:<br />2406:da1c:9b5:9d00::/56 | 
| Asia Pacific (Tokyo) | IPv4:<br />drp-nrt.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.ap-northeast-1.api.aws | IPv4:<br />18.178.102.247<br />54.64.174.128<br />IPv6:<br />2406:da14:785:5300::/56 | 
| Canada (Central) | IPv4:<br />drp-yul.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.ca-central-1.api.aws | IPv4:<br />52.60.69.16<br />52.60.80.237<br />52.60.173.117<br />52.60.201.0<br />IPv6:<br />2600:1f11:759:d900::/56 | 
| Europe (Frankfurt) | IPv4:<br />drp-fra.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.eu-central-1.api.aws | IPv4:<br />52.59.191.224<br />52.59.191.225<br />52.59.191.226<br />52.59.191.227<br />IPv6:<br />2a05:d014:b5c:500::/56 | 
| Europe (Ireland) | IPv4:<br />drp-dub.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.eu-west-1.api.aws | IPv4:<br />18.200.177.86<br />52.48.86.38<br />54.76.137.224<br />IPv6:<br />2a05:d018:10ca:f400::/56 | 
| Europe (London) | IPv4:<br />drp-lhr.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.eu-west-2.api.aws | IPv4:<br />35.176.62.54<br />35.177.255.44<br />52.56.46.102<br />52.56.111.36<br />IPv6:<br />2a05:d01c:263:f400::/56 | 
| Europe (Paris) | IPv4:<br />drp-cdg.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.eu-west-3.api.aws | IPv4:<br />51.17.52.90<br />51.17.109.231<br />51.16.190.43<br />IPv6:<br />2a05:d012:16:8600::/56 | 
| South America (São Paulo) | IPv4:<br />drp-gru.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.sa-east-1.api.aws | IPv4:<br />18.231.0.105<br />52.67.55.29<br />54.233.156.245<br />54.233.216.234<br />IPv6:<br />2600:1f1e:bbf:fa00::/56 | 
| Africa (Cape Town) | IPv4:<br />drp-cpt.amazonworkspaces.com/<br />IPv6:<br />drp-workspaces.af-south-1.api.aws | IPv4:<br />13.244.128.155<br />13.245.205.255<br />13.245.216.116<br />IPv6:<br />2406:da11:685:2400::/56 | 
| Israel (Tel Aviv) | IPv4:<br />drp-tlv.amazonworkspaces.com/<br />IPv6:<br />drp-workspaces.il-central-1.api.aws | IPv4:<br />51.17.52.90<br />51.17.109.231<br />51.16.190.43<br />IPv6:<br />2a05:d025:c78:fc00::/56 | 
| AWS GovCloud (US-West) | IPv4:<br />drp-pdt.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.us-gov-west-1.api.aws | IPv4:<br />52.61.60.65<br />52.61.65.14<br />52.61.88.170<br />52.61.137.87<br />52.61.155.110<br />52.222.20.88<br />IPv6:<br />2600:1f12:28f:af00::/56 | 
| AWS GovCloud (US-East) | IPv4:<br />drp-osu.amazonworkspaces.com<br />IPv6:<br />drp-workspaces.us-gov-east-1.api.aws | IPv4:<br />18.253.251.70<br />18.254.0.118<br />IPv6:<br />2600:1f15:a45:3e00::/56 | 

## PCoIP gateway servers
<a name="gateway_IP"></a>

WorkSpaces uses PCoIP to stream the desktop session to clients over port 4172. For its PCoIP gateway servers, WorkSpaces uses a small range of Amazon EC2 public IPv4 and IPv6 addresses. This enables you to set more finely grained firewall policies for devices that access WorkSpaces. Note that the WorkSpaces client prioritizes IPv6 connections when IPv6 is supported and gateways are reachable. If IPv6 is unavailable, it falls back to IPv4.


| Region | Region code | Public IP address range | 
| --- | --- | --- | 
| US East (N. Virginia) | us-east-1 | 3.217.228.0/22<br />3.235.112.0/21<br />52.23.61.0/24<br />52.23.62.0/24<br />2600:1f32:8000::/39  | 
| US West (Oregon) | us-west-2 | 35.80.88.0/21<br />44.234.54.0/23<br />54.244.46.0/23<br />2600:1f32:4000::/39  | 
| Asia Pacific (Mumbai) | ap-south-1 | 13.126.243.0/24<br />2406:da32:a000::/40 | 
| Asia Pacific (Seoul) | ap-northeast-2 | 3.34.37.0/24<br />3.34.38.0/23<br />13.124.247.0/24<br />2406:da32:2000::/40 | 
| Asia Pacific (Singapore) | ap-southeast-1 | 18.141.152.0/24<br />18.141.154.0/23<br />52.76.127.0/24<br />2406:da32:8000::/40 | 
| Asia Pacific (Sydney) | ap-southeast-2 | 3.25.43.0/24<br />3.25.44.0/23<br />54.153.254.0/24<br />2406:da32:c000::/40 | 
| Asia Pacific (Tokyo) | ap-northeast-1 | 18.180.178.0/24<br />18.180.180.0/23<br />54.250.251.0/24<br />2406:da32:4000::/40 | 
| Canada (Central) | ca-central-1 | 15.223.100.0/24<br />15.223.102.0/23<br />35.183.255.0/24<br />2600:1f32:1000::/40 | 
| Europe (Frankfurt) | eu-central-1 | 18.156.52.0/24<br />18.156.54.0/23<br />52.59.127.0/24<br />2a05:d032:4000::/40 | 
| Europe (Ireland) | eu-west-1 | 3.249.28.0/23<br />52.19.124.0/23<br />2a05:d032:8000::/40 | 
| Europe (London) | eu-west-2 | 18.132.21.0/24<br />18.132.22.0/23<br />35.176.32.0/24<br />2a05:d032:c000::/40 | 
| Europe (Paris) | eu-west-3 | 51.44.204.0/22 | 
| South America (São Paulo) | sa-east-1 | 18.230.103.0/24<br />18.230.104.0/23<br />54.233.204.0/24<br />2600:1f32:e000::/40 | 
| Africa (Cape Town) | af-south-1 | 13.246.120.0/22<br />2406:da32:1000::/40 | 
| Israel (Tel Aviv) | il-central-1 | 51.17.28.0/22<br />2a05:d032:5000::/40 | 
| AWS GovCloud (US-West) | us-gov-west-1 | 52.61.193.0/24<br />2600:1f32:2000::/40 | 
| AWS GovCloud (US-East) | us-gov-east-1 | 18.254.140.0/22<br />2600:1f32:5000::/40 | 

## DCV gateway servers
<a name="gateway_WSP"></a>

**Important**  
Starting in June 2020, WorkSpaces streams the desktop session for DCV WorkSpaces to clients over port 4195 instead of port 4172. If you want to use DCV WorkSpaces, make sure that port 4195 is open to traffic.

**Note**  
For non-BYOL WorkSpaces Pools, IP address ranges are not guaranteed. Instead, you must allowlist the DCV gateway domain names. For more information, see [DCV gateway domain names](#dns-wsp).

WorkSpaces uses a small range of Amazon EC2 public IPv4 and IPv6 addresses for its DCV gateway servers. This enables you to set more finely grained firewall policies for devices that access WorkSpaces. WorkSpaces use a separate range of public IPv4 addresses for the dedicated AWS Global Accelerator (AGA) endpoints. Make sure to configure your firewall policies to allowlist the IP ranges if you plan to enable AGA for your WorkSpaces. Note that the WorkSpaces client prioritizes IPv6 connections when IPv6 is supported and gateways are reachable. If IPv6 is unavailable, it falls back to IPv4.

If you use AGA with IPv6, allowlist the IPv6 CIDR ranges from the `GLOBALACCELERATOR` ranges. For more information, see [Location and IP address ranges of Global Accelerator Edge servers](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-ip-ranges.html) in the *AWS Global Accelerator Developer Guide*.


| Region | Region code | Public IP address range | 
| --- | --- | --- | 
| US East (N. Virginia) | us-east-1 |  +  3.227.4.0/22 <br />+  44.209.84.0/22 <br />+  93.77.138.0/24 (AGA endpoints) <br />+  93.77.139.0/24 (AGA endpoints) <br />+  2600:1f28:34c::/48   | 
| US East (Ohio) | us-east-2 |  +  3.146.84.0/22 <br />+  93.77.130.0/24 (AGA endpoints) <br />+  93.77.131.0/24 (AGA endpoints) <br />+  2600:1f26:28::/48   | 
| US West (Oregon) | us-west-2 |  +  34.223.96.0/22 <br />+  93.77.148.0/24 (AGA endpoints) <br />+  93.77.149.0/24 (AGA endpoints) <br />+  2600:1f24:34::/48   | 
| Asia Pacific (Mumbai) | ap-south-1 |  +  65.1.156.0/22 <br />+  93.77.142.0/24 (AGA endpoints) <br />+  93.77.143.0/24 (AGA endpoints) <br />+  2406:da2a:14::/48   | 
| Asia Pacific (Seoul) | ap-northeast-2 |  +  3.35.160.0/22 <br />+  93.77.156.0/24 (AGA endpoints) <br />+  93.77.157.0/24 (AGA endpoints) <br />+  2406:da22:4::/48   | 
| Asia Pacific (Singapore) | ap-southeast-1 |  +  13.212.132.0/22 <br />+  93.77.158.0/24 (AGA endpoints) <br />+  93.77.159.0/24 (AGA endpoints) <br />+  2406:da28:28::/48   | 
| Asia Pacific (Sydney) | ap-southeast-2 |  +  3.25.248.0/22 <br />+  93.77.150.0/24 (AGA endpoints) <br />+  93.77.151.0/24 (AGA endpoints) <br />+  2406:da2c:24::/48   | 
| Asia Pacific (Malaysia) | ap-southeast-5 |  +  43.217.232.0/22 <br />+  24.110.0.0/24 (AGA endpoints) <br />+  24.110.1.0/24 (AGA endpoints) <br />+  2406:da20:8018::/48   | 
| Asia Pacific (Tokyo) | ap-northeast-1 |  +  3.114.164.0/22 <br />+  93.77.134.0/24 (AGA endpoints) <br />+  93.77.135.0/24 (AGA endpoints) <br />+  2406:da24:28::/48   | 
| Canada (Central) | ca-central-1 |  +  3.97.20.0/22 <br />+  93.77.128.0/24 (AGA endpoints) <br />+  93.77.129.0/24 (AGA endpoints) <br />+  2600:1f21:8::/48   | 
| Europe (Frankfurt) | eu-central-1 |  +  18.192.216.0/22 <br />+  93.77.154.0/24 (AGA endpoints) <br />+  93.77.155.0/24 (AGA endpoints) <br />+  2a05:d024:18::/48   | 
| Europe (Ireland) | eu-west-1 |  +  3.248.176.0/22 <br />+  93.77.132.0/24 (AGA endpoints) <br />+  93.77.133.0/24 (AGA endpoints) <br />+  2a05:d028:40::/48   | 
| Europe (London) | eu-west-2 |  +  18.134.68.0/22 <br />+  93.77.140.0/24 (AGA endpoints) <br />+  93.77.141.0/24 (AGA endpoints) <br />+  2a05:d02c:8::/48   | 
| Europe (Paris) | eu-west-3 |  +  51.44.72.0/22 <br />+  93.77.144.0/24 (AGA endpoints) <br />+  93.77.145.0/24 (AGA endpoints) <br />+  2a05:d022:1c::/48   | 
| South America (São Paulo) | sa-east-1 |  +  15.228.64.0/22 <br />+  93.77.146.0/24 (AGA endpoints) <br />+  93.77.147.0/24 (AGA endpoints) <br />+  2600:1f2e:14::/48   | 
| Africa (Cape Town) | af-south-1 |  +  13.246.108.0/22 <br />+  93.77.136.0/24 (AGA endpoints) <br />+  93.77.137.0/24 (AGA endpoints) <br />+  2406:da21:c::/48   | 
| Israel (Tel Aviv) | il-central-1 |  +  51.17.72.0/22 <br />+  93.77.152.0/24 (AGA endpoints) <br />+  93.77.153.0/24 (AGA endpoints) <br />+  2a05:d025:1000::/48   | 
| AWS GovCloud (US-West) | us-gov-west-1 |  +  3.32.139.0/24 <br />+  3.30.129.0/24 <br />+  3.30.130.0/23 <br />+  2600:1f22:28::/48   | 
| AWS GovCloud (US-East) | us-gov-east-1 |  +  18.254.148.0/22 <br />+  2600:1f25:14::/48   | 

## DCV gateway domain names
<a name="dns-wsp"></a>

The following table lists the DCV gateway domain names. These domain names are the same whether or not your WorkSpaces use AWS Global Accelerator (AGA). The WorkSpaces client application must be able to reach these domains to connect to your DCV WorkSpaces.


| Region | Domain | 
| --- | --- | 
| US East (N. Virginia) | + \*.prod.us-east-1.highlander.aws.a2z.com<br />+ (FIPS) \*.wsp-fips.prod.us-east-1.highlander.aws.a2z.com | 
| US West (Oregon) | + \*.prod.us-west-2.highlander.aws.a2z.com<br />+ (FIPS) \*.wsp-fips.prod.us-west-2.highlander.aws.a2z.com | 
| Asia Pacific (Mumbai) | \*.prod.ap-south-1.highlander.aws.a2z.com | 
| Asia Pacific (Seoul) | \*.prod.ap-northeast-2.highlander.aws.a2z.com | 
| Asia Pacific (Singapore) | \*.prod.ap-southeast-1.highlander.aws.a2z.com | 
| Asia Pacific (Sydney) | \*.prod.ap-southeast-2.highlander.aws.a2z.com | 
| Asia Pacific (Tokyo) | \*.prod.ap-northeast-1.highlander.aws.a2z.com | 
| Canada (Central) | \*.prod.ca-central-1.highlander.aws.a2z.com | 
| Europe (Frankfurt) | \*.prod.eu-central-1.highlander.aws.a2z.com | 
| Europe (Ireland) | \*.prod.eu-west-1.highlander.aws.a2z.com | 
| Europe (London) | \*.prod.eu-west-2.highlander.aws.a2z.com | 
| Europe (Paris) | \*.prod.eu-west-3.highlander.aws.a2z.com | 
| South America (São Paulo) | \*.prod.sa-east-1.highlander.aws.a2z.com | 
| Africa (Cape Town) | \*.prod.af-south-1.highlander.aws.a2z.com | 
| Israel (Tel Aviv) | \*.prod.il-central-1.highlander.aws.a2z.com | 
| AWS GovCloud (US-West) | + \*.prod.us-gov-west-1.highlander.aws.a2z.com<br />+ (FIPS) \*.wsp-fips.prod.us-gov-west-1.highlander.aws.a2z.com | 
| AWS GovCloud (US-East) | + \*.prod.us-gov-east-1.highlander.aws.a2z.com<br />+ (FIPS) \*.wsp-fips.prod.us-gov-east-1.highlander.aws.a2z.com | 

## DCV PrivateLink domain names
<a name="dns-wsp-privatelink"></a>

If you use VPC endpoints for WorkSpaces streaming, the following domains must be allowed through your firewall or proxy. Replace <region> with your AWS Region (for example, us-east-1).


| DNS name type | Domain | 
| --- | --- | 
| Unique publicly resolvable DNS name | \*.prod.highlander.<region>.vpce.amazonaws.com | 
| Generic private DNS name | privatelink.prod.<region>.highlander.aws.a2z.com | 

## Network interfaces
<a name="network-interfaces"></a>

Each WorkSpace has the following network interfaces:
+ The primary network interface (eth1) provides connectivity to the resources within your VPC and on the internet, and is used to join the WorkSpace to the directory.
+ The management network interface (eth0) is connected to a secure WorkSpaces management network. It is used for interactive streaming of the WorkSpace desktop to WorkSpaces clients, and to allow WorkSpaces to manage the WorkSpace.

WorkSpaces selects the IP address for the management network interface from various address ranges, depending on the Region that the WorkSpaces are created in. When a directory is registered, WorkSpaces tests the VPC CIDR and the route tables in your VPC to determine if these address ranges create a conflict. If a conflict is found in all available address ranges in the Region, an error message is displayed and the directory is not registered. If you change the route tables in your VPC after the directory is registered, you might cause a conflict.

**Warning**  
Do not modify or delete any of the network interfaces that are attached to a WorkSpace. Doing so might cause the WorkSpace to become unreachable or lose internet access. For example, if you have [enabled automatic assignment of Elastic IP addresses](automatic-assignment.md) at the directory level, an [ Elastic IP address](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-eips.html) (from the Amazon-provided pool) is assigned to your WorkSpace when it is launched. However, if you associate an Elastic IP address that you own to a WorkSpace, and then you later disassociate that Elastic IP address from the WorkSpace, the WorkSpace loses its public IP address, and it doesn't automatically get a new one from the Amazon-provided pool.  
To associate a new public IP address from the Amazon-provided pool with the WorkSpace, you must [rebuild the WorkSpace](rebuild-workspace.md). If you don't want to rebuild the WorkSpace, you must associate another Elastic IP address that you own to the WorkSpace.

### Management interface IP ranges
<a name="management-ip-ranges"></a>

The following table lists the IP address ranges used for the management network interface.

**Note**  
**If you're using Bring Your Own License (BYOL) Windows WorkSpaces**, the IP address ranges in the following table do not apply. Instead, BYOL WorkSpaces use the 54.239.224.0/20 IP address range for management interface traffic in all AWS Regions. BYOL WorkSpaces use this range in addition to the /16 CIDR block that you select for management traffic.
**If you're using DCV WorkSpaces**, the DCV gateway servers connect to the management network interface from IP addresses in the 10.0.0.0/8 range. In the AWS GovCloud (US-West) Region, they also use the 192.169.0.0/16 range. Each WorkSpace uses a smaller CIDR block within the 10.0.0.0/8 range, and you can't determine that block in advance. This CIDR block isn't part of the management network assigned to the WorkSpace. Traffic that you send from the WorkSpace to your own networks uses the primary network interface (eth1). If your networks use addresses within the 10.0.0.0/8 range, contact AWS Support to confirm the CIDR block that the DCV gateways use for your WorkSpace.


| Region | IP address range | 
| --- | --- | 
| US East (N. Virginia) | PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, 198.19.0.0/16 | 
| US West (Oregon) | PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, and 198.19.0.0/16 | 
| Asia Pacific (Mumbai) | PCoIP/DCV: 192.168.0.0/16 | 
| Asia Pacific (Seoul) | PCoIP/DCV: 198.19.0.0/16 | 
| Asia Pacific (Singapore) | PCoIP/DCV: 198.19.0.0/16 | 
| Asia Pacific (Sydney) | PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, and 198.19.0.0/16 | 
| Asia Pacific (Tokyo) | PCoIP/DCV: 198.19.0.0/16 | 
| Canada (Central) | PCoIP/DCV: 198.19.0.0/16 | 
| Europe (Frankfurt) | PCoIP/DCV: 198.19.0.0/16 | 
| Europe (Ireland) | PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, and 198.19.0.0/16 | 
| Europe (London) | PCoIP/DCV: 198.19.0.0/16 | 
| Europe (Paris) | PCoIP/DCV: 198.19.0.0/16 | 
| South America (São Paulo) | PCoIP/DCV: 198.19.0.0/16 | 
| Africa (Cape Town) | PCoIP/DCV: 172.31.0.0/16 and 198.19.0.0/16 | 
| Israel (Tel Aviv) | PCoIP/DCV: 198.19.0.0/16 | 
| AWS GovCloud (US-West) | PCoIP/DCV: 198.19.0.0/16 | 
| AWS GovCloud (US-East) | PCoIP/DCV: 198.19.0.0/16 | 

### Management interface ports
<a name="management_ports"></a>

The following ports must be open on the management network interface of all WorkSpaces:
+ Inbound TCP on port 4172. This is used for establishment of the streaming connection on the PCoIP protocol.
+ Inbound UDP on port 4172. This is used for streaming user input on the PCoIP protocol.
+ Inbound TCP on port 4489. This is used for access using the web client.
+ Inbound TCP on port 8200. This is used for management and configuration of the WorkSpace.
+ Inbound TCP on ports 8201-8250. These ports are used for establishment of the streaming connection and for streaming user input on the DCV protocol.
+ Inbound UDP on port 8220. This port is used for establishment of the streaming connection and for streaming user input on the DCV protocol.
+ Outbound TCP on ports 8443 and 9997. This is used for access using the web client.
+ Outbound UDP on ports 3478, 4172, and 4195. This is used for access using the web client.
+ Outbound TCP on port 80, as defined in [ Management interface IP ranges](https://docs.aws.amazon.com/workspaces/latest/adminguide/workspaces-port-requirements.html#management-ip-ranges), to IP address 169.254.169.254 for access to the EC2 metadata service. Any HTTP proxy assigned to your WorkSpaces must also exclude 169.254.169.254.
+ Outbound TCP on port 1688 to IP addresses 169.254.169.250 and 169.254.169.251 to allow access to Microsoft KMS for Windows activation for WorkSpaces that are based on public bundles. If you're using Bring Your Own License (BYOL) Windows WorkSpaces, you must allow access to your own KMS servers for Windows activation.
+ Outbound TCP on port 1688 to IP address 54.239.236.220 to allow access to Microsoft KMS for Office activation for BYOL WorkSpaces.

  If you're using Office through one of the WorkSpaces public bundles, the IP address for Microsoft KMS for Office activation varies. To determine that IP address, find the IP address for the management interface of the WorkSpace, and then replace the last two octets with `64.250`. For example, if the IP address of the management interface is 192.168.3.5, the IP address for Microsoft KMS Office activation is 192.168.64.250.
+ Outbound TCP to IP address 127.0.0.2 for DCV WorkSpaces when the WorkSpace host is configured to use a proxy server.
+ Communications originating from loopback address 127.0.0.1.

Under normal circumstances, the WorkSpaces service configures these ports for your WorkSpaces. If any security or firewall software is installed on a WorkSpace that blocks any of these ports, the WorkSpace might not function correctly or might be unreachable.

Using VPN software inside a WorkSpace isn't recommended. VPN software can change the network configuration of the WorkSpace and interfere with management traffic, which can cause the WorkSpace to become unhealthy or lose connection.

### Primary interface ports
<a name="primary_ports"></a>

No matter which type of directory you have, the following ports must be open on the primary network interface of all WorkSpaces:
+ For internet connectivity, the following ports must be open outbound to all destinations and inbound from the WorkSpaces VPC. You need to add these manually to the security group for your WorkSpaces if you want them to have internet access.
  + TCP 80 (HTTP)
  + TCP 443 (HTTPS)
+ To communicate with the directory controllers, the following ports must be open between your WorkSpaces VPC and your directory controllers. For a Simple AD directory, the security group created by Directory Service will have these ports configured correctly. For an AD Connector directory, you might need to adjust the default security group for the VPC to open these ports.
  + TCP/UDP 53 - DNS
  + TCP/UDP 88 - Kerberos authentication
  + UDP 123 - NTP
  + TCP 135 - RPC
  + UDP 137-138 - Netlogon
  + TCP 139 - Netlogon
  + TCP/UDP 389 - LDAP
  + TCP/UDP 445 - SMB
  + TCP/UDP 464 - kpasswd
  + TCP/UDP 636 - LDAPS (LDAP over TLS/SSL)
  + TCP 1024-65535 - Dynamic ports for RPC
  + TCP 3268-3269 - Global Catalog

  If any security or firewall software is installed on a WorkSpace that blocks any of these ports, the WorkSpace might not function correctly or might be unreachable.

## IP address and port requirements by Region
<a name="ip-address-regions"></a>

### US East (N. Virginia)
<a name="us-east"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.us-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.us-east-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.us-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.us-east-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  US East (N. Virginia) — https://d2h1yryv1jxiq.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  US East (N. Virginia) — https://d32i4gd7pg4909.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.us-east-1.signin.aws<br />+ https://smartcard.us-east-1.apps.signin.aws  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://us-east-1.signin.aws<br />+ https://us-east-1.signin.aws.amazon.com<br />+ https://us-east-1.sso.signin.aws<br />+ https://us-east-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.us-east-1.amazonaws.com<br />+ https://ws-broker-service-fips.us-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.us-east-1.api.aws<br />+ https://ws-broker-service-fips.us-east-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.us-east-1.amazonaws.com<br />+ https://workspaces-fips.us-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.us-east-1.api.aws<br />+ https://workspaces-fips.us-east-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.us-east-1.amazonaws.com/v1/report-heartbeat<br />+ https://euc-sso-sm-fips.us-east-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.us-east-1.amazonaws.com<br />+ https://skylight-cm-fips.us-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.us-east-1.api.aws<br />+ https://skylight-cm-fips.us-east-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.us-east-1.rdn.amazonaws.com | 
| Health check hostname | drp-iad.amazonworkspaces.com | 
| Health check IP addresses |  + 3.209.215.252<br />+ 3.212.50.30<br />+ 3.225.55.35<br />+ 3.226.24.234<br />+ 34.200.29.95<br />+ 52.200.219.150 | 
| PCoIP gateway servers public IP address ranges |  + 3.217.228.0/22<br />+ 3.235.112.0/21<br />+ 52.23.61.0/24<br />+ 52.23.62.0/24 | 
| DCV gateway servers IP address range |  + 3.227.4.0/22<br />+ 44.209.84.0/22  | 
| DCV gateway domain name | \*.prod.us-east-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, 198.19.0.0/16 | 

### US West (Oregon)
<a name="us-west"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.us-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.us-west-2.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.us-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.us-west-2.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  US West (Oregon) — https://d1fq42e1gi7rtq.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  US West (Oregon) — https://d18af777lco7lp.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.us-west-2.signin.aws<br />+ https://smartcard.us-west-2.apps.signin.aws  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://us-west-2.signin.aws<br />+ https://us-west-2.signin.aws.amazon.com<br />+ https://us-west-2.sso.signin.aws<br />+ https://us-west-2.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.us-west-2.amazonaws.com<br />+ https://ws-broker-service-fips.us-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.us-west-2.api.aws<br />+ https://ws-broker-service-fips.us-west-2.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.us-west-2.amazonaws.com<br />+ https://workspaces-fips.us-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.us-west-2.api.aws<br />+ https://workspaces-fips.us-west-2.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.us-west-2.amazonaws.com/v1/report-heartbeat<br />+ https://euc-sso-sm-fips.us-west-2.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.us-west-2.amazonaws.com<br />+ https://skylight-cm-fips.us-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.us-west-2.api.aws<br />+ https://skylight-cm-fips.us-west-2.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.us-west-2.rdn.amazonaws.com | 
| Health check hostname | drp-pdx.amazonworkspaces.com | 
| Health check IP addresses |  + 34.217.248.177<br />+ 52.34.160.80<br />+ 54.68.150.54<br />+ 54.185.4.125<br />+ 54.188.171.18<br />+ 54.244.158.140 | 
| PCoIP gateway servers public IP address ranges |  + 35.80.88.0/21<br />+ 44.234.54.0/23<br />+ 54.244.46.0/23 | 
| DCV gateway servers IP address range | 34.223.96.0/22 | 
| DCV gateway domain name | \*.prod.us-west-2.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, 198.19.0.0/16 | 

### Asia Pacific (Mumbai)
<a name="ap-south"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.ap-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.ap-south-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.ap-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.ap-south-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Asia Pacific (Mumbai) — https://d1ctsk4u02kky7.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Asia Pacific (Mumbai) — https://d78hovzzqqtsb.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://ap-south-1.signin.aws<br />+ https://ap-south-1.signin.aws.amazon.com<br />+ https://ap-south-1.sso.signin.aws<br />+ https://ap-south-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.ap-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.ap-south-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.ap-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.ap-south-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.ap-south-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.ap-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.ap-south-1.api.aws | 
| Web Access TURN Servers for PCoIP | Web Access isn't currently available in the Asia Pacific (Mumbai) Region. | 
| Health check hostname | drp-bom.amazonworkspaces.com | 
| Health check IP addresses |  + 13.127.57.82<br />+ 13.234.250.73 | 
| PCoIP gateway servers public IP address ranges | 13.126.243.0/24 | 
| DCV gateway servers IP address range | 65.1.156.0/22 | 
| DCV gateway domain name | \*.prod.ap-south-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 192.168.0.0/16 | 

### Asia Pacific (Seoul)
<a name="ap-northeast-2"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Device Metrics (for 1.0\+ and 2.0\+ WorkSpaces client applications) | https://device-metrics-us-2.amazon.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.ap-northeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.ap-northeast-2.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.ap-northeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.ap-northeast-2.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Asia Pacific (Seoul) — https://dyoj3cw6iktvg.cloudfront.net  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Asia Pacific (Seoul) — https://dtyv4uwoh7ynt.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://ap-northeast-2.signin.aws<br />+ https://ap-northeast-2.signin.aws.amazon.com<br />+ https://ap-northeast-2.sso.signin.aws<br />+ https://ap-northeast-2.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.ap-northeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.ap-northeast-2.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.ap-northeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.ap-northeast-2.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.ap-northeast-2.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.ap-northeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.ap-northeast-2.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.ap-northeast-2.rdn.amazonaws.com | 
| Health check hostname | drp-icn.amazonworkspaces.com | 
| Health check IP addresses |  + 13.124.44.166<br />+ 13.124.203.105<br />+ 52.78.44.253<br />+ 52.79.54.102 | 
| PCoIP gateway servers public IP address ranges |  + 3.34.37.0/24<br />+ 3.34.38.0/23<br />+ 13.124.247.0/24 | 
| DCV gateway servers IP address range | 3.35.160.0/22 | 
| DCV gateway domain name | \*.prod.ap-northeast-2.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 198.19.0.0/16 | 

### Asia Pacific (Singapore)
<a name="ap-southeast-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.ap-southeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.ap-southeast-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.ap-southeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.ap-southeast-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Asia Pacific (Singapore) — https://d1525ef92caquk.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Asia Pacific (Singapore) — https://d3qzmd7y07pz0i.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://ap-southeast-1.signin.aws<br />+ https://ap-southeast-1.signin.aws.amazon.com<br />+ https://ap-southeast-1.sso.signin.aws<br />+ https://ap-southeast-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.ap-southeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.ap-southeast-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.ap-southeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.ap-southeast-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.ap-southeast-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.ap-southeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.ap-southeast-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.ap-southeast-1.rdn.amazonaws.com | 
| Health check hostname | drp-sin.amazonworkspaces.com | 
| Health check IP addresses |  + 3.0.212.144<br />+ 18.138.99.116<br />+ 18.140.252.123<br />+ 52.74.175.118 | 
| PCoIP gateway servers public IP address ranges |  + 18.141.152.0/24<br />+ 18.141.154.0/23<br />+ 52.76.127.0/24 | 
| DCV gateway servers IP address range | 13.212.132.0/22 | 
| DCV gateway domain name | \*.prod.ap-southeast-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 198.19.0.0/16 | 

### Asia Pacific (Sydney)
<a name="ap-southeast-2"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.ap-southeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.ap-southeast-2.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.ap-southeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.ap-southeast-2.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Asia Pacific (Sydney) — https://dodwxjr2amr8p.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Asia Pacific (Sydney) — https://dwcpoxuuza83q.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.ap-southeast-2.signin.aws<br />+ https://smartcard.ap-southeast-2.apps.signin.aws  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://ap-southeast-2.signin.aws<br />+ https://ap-southeast-2.signin.aws.amazon.com<br />+ https://ap-southeast-2.sso.signin.aws<br />+ https://ap-southeast-2.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.ap-southeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.ap-southeast-2.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.ap-southeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.ap-southeast-2.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.ap-southeast-2.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.ap-southeast-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.ap-southeast-2.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.ap-southeast-2.rdn.amazonaws.com | 
| Health check hostname | drp-syd.amazonworkspaces.com | 
| Health check IP addresses |  + 3.24.11.127<br />+ 13.237.232.125 | 
| PCoIP gateway servers public IP address ranges |  + 3.25.43.0/24<br />+ 3.25.44.0/23<br />+ 54.153.254.0/24 | 
| DCV gateway servers IP address range | 3.25.248.0/22 | 
| DCV gateway domain name | \*.prod.ap-southeast-2.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, and 198.19.0.0/16 | 

### Asia Pacific (Tokyo)
<a name="ap-northeast-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.ap-northeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.ap-northeast-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.ap-northeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.ap-northeast-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Asia Pacific (Tokyo) — https://d3v7kcib8ir2e1.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Asia Pacific (Tokyo) — https://d2c2t8mxjhq5z1.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.ap-northeast-1.signin.aws<br />+ https://smartcard.ap-northeast-1.apps.signin.aws  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://ap-northeast-1.signin.aws<br />+ https://ap-northeast-1.signin.aws.amazon.com<br />+ https://ap-northeast-1.sso.signin.aws<br />+ https://ap-northeast-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.ap-northeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.ap-northeast-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.ap-northeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.ap-northeast-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.ap-northeast-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.ap-northeast-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.ap-northeast-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.ap-northeast-1.rdn.amazonaws.com | 
| Health check hostname | drp-nrt.amazonworkspaces.com | 
| Health check IP addresses |  + 18.178.102.247<br />+ 54.64.174.128 | 
| PCoIP gateway servers public IP address ranges |  + 18.180.178.0/24<br />+ 18.180.180.0/23<br />+ 54.250.251.0/24 | 
| DCV gateway servers IP address range | 3.114.164.0/22 | 
| DCV gateway domain name | \*.prod.ap-northeast-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 198.19.0.0/16 | 

### Canada (Central)
<a name="ca-central-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.ca-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.ca-central-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.ca-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.ca-central-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Canada (Central) — https://d1ebdk07rro1qy.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Canada (Central) — https://d2wfbsypmqjmog.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://ca-central-1.signin.aws<br />+ https://ca-central-1.signin.aws.amazon.com<br />+ https://ca-central-1.sso.signin.aws<br />+ https://ca-central-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.ca-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.ca-central-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.ca-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.ca-central-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.ca-central-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.ca-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.ca-central-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.ca-central-1.rdn.amazonaws.com | 
| Health check hostname | drp-yul.amazonworkspaces.com | 
| Health check IP addresses |  + 52.60.69.16<br />+ 52.60.80.237<br />+ 52.60.173.117<br />+ 52.60.201.0 | 
| PCoIP gateway servers public IP address ranges |  + 15.223.100.0/24<br />+ 15.223.102.0/23<br />+ 35.183.255.0/24 | 
| DCV gateway servers IP address range | 3.97.20.0/22 | 
| DCV gateway domain name | \*.prod.ca-central-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 198.19.0.0/16 | 

### Europe (Frankfurt)
<a name="eu-central-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.eu-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.eu-central-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.eu-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.eu-central-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Europe (Frankfurt) — https://d39q4y7cndearu.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Europe (Frankfurt) — https://d1whcm49570jjw.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://eu-central-1.signin.aws<br />+ https://eu-central-1.signin.aws.amazon.com<br />+ https://eu-central-1.sso.signin.aws<br />+ https://eu-central-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.eu-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.eu-central-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.eu-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.eu-central-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.eu-central-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.eu-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.eu-central-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.eu-central-1.rdn.amazonaws.com | 
| Health check hostname | drp-fra.amazonworkspaces.com | 
| Health check IP addresses |  + 52.59.191.224<br />+ 52.59.191.225<br />+ 52.59.191.226<br />+ 52.59.191.227 | 
| PCoIP gateway servers public IP address ranges |  + 18.156.52.0/24<br />+ 18.156.54.0/23<br />+ 52.59.127.0/24 | 
| DCV gateway servers IP address range | 18.192.216.0/22 | 
| DCV gateway domain name | \*.prod.eu-central-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 198.19.0.0/16 | 

### Europe (Ireland)
<a name="eu-west-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.eu-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.eu-west-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.eu-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.eu-west-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Europe (Ireland) — https://d2127w6wvrc6l3.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Europe (Ireland) — https://d3pgffbf39h4k4.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.eu-west-1.signin.aws<br />+ https://smartcard.eu-west-1.apps.signin.aws  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://eu-west-1.signin.aws<br />+ https://eu-west-1.signin.aws.amazon.com<br />+ https://eu-west-1.sso.signin.aws<br />+ https://eu-west-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.eu-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.eu-west-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.eu-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.eu-west-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.eu-west-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.eu-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.eu-west-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.eu-west-1.rdn.amazonaws.com | 
| Health check hostname | drp-dub.amazonworkspaces.com | 
| Health check IP addresses |  + 18.200.177.86<br />+ 52.48.86.38<br />+ 54.76.137.224 | 
| PCoIP gateway servers public IP address ranges |  + 3.249.28.0/23<br />+ 52.19.124.0/23 | 
| DCV gateway servers IP address range | 3.248.176.0/22 | 
| DCV gateway domain name | \*.prod.eu-west-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + PCoIP/DCV: 172.31.0.0/16, 192.168.0.0/16, and 198.19.0.0/16 | 

### Europe (London)
<a name="eu-west-2"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.eu-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.eu-west-2.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.eu-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.eu-west-2.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Europe (London) — https://df4ahgpxbxqy2.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Europe (London) — https://d16q6638mh01s7.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://eu-west-2.signin.aws<br />+ https://eu-west-2.signin.aws.amazon.com<br />+ https://eu-west-2.sso.signin.aws<br />+ https://eu-west-2.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.eu-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.eu-west-2.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.eu-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.eu-west-2.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.eu-west-2.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.eu-west-2.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.eu-west-2.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.eu-west-2.rdn.amazonaws.com | 
| Health check hostname | drp-lhr.amazonworkspaces.com | 
| Health check IP addresses |  + 35.176.62.54<br />+ 35.177.255.44<br />+ 52.56.46.102<br />+ 52.56.111.36 | 
| PCoIP gateway servers public IP address ranges |  + 18.132.21.0/24<br />+ 18.132.22.0/23<br />+ 35.176.32.0/24 | 
| DCV gateway servers IP address range | 18.134.68.0/22 | 
| DCV gateway domain name | \*.prod.eu-west-2.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 198.19.0.0/16 | 

### Europe (Paris)
<a name="eu-west-3"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/Client  | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.eu-west-3.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.eu-west-3.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.eu-west-3.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.eu-west-3.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Europe (Paris) — https://d24tzz516n675d.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Europe (Paris) — https://d2lc8jazaf6zm5.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://eu-west-3.signin.aws<br />+ https://eu-west-3.signin.aws.amazon.com<br />+ https://eu-west-3.sso.signin.aws<br />+ https://eu-west-3.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.eu-west-3.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.eu-west-3.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.eu-west-3.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.eu-west-3.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.eu-west-3.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.eu-west-3.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.eu-west-3.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.eu-west-3.rdn.amazonaws.com | 
| Health check hostname | drp-cdg.amazonworkspaces.com | 
| Health check IP addresses |  + 51.17.52.90<br />+ 51.17.109.231<br />+ 51.16.190.43 | 
| PCoIP gateway servers public IP address ranges |  + 51.44.204.0/22 <br />2a05:d032:2000::/40 | 
| DCV gateway servers IP address range |  51.17.72.0/22 | 
| DCV gateway domain name | \*.prod.eu-west-3.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 198.19.0.0/16 | 

### South America (São Paulo)
<a name="sa-east-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.sa-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.sa-east-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.sa-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.sa-east-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  South America (São Paulo) — https://d2nezqurrjvain.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  South America (São Paulo) — https://d2lh2qc5bdoq4b.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://sa-east-1.signin.aws<br />+ https://sa-east-1.signin.aws.amazon.com<br />+ https://sa-east-1.sso.signin.aws<br />+ https://sa-east-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.sa-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.sa-east-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.sa-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.sa-east-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.sa-east-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.sa-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.sa-east-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.sa-east-1.rdn.amazonaws.com | 
| Health check hostname | drp-gru.amazonworkspaces.com | 
| Health check IP addresses |  + 18.231.0.105<br />+ 52.67.55.29<br />+ 54.233.156.245<br />+ 54.233.216.234 | 
| PCoIP gateway servers public IP address ranges |  + 18.230.103.0/24<br />+ 18.230.104.0/23<br />+ 54.233.204.0/24 | 
| DCV gateway servers IP address range | 15.228.64.0/22 | 
| DCV gateway domain name | \*.prod.sa-east-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 198.19.0.0/16 | 

### Africa (Cape Town)
<a name="af-south-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.af-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.af-south-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.af-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.af-south-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Africa (Cape Town) — https://dr6ry0pwaoy23.cloudfront.net  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Africa (Cape Town) — https://di5ygl2cs0mrh.cloudfront.net/   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://af-south-1.signin.aws<br />+ https://af-south-1.signin.aws.amazon.com<br />+ https://af-south-1.sso.signin.aws<br />+ https://af-south-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.af-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.af-south-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.af-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.af-south-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.af-south-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.af-south-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.af-south-1.api.aws | 
| Health check hostname | drp-cpt.amazonworkspaces.com | 
| Health check IP addresses |  + 18.231.0.105<br />+ 52.67.55.29<br />+ 54.233.156.245<br />+ 54.233.216.234 | 
| PCoIP gateway servers public IP address ranges |  + 13.246.120.0/22 | 
| DCV gateway servers IP address range | 15.228.64.0/22 | 
| DCV gateway domain name | \*.prod.af-south-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 172.31.0.0/16 and 198.19.0.0/16 | 

### Israel (Tel Aviv)
<a name="il-central-1"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://d2td7dqidlhjx7.cloudfront.net/ | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.il-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.il-central-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.il-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.il-central-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://d21ui22avrxoh6.cloudfront.net/prod/<region>/<directory ID>  <br />+  Legacy — https://d1cbg795sa4g1u.cloudfront.net/prod/<region>/<directory ID> <br />+  Israel (Tel Aviv) — https://d2kmf63k5sit88.cloudfront.net/  <br />+  https://d3s98kk2h6f4oh.cloudfront.net/ <br />+  https://dyqsoz7pkju4e.cloudfront.net/  <br />+  Israel (Tel Aviv) — https://d1a3pnge9on3sx.cloudfront.net   | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://il-central-1.signin.aws<br />+ https://il-central-1.signin.aws.amazon.com<br />+ https://il-central-1.sso.signin.aws<br />+ https://il-central-1.apps.signin.aws<br />https://{{access-alias}}.awsapps.com/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.il-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.il-central-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.il-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.il-central-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.il-central-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.il-central-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.il-central-1.api.aws | 
| Web Access TURN Servers for PCoIP | Server:<br />+ turn:\*.il-central-1.rdn.amazonaws.com | 
| Health check hostname | drp-tlv.amazonworkspaces.com | 
| Health check IP addresses |  + 51.17.52.90<br />+ 51.17.109.231<br />+ 51.16.190.43 | 
| PCoIP gateway servers public IP address ranges |  + 51.17.28.0/22 | 
| DCV gateway servers IP address range | 51.17.72.0/22 | 
| DCV gateway domain name | \*.prod.il-central-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 198.19.0.0/16 | 

### AWS GovCloud (US-West) Region
<a name="govcloud-west-region"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://s3.amazonaws.com/workspaces-client-updates/prod/pdt/windows/WorkSpacesAppCast.xml | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.us-gov-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.us-gov-west-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.us-gov-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.us-gov-west-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://s3.amazonaws.com/workspaces-client-properties/prod/pdt/<directory ID>  <br />+ https://workspace-client-assets-pdt.s3-us-gov-west-1.amazonaws.com <br />+ https://s3.amazonaws.com/workspaces-clients-css/workspaces\_v2.css <br />+ Not applicable  | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.us-gov-west-1.signin-fips.amazonaws-us-gov.com<br />+ https://smartcard.us-gov-west-1.apps.signin.aws-us-gov.com<br />+ https://smartcard.signin.amazonaws-us-gov.com  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://us-gov-west-1.signin-fips.amazonaws-us-gov.com<br />+ https://us-gov-west-1.apps.signin.aws-us-gov.com<br />+ https://signin.amazonaws-us-gov.com<br />https://login.us-gov-home.awsapps.com/directory/{{access-alias}}/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.us-gov-west-1.amazonaws.com<br />+ https://ws-broker-service-fips.us-gov-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.us-gov-west-1.api.aws<br />+ https://ws-broker-service-fips.us-gov-west-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.us-gov-west-1.amazonaws.com<br />+ https://workspaces-fips.us-gov-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.us-gov-west-1.api.aws<br />+ https://workspaces-fips.us-gov-west-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.us-gov-west-1.amazonaws.com/v1/report-heartbeat<br />+ https://euc-sso-sm-fips.us-gov-west-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.us-gov-west-1.amazonaws.com<br />+ https://skylight-cm-fips.us-gov-west-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.us-gov-west-1.api.aws<br />+ https://skylight-cm-fips.us-gov-west-1.api.aws | 
| Health check hostname | drp-pdt.amazonworkspaces.com | 
| Health check IP addresses |  + 52.61.60.65<br />+ 52.61.65.14<br />+ 52.61.88.170<br />+ 52.61.137.87<br />+ 52.61.155.110<br />+ 52.222.20.88 | 
| PCoIP gateway servers public IP address ranges |  + 52.61.193.0/24 | 
| DCV gateway servers IP address range | + 3.32.139.0/24<br />+ 3.30.129.0/24<br />+ 3.30.130.0/23 | 
| DCV gateway domain name | \*.prod.us-gov-west-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 198.19.0.0/16 | 

### AWS GovCloud (US-East) Region
<a name="govcloud-east-region"></a>


**Domains and IP addresses to add to your allow list**  

| Category | Details | 
| --- | --- | 
| CAPTCHA | https://opfcaptcha-prod.s3.amazonaws.com/ | 
| Client Auto-update | https://s3.amazonaws.com/workspaces-client-updates/prod/osu/windows/WorkSpacesAppCast.xml | 
| Connectivity Check | https://connectivity.amazonworkspaces.com/ | 
| Client Metrics (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://skylight-client-ds.us-gov-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-client-ds.us-gov-east-1.api.aws | 
| Dynamic Messaging Service (for 3.0\+ WorkSpaces client applications) | Domains (IPv4):<br />+ https://ws-client-service.us-gov-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-client-service.us-gov-east-1.api.aws | 
| Directory Settings |  +  https://d32i4gd7pg4909.cloudfront.net/prod/<region>/<directory ID>  <br />+  https://d32i4gd7pg4909.cloudfront.net/  <br />+  https://s3.amazonaws.com/workspaces-client-properties/prod/osu/<directory ID>  <br />+ https://workspace-client-assets-pdt.s3-us-gov-east-1.amazonaws.com <br />+ https://s3.amazonaws.com/workspaces-clients-css/workspaces\_v2.css <br />+ Not applicable  | 
| Forrester Log Service  | https://fls-na.amazon.com/ | 
| Health Check (DRP) Servers | [Health check servers](#health_check) | 
| Pre-session Smart Card Authentication Endpoints |  + https://smartcard.us-gov-east-1.signin-fips.amazonaws-us-gov.com<br />+ https://smartcard.us-gov-east-1.apps.signin-fips.amazonaws-us-gov.com<br />+ https://smartcard.signin.amazonaws-us-gov.com  | 
| Registration Dependency (for Web Access and Teradici PCoIP Zero Clients) | https://s3.amazonaws.com | 
| User Login Pages | + https://us-gov-east-1.signin-fips.amazonaws-us-gov.com<br />+ https://us-gov-east-1.sso.signin-fips.aws-us-gov.com<br />+ https://us-gov-east-1.apps.signin-fips.aws-us-gov.com<br />+ https://signin.amazonaws-us-gov.com<br />https://login.us-gov-home.awsapps.com/directory/{{access-alias}}/ (where {{access-alias}} is your directory's access URL alias, or the directory ID if you didn't create an alias) | 
| WS Broker | Domains (IPv4):<br />+ https://ws-broker-service.us-gov-east-1.amazonaws.com<br />+ https://ws-broker-service-fips.us-gov-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://ws-broker-service.us-gov-east-1.api.aws<br />+ https://ws-broker-service-fips.us-gov-east-1.api.aws | 
| WorkSpaces API Endpoints | Domains (IPv4):<br />+ https://workspaces.us-gov-east-1.amazonaws.com<br />+ https://workspaces-fips.us-gov-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://workspaces.us-gov-east-1.api.aws<br />+ https://workspaces-fips.us-gov-east-1.api.aws | 
| WorkSpaces Endpoints for SAML Single Sign-On (SSO) | Domains (IPv4):<br />+ https://euc-sso-sm.us-gov-east-1.amazonaws.com/v1/report-heartbeat<br />+ https://euc-sso-sm-fips.us-gov-east-1.amazonaws.com/v1/report-heartbeat | 
| Session Broker (PCM) | Domains (IPv4):<br />+ https://skylight-cm.us-gov-east-1.amazonaws.com<br />+ https://skylight-cm-fips.us-gov-east-1.amazonaws.com<br />Domains (IPv6):<br />+ https://skylight-cm.us-gov-east-1.api.aws<br />+ https://skylight-cm-fips.us-gov-east-1.api.aws | 
| Health check hostname | drp-osu.amazonworkspaces.com | 
| Health check IP addresses |  + 18.253.251.70<br />+ 18.254.0.118 | 
| PCoIP gateway servers public IP address ranges |  + 18.254.140.0/22 | 
| DCV gateway servers IP address range | 18.254.148.0/22 | 
| DCV gateway domain name | \*.prod.us-gov-east-1.highlander.aws.a2z.com | 
| Management interface IP address ranges |  + 198.19.0.0/16 | 