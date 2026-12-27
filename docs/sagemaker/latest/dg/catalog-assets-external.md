

# Bring external catalogs

If your organization keeps data in Snowflake Horizon or Databricks Unity Catalog, you can bring those tables into AWS Glue Data Catalog as federated catalogs. A *federated catalog* is a catalog in the Data Catalog whose table definitions come from an external source.

An administrator brings external catalogs into AWS Glue Data Catalog. For more information, see the following topics:
+ [Bring Databricks Unity Catalog](catalog-assets-unity-catalog.md)
+ [Bring Snowflake](catalog-assets-snowflake.md)

## Permissions
<a name="catalog-assets-external-permissions"></a>

Grant these AWS Identity and Access Management (IAM) permissions so that you can bring external catalogs into AWS Glue Data Catalog and then find and use the synced assets in Amazon SageMaker AI Studio. The following three personas group the permissions, and each persona builds on the one before it. Choose the persona that matches what you need to do. For that persona, attach both the managed policies and the inline policy.

In the policies that follow, replace {{account-id}} with your AWS account ID. Replace {{crawler-role-name}} and {{lake-formation-role-name}} with the two roles you choose on the **Federated catalog** page, so that `iam:PassRole` is limited to those roles rather than to every role in the account. A `*` in a Region or account position matches any value.

### Browse
<a name="catalog-assets-external-permissions-browse"></a>

With the Browse persona, you can browse federated catalogs, connections, and crawler status; search assets; and view asset details, lineage, metadata forms, glossaries, and terms. You cannot create or change any resource, and you cannot query a table.

