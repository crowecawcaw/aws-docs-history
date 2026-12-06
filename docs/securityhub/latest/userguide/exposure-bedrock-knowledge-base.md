

# Remediating exposures for Amazon Bedrock knowledge bases

AWS Security Hub can generate exposure findings for Amazon Bedrock knowledge bases. A knowledge base returns the content that it ingests to agents and applications as trusted context, so untrusted content in a knowledge base can steer what those agents and applications say and do.

On the Security Hub console, the knowledge base involved in an exposure finding and its identifying information are listed in the **Resources** section of the finding details. Programmatically, you can retrieve resource details with the [GetFindingsV2](https://docs.aws.amazon.com/securityhub/1.0/APIReference/API_GetFindingsV2.html) operation of the Security Hub CSPM API.

After identifying the resource involved in an exposure finding, you can delete the resource if you don't need it. Deleting a nonessential resource can reduce your exposure profile and AWS costs. If the resource is essential, follow these recommended remediation steps to help mitigate the risk. The remediation topics are divided based on the type of trait. 

A single exposure finding contains issues identified in multiple remediation topics. Conversely, you can address an exposure finding and bring down its severity level by addressing just one remediation topic. Your approach to risk remediation depends on your organizational requirements and workloads.

**Note**  
 The remediation guidance provided in this topic might require additional consultation in other AWS resources. 

**Contents**
+ [Misconfiguration traits for Amazon Bedrock knowledge bases](#bedrock-knowledge-base-misconfiguration)
  + [The Amazon Bedrock knowledge base has a web data source used by an action-capable agent](#action-capable-agent-web-data-source)
  + [The Amazon Bedrock knowledge base has a web data source endpoint outside the allowlist](#disallowed-data-source-endpoint)

## Misconfiguration traits for Amazon Bedrock knowledge bases
<a name="bedrock-knowledge-base-misconfiguration"></a>

Here are the misconfiguration traits for Amazon Bedrock knowledge bases and suggested remediation steps. An integrated AI security product detects these traits. Security Hub reports them consistently, regardless of which integrated product performed the inspection. After you remediate a trait, it clears when the AI security product next scans the knowledge base and Security Hub re-evaluates the exposure.

### The Amazon Bedrock knowledge base has a web data source used by an action-capable agent
<a name="action-capable-agent-web-data-source"></a>

 The knowledge base has a web crawler data source, and an Amazon Bedrock agent that has action groups retrieves from the knowledge base. Pages that the web crawler fetches are returned to the agent as trusted context. Anyone who can publish or change a crawled page can plant instructions in it (indirect prompt injection) that steer the agent to call its action groups, such as Lambda functions or code interpretation, on the attacker's behalf. Following security best practices, we recommend that you don't let agents that can take actions retrieve from knowledge bases that ingest web content. 

**Remediation: Remove the web data source or the agent's action groups**  
 In the **Resources** section of the exposure finding, note the knowledge base ID. Review the finding from the AI security product to identify the agents that use the knowledge base. Then remove either the web data source or the agent's action groups by using one of the following options. 

**Important**  
 Before you choose an option, confirm with the owners of every consumer of the knowledge base that the web content or the agent actions can be removed. Consumers include the agents in the finding and any application that calls the `Retrieve` or `RetrieveAndGenerate` operations directly. 
+  **Delete the web crawler data sources** – Open the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/home#/knowledge-bases), choose **Knowledge bases**, and choose the knowledge base. In the **Data source** section, note the configuration of each web crawler data source, then delete it. To remove the crawled content from the vector store, set the data deletion policy of the data source to **Delete** before you delete the data source. Since September 30, 2026, Amazon Bedrock no longer supports creating new web crawler data sources on customer-managed knowledge bases, so you might not be able to re-create a web crawler data source after you delete it. For instructions, see [Modify a data source for your Amazon Bedrock knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-ds-update.html) and [Delete a data source from your Amazon Bedrock knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-ds-delete.html) in the *Amazon Bedrock User Guide*. 
+  **Delete the action groups of every agent that uses the knowledge base** – In the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/home#/knowledge-bases), open each agent, delete every action group from its working draft, and prepare the agent. Then create a new agent version and update each of the agent's aliases to use it, so that no alias serves a version that has action groups. Disabling an action group doesn't resolve this trait; you must delete it. Keep the previous agent versions if you need a rollback path. For instructions, see [Delete an action group](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-delete.html) and [Deploy an agent](https://docs.aws.amazon.com/bedrock/latest/userguide/deploy-agent.html) in the *Amazon Bedrock User Guide*. 

### The Amazon Bedrock knowledge base has a web data source endpoint outside the allowlist
<a name="disallowed-data-source-endpoint"></a>

 A web crawler data source of the knowledge base has a seed URL that is outside the allowlist that you configured in the AI security product. Pages crawled from that endpoint are ingested into the knowledge base and returned to agents and applications as trusted context. An untrusted or attacker-controlled website can plant instructions or false information that change their answers and actions. Following security best practices, we recommend that you crawl only endpoints that you trust. 

**Remediation: Remove the disallowed endpoint from the web data source**  
 In the **Resources** section of the exposure finding, note the knowledge base ID. Review the finding from the AI security product to identify the seed URLs that are outside the allowlist. With the knowledge base owner, decide whether each endpoint is trusted. If an endpoint is trusted, add it to the allowlist in the AI security product instead of changing the data source. 

To remove a disallowed endpoint, do the following:

1. Open the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/home#/knowledge-bases), choose **Knowledge bases**, and choose the knowledge base.

1. In the **Data source** section, choose the web crawler data source that contains the seed URL, and choose **Edit**.

1. Remove the disallowed seed URLs from the source URLs. Don't change the other settings of the data source. If every seed URL of the data source is disallowed, delete the data source instead.

1. Save the change, and then sync the data source. The sync removes documents crawled from the removed URLs from the vector store. If the sync reports no deleted documents, the crawled content might still be retrievable. To purge it, delete the data source with its data deletion policy set to **Delete**.

 For more information, see [Crawl web pages for your knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/webcrawl-data-source-connector.html) and [Sync your data with your Amazon Bedrock knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html) in the *Amazon Bedrock User Guide*. 