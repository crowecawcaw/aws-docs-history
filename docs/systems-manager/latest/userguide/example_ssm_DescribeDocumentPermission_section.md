

# Use `DescribeDocumentPermission` with an AWS SDK or CLI

The following code examples show how to use `DescribeDocumentPermission`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Share documents with organizations](example_ssm_ShareDocuments_Scenario_section.md) 

------
#### [ CLI ]

**AWS CLI**  
**To describe document permissions**  
The following `describe-document-permission` example displays permission details about a Systems Manager document that is shared publicly.  

```
aws ssm describe-document-permission \
    --name {{"Example"}} \
    --permission-type {{"Share"}}
```
Output:  

```
{
    "AccountIds": [
        "all"
    ],
    "AccountSharingInfoList": [
        {
            "AccountId": "all",
            "SharedDocumentVersion": "$DEFAULT"
        }
    ]
}
```
For more information, see [Share a Systems Manager Document](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-how-to-share.html) in the *AWS Systems Manager User Guide*.  
+  For API details, see [DescribeDocumentPermission](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ssm/describe-document-permission.html) in *AWS CLI Command Reference*. 

------
#### [ PowerShell ]

**Tools for PowerShell V4**  
**Example 1: This example lists all the versions for a document.**  

```powershell
Get-SSMDocumentVersionList -Name "RunShellScript"
```
**Output:**  

```
CreatedDate          DocumentVersion IsDefaultVersion Name
-----------          --------------- ---------------- ----
2/24/2017 5:25:13 AM 1               True             RunShellScript
```
+  For API details, see [DescribeDocumentPermission](https://docs.aws.amazon.com/powershell/v4/reference) in *AWS Tools for PowerShell Cmdlet Reference (V4)*. 

**Tools for PowerShell V5**  
**Example 1: This example lists all the versions for a document.**  

```powershell
Get-SSMDocumentVersionList -Name "RunShellScript"
```
**Output:**  

```
CreatedDate          DocumentVersion IsDefaultVersion Name
-----------          --------------- ---------------- ----
2/24/2017 5:25:13 AM 1               True             RunShellScript
```
+  For API details, see [DescribeDocumentPermission](https://docs.aws.amazon.com/powershell/v5/reference) in *AWS Tools for PowerShell Cmdlet Reference (V5)*. 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/ssm/scenarios/ssm_document_sharing#code-examples). 

```python
    def describe_document_permission(
        self, name: str, permission_type: str = "Share"
    ) -> Dict[str, Any]:
        """
        Describes the sharing configuration for an SSM document.

        :param name: The name of the document.
        :param permission_type: The permission type (only 'Share' is valid).
        :return: A dict with AccountIds and AccountSharingInfoList.
        """
        try:
            response = self.ssm_client.describe_document_permission(
                Name=name, PermissionType=permission_type
            )
            account_ids = response.get("AccountIds", list())
            sharing_info = response.get("AccountSharingInfoList", list())
            logger.info(
                "Document '%s' is shared with %d account(s).",
                name,
                len(account_ids),
            )
            return {
                "AccountIds": account_ids,
                "AccountSharingInfoList": sharing_info,
            }
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidPermissionType":
                logger.error(
                    "Invalid permission type. The only valid value is 'Share'."
                )
            raise
```
+  For API details, see [DescribeDocumentPermission](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/DescribeDocumentPermission) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using this service with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.