

# Revalidating penetration test findings

After you fix a vulnerability, revalidate the finding to check whether it's still exploitable. Revalidation repeats the validation steps for each finding that you select. It doesn't look for new vulnerabilities, so it's faster than a full penetration test.

Before you revalidate, you need a completed penetration test with at least one finding, and a target application that is reachable with the current authentication configuration of the test. Revalidation tests the same target as the original run. Deploy your fix to that target before you revalidate.

The first three revalidations of each finding are free. Additional revalidations are charged by task hours. For more information about pricing, see [Pricing and billing for penetration testing](pt-pricing.md).

**To revalidate findings**

1. Open the run that contains the findings. For steps, see [Opening a run](pt-viewing-findings.md#pt-viewing-findings-run).

1. On the **Findings** tab, choose **Select findings**.

1. Select each finding that you want to revalidate.

1. Choose **Revalidate {{number}} finding(s)**.

AWS Continuum starts a revalidation run. During revalidation, AWS Continuum authenticates to your application and reruns the validation steps for each selected finding. On the test's **Jobs** tab, you can filter the runs to show only revalidation runs. A revalidation run appears in your run history with a type of revalidation, which distinguishes it from a full penetration test. The original finding doesn't change.

## Interpreting revalidation results
<a name="pt-revalidating-findings-results"></a>

Revalidation runs as its own job and doesn't change the original finding. For each finding, revalidation reports whether AWS Continuum could reproduce the vulnerability.


| Result | What it means | 
| --- | --- | 
| Active | AWS Continuum reproduced the vulnerability. The finding is still exploitable and needs further remediation. | 
| Resolved | AWS Continuum couldn't reproduce the vulnerability during revalidation. | 

## Tracing revalidation history
<a name="pt-revalidating-findings-history"></a>

Revalidation keeps the link between a finding and the runs that retested it, so that you can trace remediation over time:
+ From a revalidation job, choose **Original finding** to open the finding that it retested.
+ From a finding, view its **Revalidation jobs** to see each time that it was revalidated and the result. The latest revalidation is marked.

## Next steps
<a name="pt-revalidating-findings-next-steps"></a>
+ Revalidate a finding again after each remediation attempt, until its status is **Resolved**.
+ Run a full penetration test for broad changes to your application, instead of revalidating individual findings. For details, see [Creating a penetration test](pt-creating-test.md).