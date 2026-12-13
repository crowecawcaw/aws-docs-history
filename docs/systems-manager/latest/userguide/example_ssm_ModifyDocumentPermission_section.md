

# Use `ModifyDocumentPermission` with an AWS SDK or CLI

The following code examples show how to use `ModifyDocumentPermission`.

Action examples are code excerpts from larger programs and must be run in context. You can see this action in context in the following code example: 
+  [Share documents with organizations](example_ssm_ShareDocuments_Scenario_section.md) 

------
#### [ CLI ]

**AWS CLI**  
**To modify document permissions**  
The following `modify-document-permission` example shares a Systems Manager document publicly.  

```
aws ssm modify-document-permission \
    --name {{"Example"}} \
    --permission-type {{"Share"}} \
    --account-ids-to-add {{"All"}}
```
This command produces no output.  
For more information, see [Share a Systems Manager Document](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-how-to-share.html) in the *AWS Systems Manager User Guide*.  
+  For API details, see [ModifyDocumentPermission](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ssm/modify-document-permission.html) in *AWS CLI Command Reference*. 

------
#### [ PowerShell ]

**Tools for PowerShell V4**  
**Example 1: This example adds "share" permissions to all accounts for a document. There is no output if the command succeeds.**  

```powershell
Edit-SSMDocumentPermission -Name "RunShellScript" -PermissionType "Share" -AccountIdsToAdd all
```
**Example 2: This example adds "share" permissions to a specific account for a document. There is no output if the command succeeds.**  

```powershell
Edit-SSMDocumentPermission -Name "RunShellScriptNew" -PermissionType "Share" -AccountIdsToAdd "123456789012"
```
+  For API details, see [ModifyDocumentPermission](https://docs.aws.amazon.com/powershell/v4/reference) in *AWS Tools for PowerShell Cmdlet Reference (V4)*. 

**Tools for PowerShell V5**  
**Example 1: This example adds "share" permissions to all accounts for a document. There is no output if the command succeeds.**  

```powershell
Edit-SSMDocumentPermission -Name "RunShellScript" -PermissionType "Share" -AccountIdsToAdd all
```
**Example 2: This example adds "share" permissions to a specific account for a document. There is no output if the command succeeds.**  

```powershell
Edit-SSMDocumentPermission -Name "RunShellScriptNew" -PermissionType "Share" -AccountIdsToAdd "123456789012"
```
+  For API details, see [ModifyDocumentPermission](https://docs.aws.amazon.com/powershell/v5/reference) in *AWS Tools for PowerShell Cmdlet Reference (V5)*. 

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/ssm/scenarios/ssm_document_sharing#code-examples). 

```python
    def modify_document_permission(
        self,
        name: str,
        permission_type: str = "Share",
        account_ids_to_add: Optional[List[str]] = None,
        account_ids_to_remove: Optional[List[str]] = None,
    ) -> None:
        """
        Shares or un-shares an SSM document with specified AWS account IDs.

        :param name: The name of the document to modify permissions for.
        :param permission_type: The permission type (only 'Share' is valid).
        :param account_ids_to_add: AWS account IDs to grant access to.
        :param account_ids_to_remove: AWS account IDs to revoke access from.
        """
        if account_ids_to_add is None:
            account_ids_to_add = list()
        if account_ids_to_remove is None:
            account_ids_to_remove = list()
        try:
            params = dict()
            params["Name"] = name
            params["PermissionType"] = permission_type
            if account_ids_to_add:
                params["AccountIdsToAdd"] = account_ids_to_add
            if account_ids_to_remove:
                params["AccountIdsToRemove"] = account_ids_to_remove
            self.ssm_client.modify_document_permission(**params)
            logger.info(
                "Modified document permissions for '%s'. Added: %s, Removed: %s.",
                name,
                account_ids_to_add,
                account_ids_to_remove,
            )
        except ClientError as err:
            if err.response["Error"]["Code"] == "DocumentPermissionLimit":
                logger.error(
                    "Document '%s' cannot be shared with more accounts. "
                    "Max 1,000 accounts total, 20 per call. Use RAM for "
                    "organization/OU-level sharing instead.",
                    name,
                )
            raise
```
+  For API details, see [ModifyDocumentPermission](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/ModifyDocumentPermission) in *AWS SDK for Python (Boto3) API Reference*. 

------

For a complete list of AWS SDK developer guides and code examples, see [Using this service with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.