Attach the [AmazonSageMakerReadOnly](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSageMakerReadOnly.html) and [AmazonEventBridgeSchedulerReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonEventBridgeSchedulerReadOnlyAccess.html) managed policies, and the following inline policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CatalogAssetAndLineageRead",
      "Effect": "Allow",
      "Action": [
        "glue:SearchAssets",
        "glue:GetAsset",
        "glue:ListIterableForms",
        "glue:BatchGetIterableForms",
        "glue:GetFormType",
        "glue:ListFormTypes",
        "glue:GetLineageNode"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlossaryRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetGlossary",
        "glue:ListGlossaries",
        "glue:GetGlossaryTerm",
        "glue:ListGlossaryTerms"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlueDataCatalogRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetTags",
        "glue:GetCatalogs",
        "glue:GetCatalog",
        "glue:GetConnections",
        "glue:GetConnection",
        "glue:GetCrawler",
        "glue:GetDataCatalogEncryptionSettings",
        "glue:DescribeConnectionType"
      ],
      "Resource": [
        "arn:aws:glue:*:*:table/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:connectionType:*",
        "arn:aws:glue:*:*:crawler/*"
      ]
    },
    {
      "Sid": "NoResourceReads",
      "Effect": "Allow",
      "Action": [
        "glue:ListCrawlers",
        "glue:ListCrawls",
        "glue:ListConnectionTypes",
        "glue:ListDataQualityRulesets",
        "glue:ListDataQualityRulesetEvaluationRuns",
        "aws-catalog:GetCatalogDiscovery"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DataQualityRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetDataQualityRuleset",
        "glue:GetDataQualityRulesetEvaluationRun",
        "glue:GetDataQualityResult"
      ],
      "Resource": [
        "arn:aws:glue:*:*:dataQualityRuleset/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:table/*/*"
      ]
    },
    {
      "Sid": "ConnectionSecretsDescribe",
      "Effect": "Allow",
      "Action": "secretsmanager:DescribeSecret",
      "Resource": "arn:aws:secretsmanager:*:*:secret:glue/*"
    },
    {
      "Sid": "S3BrowseBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "*"
    },
    {
      "Sid": "S3ObjectReadSageMakerBuckets",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::*SageMaker*/*",
        "arn:aws:s3:::*Sagemaker*/*",
        "arn:aws:s3:::*sagemaker*/*",
        "arn:aws:s3:::*aws-glue*/*"
      ]
    },
    {
      "Sid": "S3ObjectReadSageMakerTagged",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::*/*",
      "Condition": {
        "StringEqualsIgnoreCase": {
          "s3:ExistingObjectTag/SageMaker": "true"
        }
      }
    },
    {
      "Sid": "EvaluatorCodeFromLambda",
      "Effect": "Allow",
      "Action": "lambda:GetFunction",
      "Resource": "arn:aws:lambda:*:*:function:*"
    }
  ]
}
```

### ReadWrite
<a name="catalog-assets-external-permissions-readwrite"></a>

The ReadWrite persona includes everything in Browse, plus authoring. You can create, edit, and delete metadata forms, glossaries, and terms, and assign terms to assets; query a federated table from the **Query** tab; create databases and tables; and resync a federated catalog. You cannot create or delete a federated catalog or its connection.

Attach the [AmazonSageMakerFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSageMakerFullAccess.html) managed policy, and the following inline policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CatalogAssetAndLineageRead",
      "Effect": "Allow",
      "Action": [
        "glue:SearchAssets",
        "glue:GetAsset",
        "glue:ListIterableForms",
        "glue:BatchGetIterableForms",
        "glue:GetFormType",
        "glue:ListFormTypes",
        "glue:GetLineageNode"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlossaryRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetGlossary",
        "glue:ListGlossaries",
        "glue:GetGlossaryTerm",
        "glue:ListGlossaryTerms"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlueDataCatalogRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetTags",
        "glue:GetCatalogs",
        "glue:GetCatalog",
        "glue:GetConnections",
        "glue:GetConnection",
        "glue:GetCrawler",
        "glue:GetDataCatalogEncryptionSettings",
        "glue:DescribeConnectionType"
      ],
      "Resource": [
        "arn:aws:glue:*:*:table/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:connectionType:*",
        "arn:aws:glue:*:*:crawler/*"
      ]
    },
    {
      "Sid": "NoResourceReads",
      "Effect": "Allow",
      "Action": [
        "glue:ListCrawlers",
        "glue:ListCrawls",
        "glue:ListConnectionTypes",
        "glue:ListDataQualityRulesets",
        "glue:ListDataQualityRulesetEvaluationRuns",
        "aws-catalog:GetCatalogDiscovery"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DataQualityRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetDataQualityRuleset",
        "glue:GetDataQualityRulesetEvaluationRun",
        "glue:GetDataQualityResult"
      ],
      "Resource": [
        "arn:aws:glue:*:*:dataQualityRuleset/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:table/*/*"
      ]
    },
    {
      "Sid": "ConnectionSecretsDescribe",
      "Effect": "Allow",
      "Action": "secretsmanager:DescribeSecret",
      "Resource": "arn:aws:secretsmanager:*:*:secret:glue/*"
    },
    {
      "Sid": "S3BrowseBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "*"
    },
    {
      "Sid": "S3ObjectReadSageMakerBuckets",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::*SageMaker*/*",
        "arn:aws:s3:::*Sagemaker*/*",
        "arn:aws:s3:::*sagemaker*/*",
        "arn:aws:s3:::*aws-glue*/*"
      ]
    },
    {
      "Sid": "S3ObjectReadSageMakerTagged",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::*/*",
      "Condition": {
        "StringEqualsIgnoreCase": {
          "s3:ExistingObjectTag/SageMaker": "true"
        }
      }
    },
    {
      "Sid": "EvaluatorCodeFromLambda",
      "Effect": "Allow",
      "Action": "lambda:GetFunction",
      "Resource": "arn:aws:lambda:*:*:function:*"
    },
    {
      "Sid": "GlueQueryRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetTable",
        "glue:GetDatabase"
      ],
      "Resource": [
        "arn:aws:glue:*:*:table/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*"
      ]
    },
    {
      "Sid": "CatalogAssetsWrite",
      "Effect": "Allow",
      "Action": [
        "glue:PutAttachment",
        "glue:DeleteAttachment",
        "glue:PutFormType",
        "glue:DeleteFormType",
        "glue:CreateGlossary",
        "glue:UpdateGlossary",
        "glue:DeleteGlossary",
        "glue:CreateGlossaryTerm",
        "glue:UpdateGlossaryTerm",
        "glue:DeleteGlossaryTerm",
        "glue:AssociateGlossaryTerms",
        "glue:DisassociateGlossaryTerms"
      ],
      "Resource": "*"
    },
    {
      "Sid": "TaggedCreate",
      "Effect": "Allow",
      "Action": "glue:CreateDatabase",
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "GlueAthenaTagOnCreate",
      "Effect": "Allow",
      "Action": [
        "glue:TagResource",
        "athena:TagResource"
      ],
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:connectionType:*",
        "arn:aws:glue:*:*:crawler/*",
        "arn:aws:athena:*:*:workgroup/sagemaker-studio-workgroup-*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        },
        "ForAllValues:StringEquals": {
          "aws:TagKeys": [
            "CreatedBy"
          ]
        }
      }
    },
    {
      "Sid": "GlueTableCreate",
      "Effect": "Allow",
      "Action": "glue:CreateTable",
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:table/*/*"
      ]
    },
    {
      "Sid": "TaggedWrite",
      "Effect": "Allow",
      "Action": [
        "glue:StartCrawler"
      ],
      "Resource": [
        "arn:aws:glue:*:*:crawler/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "ManagedCrawlerResync",
      "Effect": "Allow",
      "Action": [
        "glue:StartCrawler"
      ],
      "Resource": "arn:aws:glue:*:*:crawler/catalog-sync-*"
    },
    {
      "Sid": "LakeFormationDataAccessAndAthenaList",
      "Effect": "Allow",
      "Action": [
        "lakeformation:GetDataAccess",
        "athena:ListWorkGroups"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AthenaStudioWorkGroup",
      "Effect": "Allow",
      "Action": [
        "athena:GetWorkGroup",
        "athena:GetQueryRuntimeStatistics",
        "athena:UpdateWorkGroup"
      ],
      "Resource": "arn:aws:athena:*:*:workgroup/sagemaker-studio-workgroup-*"
    },
    {
      "Sid": "AthenaStudioWorkGroupCreate",
      "Effect": "Allow",
      "Action": "athena:CreateWorkGroup",
      "Resource": "arn:aws:athena:*:*:workgroup/sagemaker-studio-workgroup-*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "DataQualityScheduleRead",
      "Effect": "Allow",
      "Action": "scheduler:GetSchedule",
      "Resource": "arn:aws:scheduler:*:*:schedule/default/*"
    },
    {
      "Sid": "DataQualityScheduleWrite",
      "Effect": "Allow",
      "Action": [
        "scheduler:CreateSchedule",
        "scheduler:UpdateSchedule",
        "scheduler:DeleteSchedule"
      ],
      "Resource": "arn:aws:scheduler:*:*:schedule/default/sagemaker-studio-*"
    },
    {
      "Sid": "PassRoleToScheduler",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::*:role/sagemaker-studio-*",
        "arn:aws:iam::*:role/service-role/sagemaker-studio-*"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "scheduler.amazonaws.com"
        }
      }
    },
    {
      "Sid": "PassGlueServiceRoleToGlue",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::*:role/AWSGlueServiceRole*",
        "arn:aws:iam::*:role/service-role/AWSGlueServiceRole*"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "glue.amazonaws.com"
        }
      }
    },
    {
      "Sid": "SqlWorkbenchQueryTab",
      "Effect": "Allow",
      "Action": [
        "sqlworkbench:CreateConnection",
        "sqlworkbench:DriverExecute"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SqlWorkbenchSetContext",
      "Effect": "Allow",
      "Action": "sts:SetContext",
      "Resource": "arn:aws:sts::*:self",
      "Condition": {
        "ForAnyValue:StringEquals": {
          "aws:CalledVia": [
            "sqlworkbench.amazonaws.com"
          ]
        }
      }
    }
  ]
}
```

### FullAccess
<a name="catalog-assets-external-permissions-fullaccess"></a>

The FullAccess persona includes everything in ReadWrite, plus administering the federated catalog itself. You can create, update, and delete federated catalogs and connections. You can register a connection with AWS Lake Formation and grant permissions on it. You can also read and update the connection secret that holds your third-party credentials, and delete databases and tables.

Attach the [AmazonSageMakerFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSageMakerFullAccess.html) managed policy, and the following inline policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CatalogAssetAndLineageRead",
      "Effect": "Allow",
      "Action": [
        "glue:SearchAssets",
        "glue:GetAsset",
        "glue:ListIterableForms",
        "glue:BatchGetIterableForms",
        "glue:GetFormType",
        "glue:ListFormTypes",
        "glue:GetLineageNode"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlossaryRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetGlossary",
        "glue:ListGlossaries",
        "glue:GetGlossaryTerm",
        "glue:ListGlossaryTerms"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlueDataCatalogRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetTags",
        "glue:GetCatalogs",
        "glue:GetCatalog",
        "glue:GetConnections",
        "glue:GetConnection",
        "glue:GetCrawler",
        "glue:GetDataCatalogEncryptionSettings",
        "glue:DescribeConnectionType"
      ],
      "Resource": [
        "arn:aws:glue:*:*:table/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:connectionType:*",
        "arn:aws:glue:*:*:crawler/*"
      ]
    },
    {
      "Sid": "NoResourceReads",
      "Effect": "Allow",
      "Action": [
        "glue:ListCrawlers",
        "glue:ListCrawls",
        "glue:ListConnectionTypes",
        "glue:ListDataQualityRulesets",
        "glue:ListDataQualityRulesetEvaluationRuns",
        "aws-catalog:GetCatalogDiscovery"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DataQualityRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetDataQualityRuleset",
        "glue:GetDataQualityRulesetEvaluationRun",
        "glue:GetDataQualityResult"
      ],
      "Resource": [
        "arn:aws:glue:*:*:dataQualityRuleset/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:table/*/*"
      ]
    },
    {
      "Sid": "ConnectionSecretsDescribe",
      "Effect": "Allow",
      "Action": "secretsmanager:DescribeSecret",
      "Resource": "arn:aws:secretsmanager:*:*:secret:glue/*"
    },
    {
      "Sid": "S3BrowseBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "*"
    },
    {
      "Sid": "S3ObjectReadSageMakerBuckets",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "arn:aws:s3:::*SageMaker*/*",
        "arn:aws:s3:::*Sagemaker*/*",
        "arn:aws:s3:::*sagemaker*/*",
        "arn:aws:s3:::*aws-glue*/*"
      ]
    },
    {
      "Sid": "S3ObjectReadSageMakerTagged",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::*/*",
      "Condition": {
        "StringEqualsIgnoreCase": {
          "s3:ExistingObjectTag/SageMaker": "true"
        }
      }
    },
    {
      "Sid": "EvaluatorCodeFromLambda",
      "Effect": "Allow",
      "Action": "lambda:GetFunction",
      "Resource": "arn:aws:lambda:*:*:function:*"
    },
    {
      "Sid": "GlueQueryRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetTable",
        "glue:GetDatabase"
      ],
      "Resource": [
        "arn:aws:glue:*:*:table/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*"
      ]
    },
    {
      "Sid": "CatalogAssetsWrite",
      "Effect": "Allow",
      "Action": [
        "glue:PutAttachment",
        "glue:DeleteAttachment",
        "glue:PutFormType",
        "glue:DeleteFormType",
        "glue:CreateGlossary",
        "glue:UpdateGlossary",
        "glue:DeleteGlossary",
        "glue:CreateGlossaryTerm",
        "glue:UpdateGlossaryTerm",
        "glue:DeleteGlossaryTerm",
        "glue:AssociateGlossaryTerms",
        "glue:DisassociateGlossaryTerms"
      ],
      "Resource": "*"
    },
    {
      "Sid": "TaggedCreate",
      "Effect": "Allow",
      "Action": "glue:CreateDatabase",
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "GlueAthenaTagOnCreate",
      "Effect": "Allow",
      "Action": [
        "glue:TagResource",
        "athena:TagResource"
      ],
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:connectionType:*",
        "arn:aws:glue:*:*:crawler/*",
        "arn:aws:athena:*:*:workgroup/sagemaker-studio-workgroup-*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        },
        "ForAllValues:StringEquals": {
          "aws:TagKeys": [
            "CreatedBy"
          ]
        }
      }
    },
    {
      "Sid": "GlueTableCreate",
      "Effect": "Allow",
      "Action": "glue:CreateTable",
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:table/*/*"
      ]
    },
    {
      "Sid": "TaggedWrite",
      "Effect": "Allow",
      "Action": [
        "glue:StartCrawler"
      ],
      "Resource": [
        "arn:aws:glue:*:*:crawler/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "ManagedCrawlerResync",
      "Effect": "Allow",
      "Action": [
        "glue:StartCrawler"
      ],
      "Resource": "arn:aws:glue:*:*:crawler/catalog-sync-*"
    },
    {
      "Sid": "LakeFormationDataAccessAndAthenaList",
      "Effect": "Allow",
      "Action": [
        "lakeformation:GetDataAccess",
        "athena:ListWorkGroups"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AthenaStudioWorkGroup",
      "Effect": "Allow",
      "Action": [
        "athena:GetWorkGroup",
        "athena:GetQueryRuntimeStatistics",
        "athena:UpdateWorkGroup"
      ],
      "Resource": "arn:aws:athena:*:*:workgroup/sagemaker-studio-workgroup-*"
    },
    {
      "Sid": "AthenaStudioWorkGroupCreate",
      "Effect": "Allow",
      "Action": "athena:CreateWorkGroup",
      "Resource": "arn:aws:athena:*:*:workgroup/sagemaker-studio-workgroup-*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "DataQualityScheduleRead",
      "Effect": "Allow",
      "Action": "scheduler:GetSchedule",
      "Resource": "arn:aws:scheduler:*:*:schedule/default/*"
    },
    {
      "Sid": "DataQualityScheduleWrite",
      "Effect": "Allow",
      "Action": [
        "scheduler:CreateSchedule",
        "scheduler:UpdateSchedule",
        "scheduler:DeleteSchedule"
      ],
      "Resource": "arn:aws:scheduler:*:*:schedule/default/sagemaker-studio-*"
    },
    {
      "Sid": "PassRoleToScheduler",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::*:role/sagemaker-studio-*",
        "arn:aws:iam::*:role/service-role/sagemaker-studio-*"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "scheduler.amazonaws.com"
        }
      }
    },
    {
      "Sid": "PassGlueServiceRoleToGlue",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::*:role/AWSGlueServiceRole*",
        "arn:aws:iam::*:role/service-role/AWSGlueServiceRole*"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "glue.amazonaws.com"
        }
      }
    },
    {
      "Sid": "SqlWorkbenchQueryTab",
      "Effect": "Allow",
      "Action": [
        "sqlworkbench:CreateConnection",
        "sqlworkbench:DriverExecute"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SqlWorkbenchSetContext",
      "Effect": "Allow",
      "Action": "sts:SetContext",
      "Resource": "arn:aws:sts::*:self",
      "Condition": {
        "ForAnyValue:StringEquals": {
          "aws:CalledVia": [
            "sqlworkbench.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid": "TaggedAdminCreate",
      "Effect": "Allow",
      "Action": [
        "glue:CreateCatalog",
        "glue:CreateConnection",
        "glue:RegisterConnectionType",
        "secretsmanager:CreateSecret",
        "secretsmanager:TagResource"
      ],
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:connectionType:*",
        "arn:aws:glue:*:*:crawler/*",
        "arn:aws:secretsmanager:*:*:secret:glue/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "TaggedAdmin",
      "Effect": "Allow",
      "Action": [
        "glue:UpdateCatalog",
        "glue:DeleteCatalog",
        "glue:DeleteConnection",
        "glue:PassConnection",
        "glue:DeleteDatabase",
        "glue:DeleteTable",
        "secretsmanager:GetSecretValue"
      ],
      "Resource": [
        "arn:aws:glue:*:*:catalog/*",
        "arn:aws:glue:*:*:connection/*",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:secretsmanager:*:*:secret:glue/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "UntaggedParents",
      "Effect": "Allow",
      "Action": [
        "glue:UpdateCatalog",
        "glue:DeleteCatalog",
        "glue:DeleteConnection",
        "glue:PassConnection",
        "glue:DeleteDatabase",
        "glue:DeleteTable"
      ],
      "Resource": [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:database/*",
        "arn:aws:glue:*:*:table/*/*",
        "arn:aws:glue:*:*:userDefinedFunction/*/*"
      ]
    },
    {
      "Sid": "LakeFormationForFederatedCatalogs",
      "Effect": "Allow",
      "Action": [
        "lakeformation:RegisterResource",
        "lakeformation:RegisterResourceWithPrivilegedAccess",
        "lakeformation:UpdateResource",
        "lakeformation:GrantPermissions"
      ],
      "Resource": "*"
    },
    {
      "Sid": "CustomerKeyForConnectionSecrets",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:*:*:key/*",
      "Condition": {
        "StringLike": {
          "kms:ViaService": "secretsmanager.*.amazonaws.com"
        }
      }
    },
    {
      "Sid": "PassRolesToGlueAndLakeFormation",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::{{account-id}}:role/{{crawler-role-name}}",
        "arn:aws:iam::{{account-id}}:role/{{lake-formation-role-name}}"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": [
            "glue.amazonaws.com",
            "lakeformation.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid": "ReadRolesForLakeFormation",
      "Effect": "Allow",
      "Action": "iam:GetRole",
      "Resource": [
        "arn:aws:iam::{{account-id}}:role/{{crawler-role-name}}",
        "arn:aws:iam::{{account-id}}:role/{{lake-formation-role-name}}"
      ]
    },
    {
      "Sid": "GlueOAuthTokenWriteBack",
      "Effect": "Allow",
      "Action": "secretsmanager:PutSecretValue",
      "Resource": "arn:aws:secretsmanager:*:*:secret:glue/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/CreatedBy": "SageMakerAI"
        }
      }
    },
    {
      "Sid": "S3TablesCreateCatalog",
      "Effect": "Allow",
      "Action": [
        "s3tables:CreateTableBucket",
        "s3tables:CreateNamespace"
      ],
      "Resource": "arn:aws:s3tables:*:*:bucket/*"
    }
  ]
}
```

