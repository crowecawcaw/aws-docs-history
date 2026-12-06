

# Adding business context

An asset in the Data Catalog is a record of a resource's metadata. Every asset has an asset type, which identifies the kind of resource that the asset describes. After you turn on [auto-discovery](catalog-auto-discovery.md), the Data Catalog brings in assets for your resources, including AWS Glue tables and resources from participating AWS services. You can enrich these assets with glossary terms, forms, and reference links. When you enrich assets with additional context in AWS Glue Data Catalog, they are more easily discoverable and understandable. You can then use the SearchAssets API to explore your data by semantic meaning, in addition to exact keyword matching.

You can add the following types of business context:
+ **Forms** – Structured templates, defined by form types, that standardize metadata you attach to assets. For more information, see [Attaching forms](catalog-metadata-forms.md).
+ **Glossary terms** – Defined vocabulary entries (for example, "PII" or "Active User") that provide consistent business definitions across your organization. For more information, see [Business glossaries for AWS Glue Data Catalog](catalog-business-glossaries.md).
+ **Reference links** – References to URI locations containing instructions and references such as domain definitions, usage rules, and query patterns. For more information, see [Reference links for AI agents](catalog-reference-links.md).

You can use business context capabilities in the AWS Glue console, with the AWS CLI, or with the AWS Glue API. In the console, use the **Business context** page to create and manage glossaries, metadata forms, and reference links. Use the **Catalog explorer** page to associate them with your assets.

**Note**  
Existing AWS Glue table operations such as `GetTable` don't return business context. To read an asset's glossary terms, forms, and reference links, use `GetAsset` with the asset identifier.

## Permissions
<a name="catalog-business-context-permissions"></a>

Use the latest version of the AWS CLI. Earlier versions don't include these operations. For more information, see [Installing or updating to the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) in the AWS Command Line Interface User Guide.

Attach the following IAM policy to grant the required permissions:

```json
{
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Action": [
            "glue:SearchAssets", "glue:PutAsset", "glue:GetAsset", "glue:DeleteAsset", "glue:UpdateAsset",
            "glue:GetAssetType", "glue:ListAssetTypes",
            "glue:CreateGlossary", "glue:UpdateGlossary", "glue:GetGlossary", "glue:ListGlossaries", "glue:DeleteGlossary",
            "glue:CreateGlossaryTerm", "glue:UpdateGlossaryTerm", "glue:GetGlossaryTerm", "glue:ListGlossaryTerms", "glue:DeleteGlossaryTerm",
            "glue:AssociateGlossaryTerms", "glue:DisassociateGlossaryTerms",
            "glue:PutFormType", "glue:GetFormType", "glue:DeleteFormType", "glue:ListFormTypes",
            "glue:PutAttachment", "glue:DeleteAttachment",
            "glue:ListIterableForms", "glue:BatchGetIterableForms"
        ],
        "Resource": "*"
    }]
}
```

To search catalogs encrypted with a customer managed KMS key, you need additional permissions. For more information, see [Encrypting semantic search and business context](encrypt-glue-data-catalog.md#encrypt-context-search).

## Using AI agents with the catalog
<a name="business-context-agent-toolkit"></a>

MCP-compatible AI agents can discover catalog assets, retrieve business context, and load linked content from reference links (see [Reference links for AI agents](catalog-reference-links.md)) using skills from the AWS Agent Toolkit. You can get catalog skills in the following ways:
+ **Bundled with a plugin** – Install the `aws-data-analytics` plugin, which includes a curated set of catalog skills available to the agent immediately after installation. For instructions, see [Installing plugins](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/plugins.html#installing-plugins) in the AWS Agent Toolkit User Guide.
+ **Installed locally** – Download individual skills from the Agent Toolkit for AWS repository on GitHub and add them to your agent's skills directory. The following skills support catalog workflows:
  + [exploring-data-catalog](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/specialized-skills/analytics-skills/exploring-data-catalog) on the GitHub website
  + [finding-data-lake-assets](https://github.com/aws/agent-toolkit-for-aws/tree/main/skills/specialized-skills/analytics-skills/finding-data-lake-assets) on the GitHub website

**Topics**
+ [Permissions](#catalog-business-context-permissions)
+ [Using AI agents with the catalog](#business-context-agent-toolkit)
+ [Attaching forms](catalog-metadata-forms.md)
+ [Business glossaries for AWS Glue Data Catalog](catalog-business-glossaries.md)
+ [Reference links for AI agents](catalog-reference-links.md)