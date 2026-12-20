

# Deploy and test the stack

**Topics**
+ [Deployment](#securing-payments-api-deployment)
+ [Results](#securing-payments-api-results)

## Deployment
<a name="securing-payments-api-deployment"></a>

After you add the snippets from the previous sections to your AWS CDK app, deploy the stack. If this is your first AWS CDK deployment in the account and Region, run `cdk bootstrap` first.

```bash
cdk bootstrap   # First time only
cdk deploy
```

To remove the resources that the stack created, run `cdk destroy`.

## Results
<a name="securing-payments-api-results"></a>

The following table shows the results of testing against the deployed stack.


| Test | Result | 
| --- | --- | 
| SQL injection in query string | Blocked (403) — SQLi Rule Set | 
| Cross-site scripting payload in request body | Blocked (403) — Common Rule Set | 
| 1,500 requests in 5 minutes from one IP address | Rate-limited (403 after 1,000) | 
| Request containing known test PAN | Blocked (403) — suspicious payload | 
| Request from geo-blocked country | Blocked (403) — geo rule | 
| Legitimate charge request | Allowed (201) — approximately 120 ms cold, 15 ms warm | 
| Secret retrieval after rotation | Transparent — retry logic picks up the new credential | 

All five attack vectors are stopped before reaching the Lambda function. AWS WAF adds single-digit milliseconds of latency to allowed requests.