

# Onboarding and traffic ramp best practices

A new RTB Fabric gateway starts at a default capacity and scales as traffic arrives. Scaling takes time. If traffic arrives faster than the gateway can scale, requests time out, or the gateway resets new connections until scaling completes. Plan every significant traffic increase, and warm the gateway gradually. If you need to ramp faster than the gateway can warm up on its own, coordinate the ramp with AWS in advance.

## Before you send traffic
<a name="best-practices-traffic-ramp-before"></a>

Complete the following steps before you send production traffic:

1. **Confirm AWS Region availability** – Make sure that RTB Fabric is available in the AWS Region that you plan to use. Run your bidders in the same Region as the gateway.

1. **Request quotas first** – Before you create gateways or schedule any traffic, request every quota that your peak traffic needs. This includes transactions per second (TPS) per link, links per gateway, number of gateways, and Availability Zones per gateway. Increases can take several business days. Wait for confirmation that they're in effect. For more information about quota requests, see [Request quotas before you start onboarding](best-practices-quotas.md#best-practices-quotas-before-onboarding).

1. **Validate each link** – When a link is `ACTIVE`, send a test request to it, and make sure that you get the response that you expect. Supply an OpenRTB payload to validate the request end to end, or an empty body to test connectivity. In the following command, replace `<bid-request-json>` with your payload, `<gateway-id>` with the ID of your gateway, `<account-id>` with your AWS account ID, `<region>` with the Region of the gateway, and `<link-id>` with the ID of your link.

   ```
   curl -X POST -H "Content-Type: application/json" -d '<bid-request-json>' \
     "https://<gateway-id>.<account-id>.gateway.rtbfabric.<region>.amazonaws.com/link/<link-id>"
   ```

   For more information about testing a link, see [Testing and using links](testing-and-using-links.md). Then send a small number of real bid requests, and make sure that the responses are valid. Allow for provisioning time:
   + Gateways stay in `Activating` for 20–40 minutes.
   + The first outbound external link on a gateway can take up to 45 minutes to become active.