### sagemaker-studio-crawler-role
<a name="catalog-assets-external-permissions-crawler-role"></a>

The IAM role that AWS Glue assumes to sync metadata from your third-party catalog. Glue uses this role to discover assets such as tables, models, and volumes, and grants it DESCRIBE permission on the catalog in Lake Formation.

Trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "glue.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{account-id}}"
        }
      }
    }
  ]
}
```

Permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadGlueConnectionAndCatalog",
      "Effect": "Allow",
      "Action": [
        "glue:GetConnection",
        "glue:GetCatalog",
        "glue:GetCatalogs",
        "glue:GetDatabase",
        "glue:GetDatabases",
        "glue:GetTable",
        "glue:GetTables"
      ],
      "Resource": [
        "arn:aws:glue:{{region}}:{{account-id}}:catalog",
        "arn:aws:glue:{{region}}:{{account-id}}:catalog/*",
        "arn:aws:glue:{{region}}:{{account-id}}:database/*",
        "arn:aws:glue:{{region}}:{{account-id}}:table/*/*",
        "arn:aws:glue:{{region}}:{{account-id}}:connection/*"
      ]
    },
    {
      "Sid": "ReadWriteConnectionSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret",
        "secretsmanager:PutSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:{{region}}:{{account-id}}:secret:glue/*"
    },
    {
      "Sid": "CrawlerLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:AssociateKmsKey"
      ],
      "Resource": "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws-glue/*"
    }
  ]
}
```

### sagemaker-studio-databricks-lakeformation-role
<a name="catalog-assets-external-permissions-databricks-lf-role"></a>

Passed as **Lake Formation role** on the federated catalog page and sent as `RoleArn` on `RegisterResource` or `UpdateResource`. This is the role that AWS calls the *query engine credential-vending role* (see [Prerequisites for integrating with external catalogs](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-prerequisites.html)): Lake Formation assumes it to vend credentials for the registered connection.

Trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lakeformation.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{account-id}}"
        }
      }
    }
  ]
}
```

Permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ObjectRead",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::{{your-bucket-name}}/*"
    },
    {
      "Sid": "S3BucketRead",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::{{your-bucket-name}}"
    },
    {
      "Sid": "DecryptTableData",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:{{region}}:{{account-id}}:key/{{key-id}}"
    }
  ]
}
```

### sagemaker-studio-snowflake-lakeformation-role
<a name="catalog-assets-external-permissions-snowflake-lf-role"></a>

Passed as **Lake Formation IAM role** when you add a Snowflake catalog. Use it in place of `sagemaker-studio-databricks-lakeformation-role`, which serves the same purpose for a Databricks catalog. Lake Formation assumes this role to vend credentials for the registered connection, and Athena queries on the Snowflake catalog run the AWS Glue managed connector as this role. The role reads the OAuth credentials in the connection secret and can store renewed tokens, reads the connection, calls the managed connector, and writes intermediate query results to the Athena spill bucket.

Trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lakeformation.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{account-id}}"
        }
      }
    }
  ]
}
```

Permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadWriteConnectionSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret",
        "secretsmanager:PutSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:{{region}}:{{account-id}}:secret:glue/*"
    },
    {
      "Sid": "ReadGlueConnection",
      "Effect": "Allow",
      "Action": "glue:GetConnection",
      "Resource": [
        "arn:aws:glue:{{region}}:{{account-id}}:catalog",
        "arn:aws:glue:{{region}}:{{account-id}}:connection/*"
      ]
    },
    {
      "Sid": "UseManagedConnector",
      "Effect": "Allow",
      "Action": "glue:ManagedConnector",
      "Resource": "*"
    },
    {
      "Sid": "S3BucketRead",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::{{athena-spill-bucket-name}}"
      ]
    },
    {
      "Sid": "AthenaSpillObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:AbortMultipartUpload"
      ],
      "Resource": "arn:aws:s3:::{{athena-spill-bucket-name}}/sagemaker-studio/*"
    }
  ]
}
```

**Note**  
Replace {{athena-spill-bucket-name}} with the Athena spill bucket from the **Add Snowflake catalog** page. Amazon SageMaker AI Studio writes under the `sagemaker-studio/` prefix of that bucket.