1. **Verify behavior at low volume** – Complete the following checks:
   + Requesters: Verify DNS re-resolution and spread across addresses. For more information about DNS checks, see [Verify DNS behavior before you scale](best-practices-dns.md#best-practices-dns-verify).
   + Requesters: Verify connection reuse and requests per connection. For more information about connection reuse, see [Connection management best practices](best-practices-connections.md).
   + Responders: Verify even distribution across your bidders and Availability Zones.

1. **Set up monitoring and alarms** – Do this before the first ramp step, not after. For more information about recommended alarms, see [Monitoring best practices](best-practices-monitoring.md).

1. **(Optional) Prepare a fallback path** – Some customers are more comfortable onboarding with a fallback path that bypasses RTB Fabric during testing and early migration. For more information about how to enable one, see [Creating a fallback path that bypasses RTB Fabric](best-practices-fallback-path.md).

## Ramp traffic gradually
<a name="best-practices-traffic-ramp-ramp-rate"></a>

When you onboard new traffic, increase it in increments so that the gateway can warm up. Use the following guidelines:
+ **Increase traffic by no more than 150,000 TPS per minute** – This is the suggested rate for a gateway to warm up as traffic arrives.
+ **Contact AWS before a faster ramp** – If you need a faster ramp, contact AWS Support or your account team before you start. AWS can pre-warm the gateways that you name, which means preparing their capacity in advance.
+ **Ramp in discrete steps, and hold each step** – Hold each step long enough to observe latency, error rates, and bidder health before the next increase. For large migrations, hold each major step for at least 30 minutes. Hold at least one step through your daily regional peak before you move to full volume.
+ **Ramp during staffed hours** – Avoid weekends, holidays, and the end of your team's working day. Make sure that your on-call engineers can act on alarms.
+ **Avoid other changes during the ramp window** – Don't run rolling deployments, configuration changes, or certificate changes in the window.
+ **Treat load tests as ramps** – A full-volume test against a gateway that hasn't been warmed behaves like an unplanned ramp. Ramp the test at no more than 150,000 TPS per minute, or declare it if the test needs a faster ramp.

The following table shows an example step plan for a migration to a peak of 2,000,000 TPS on one gateway.


| Step | Target TPS | Minimum hold | 
| --- | --- | --- | 
| 1 | 100,000 | 30 minutes, or until DNS and distribution checks pass | 
| 2 | 500,000 | 30 minutes | 
| 3 | 1,000,000 | 30 minutes | 
| 4 | 1,500,000 | Through one daily peak | 
| 5 | 2,000,000 | Continue monitoring | 

Within each step, increase traffic at no more than 150,000 TPS per minute, unless AWS has confirmed pre-warming for a faster rate.

## Declare large ramps to AWS
<a name="best-practices-traffic-ramp-declare-ramps"></a>

Declare a ramp to AWS only if you plan to increase traffic faster than 150,000 TPS per minute. Ramps at or under that rate don't need a declaration, because the gateway warms up as traffic arrives. This applies to every kind of increase, including a new partner, a migration, a new gateway or link, and a load test.

To declare a large ramp, open an AWS Support case or contact your account team. Include the following information:

1. The gateway IDs (`rtb-gw-...`) and link IDs (`link-...`) that will carry the traffic, and their Regions.

1. The ramp schedule: dates, start times in UTC, and target TPS at each step.

1. The expected peak TPS for each gateway and link, including daily and seasonal peaks.

1. How you plan to split traffic across links and gateways.

1. For responders, your bidder fleet size in each Availability Zone, and any proxy connection limits.

Open the case at least 3 business days before the ramp. Wait for AWS to confirm on the case that the gateways are prepared before you start. If a change is time-critical, open the case at a high severity so that it reaches on-call engineers outside business hours.

## Pre-warming applies to specific gateways
<a name="best-practices-traffic-ramp-per-gateway"></a>

When you declare a large ramp, AWS prepares capacity for the gateways that you name in your request. A gateway that you create later starts at default capacity, even if AWS prepared your other gateways. This includes replacement gateways, disaster recovery gateways, and gateways that you add to split traffic. Use the following guidelines:
+ Send a declared ramp only to the gateways that you declared.
+ If you create or replace a gateway, ramp onto it at no more than 150,000 TPS per minute. For a faster ramp, declare the gateway, and wait for confirmation before you move traffic to it.
+ Treat a gateway that has been idle, or that you are moving traffic back onto after a rollback, as needing warm-up again.

## Scale your bidders ahead of each step
<a name="best-practices-traffic-ramp-scale-ahead"></a>

In these best practices, a *responder* is the RTB Fabric customer that receives bid requests, and *bidders* are the instances or pods that serve them. RTB Fabric calls these instances *targets*. The following guidance applies to responders that use managed endpoints:
+ RTB Fabric discovers targets about once a minute. A new bidder that passes its readiness check begins to receive traffic within 2–3 minutes.
+ **Scale out about 5 minutes before each ramp step** – Configure Auto Scaling groups or Kubernetes autoscalers to scale ahead of planned steps rather than reacting to them.
+ **Drain on scale-in** – A removed target keeps receiving requests for about 2 minutes. Keep it serving for 2–3 minutes after deregistration before you terminate it. For example, use a `preStop` hook or a lifecycle hook.

For more information about autoscaling signals and capacity in each Availability Zone, see [Responder capacity and scaling best practices](best-practices-responder-capacity.md).

## Plan your rollback
<a name="best-practices-traffic-ramp-rollback"></a>

Before each ramp, agree on the following:
+ **Abort criteria** – For example, HTTP 408 plus 5xx responses greater than 2% for 2 consecutive minutes, p99 latency over your partner's deadline, or a drop in partner callout volume.
+ **The rollback mechanism** – For example, a weighted DNS change or a configuration flag, and how long it takes to take effect.
+ **The decision owner** – Who decides to roll back, and how to reach them during the window.

Keep the previous traffic path active and ready to receive traffic until the new path has carried your peak traffic stably. For more information about keeping a previous path available, see [Creating a fallback path that bypasses RTB Fabric](best-practices-fallback-path.md).

## Ramp checklist
<a name="best-practices-traffic-ramp-checklist"></a>

Before each ramp, make sure that you have completed the following items:
+ You requested quotas before onboarding, and they're approved and in effect for peak TPS on every link and gateway.
+ Your ramp increases traffic by no more than 150,000 TPS per minute, or you declared it to AWS with gateway IDs, link IDs, schedule, and peak TPS, and AWS confirmed the preparation.
+ Your links return the expected response to a test request and serve real bid requests.
+ Requesters verified DNS re-resolution, Extension Mechanisms for DNS (EDNS(0)) or TCP fallback, and address spread at low volume.
+ Requesters verified connection reuse, with requests per connection well over 1.
+ Your bidder fleet is balanced across Availability Zones and scaled for the next step.
+ Your alarms cover request volume, 408 and 5xx rates, latency, and target counts.
+ You agreed on abort criteria and a rollback owner, and, if you use a fallback path, you tested it.
+ Your ramp window is during staffed hours, with no other changes scheduled.