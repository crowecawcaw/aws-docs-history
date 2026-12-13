

# Share documents with organizations and organizational units using an AWS SDK

The following code example shows how to share documents with organizations and organizational units by using resource shares.
+ Check that an organization exists, and create two organizational units to share with.
+ Create a document to share.
+ Share the document with an organization or organizational unit by using a resource share.
+ Verify the resource share.
+ Add a second organizational unit to the resource share.
+ Compare sharing with a resource share to sharing with individual accounts, using a second document.
+ List documents to confirm visibility.
+ Clean up all resources in the correct dependency order.

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/ssm/scenarios/ssm_document_sharing#code-examples). 
Run an interactive scenario at a command prompt. The account must be part of an organization.  

```python
class ShareSsmDocumentsScenario:
    """
    Runs an interactive scenario demonstrating how to share SSM documents
    with AWS Organizations and OUs using AWS Resource Access Manager (RAM).
    """

    def __init__(
        self,
        ssm_wrapper: SsmDocumentWrapper,
        ram_wrapper: RamWrapper,
        sts_client: boto3.client,
        org_setup: OrganizationSetup,
    ):
        """
        :param ssm_wrapper: An instance of SsmDocumentWrapper for SSM operations.
        :param ram_wrapper: An instance of RamWrapper for RAM operations.
        :param sts_client: A Boto3 STS client to look up the current account ID.
        :param org_setup: An instance of OrganizationSetup that creates the
                          organization resources when they are needed.
        """
        self.ssm_wrapper = ssm_wrapper
        self.ram_wrapper = ram_wrapper
        self.sts_client = sts_client
        self.org_setup = org_setup
        self.document_name = None
        self.resource_share_arn = None
        self.second_ou_arn = None
        self.direct_share_account_id = None
        self.direct_document_name = None
        self.account_id = None
        self.stack_name = None
        self.principal_arn = None
        self.suggested_second_ou_arn = None

    def run_scenario(self) -> None:
        """
        Runs the full scenario demonstrating SSM document sharing via RAM.
        """
        print("=" * 70)
        print("Welcome to the SSM Document Sharing with Organizations/OUs Scenario")
        print("=" * 70)
        print(
            "\nThis scenario demonstrates how to create an SSM document and share\n"
            "it across an AWS Organization or specific Organizational Units (OUs)\n"
            "using AWS Resource Access Manager (RAM).\n"
        )

        # Nothing has been created yet, so if there is no organization the
        # scenario can end here without a cleanup question.
        organization = self._check_organization()
        if organization is None:
            return

        try:
            self._setup_organization(organization)
            self._setup()
            self._step1_share_via_ram()
            self._step2_verify_ram_share()
            self._step3_add_additional_ou()
            self._step4_verify_ram_principals()
            self._step5_direct_account_sharing()
            self._step6_list_documents()
        finally:
            cleanup = q.ask(
                "\nDo you want to clean up all resources created by this "
                "scenario? (y/n) ",
                q.is_yesno,
            )
            if cleanup:
                self._cleanup()
            else:
                print("Skipping cleanup. Resources remain active.")

        print("\n" + "=" * 70)
        print("Scenario complete!")
        print("=" * 70)

    def _get_account_id(self) -> str:
        """
        Gets the ID of the current account. The ID is looked up once and reused.

        :return: The account ID.
        """
        if self.account_id is None:
            self.account_id = self.sts_client.get_caller_identity()["Account"]
        return self.account_id

    def _check_organization(self) -> Optional[Dict[str, Any]]:
        """
        Looks up the organization that the account belongs to. The scenario shares
        documents with an organization or OU, so it needs one. If the account has
        none, this explains how to create one and asks the user to run the
        scenario again. Nothing is created in that case.

        :return: The organization, or None if the account isn't part of one.
        """
        organization = self.org_setup.get_organization()
        if organization is None:
            print("\n--- Organization Required ---\n")
            print(
                "This account is not part of an AWS Organization. Sharing a document\n"
                "with an organization or OU requires one, so the scenario can't\n"
                "continue.\n"
                "\nTo create an organization, see:\n"
                f"{CREATE_ORGANIZATION_URL}\n"
                "\nWhen the organization exists, run this scenario again.\n"
                "Nothing was created, so there is nothing to clean up."
            )
        return organization

    def _setup_organization(self, organization: Dict[str, Any]) -> None:
        """
        Makes sure OUs are available to share with. In the organization's
        management account, offers to create two OUs with a CloudFormation stack
        and to turn on RAM sharing with the organization. In a member account, the
        user is asked for existing OU ARNs later in the scenario.

        :param organization: The organization that the account belongs to.
        """
        print("\n--- Setup: Organization Resources ---\n")

        account_id = self._get_account_id()
        # The organization ARN contains the ID of the management account.
        management_account_id = organization["Arn"].split(":")[4]
        if management_account_id != account_id:
            print(
                f"This account belongs to organization {organization['Id']}, but\n"
                "it is a member account. Only the management account can create\n"
                "OUs or enable RAM sharing, so you will be asked for existing\n"
                "OU ARNs instead.\n"
            )
            return
        print(
            f"This account is the management account of organization "
            f"{organization['Id']}.\n"
            "\nThe scenario can create two OUs under the root of this organization\n"
            "and turn on RAM sharing with the organization. RAM sharing applies to\n"
            "the whole organization, so cleanup deletes the OUs but leaves it on.\n"
        )
        create = q.ask(
            "Create two OUs and turn on RAM sharing with this organization? " "(y/n) ",
            q.is_yesno,
        )
        if not create:
            print("Skipping. You will be asked for existing ARNs instead.")
            return
        root_id = self.org_setup.get_root_id()

        # Record the name first so cleanup can delete the stack even if it fails.
        self.stack_name = f"ssm-document-sharing-{uuid.uuid4().hex[:8]}"
        outputs = self.org_setup.deploy_stack(self.stack_name, root_id)
        self.principal_arn = outputs["PrimaryOuArn"]
        self.suggested_second_ou_arn = outputs["SecondaryOuArn"]
        print(f"Created OU: {self.principal_arn}")
        print(f"Created OU: {self.suggested_second_ou_arn}")

        print("\nEnabling RAM sharing with the organization...")
        self.org_setup.enable_ram_sharing()
        print("RAM sharing with the organization is enabled.")
        q.ask("\nPress Enter to continue...")

    def _setup(self) -> None:
        """
        Sets up the scenario by creating an SSM Automation document.
        """
        print("\n--- Setup: Creating an SSM Automation Document ---\n")

        account_id = self._get_account_id()
        region = self.ssm_wrapper.ssm_client.meta.region_name
        print(f"Current account: {account_id}")
        print(f"Current region:  {region}\n")

        tags = [
            {"Key": "Purpose", "Value": "OrgSharing"},
            {"Key": "ManagedBy", "Value": "CentralOps"},
        ]
        while True:
            document_name = q.ask(
                "Enter a unique name for the SSM document "
                "(e.g., OrgShared-PatchBaseline-Automation): ",
                q.non_empty,
            )
            print(f"\nCreating SSM Automation document '{document_name}'...")
            try:
                doc_desc = self.ssm_wrapper.create_document(
                    name=document_name,
                    content=SAMPLE_AUTOMATION_CONTENT,
                    document_type="Automation",
                    document_format="YAML",
                    tags=tags,
                )
            except ClientError as err:
                if err.response["Error"]["Code"] != "DocumentAlreadyExists":
                    raise
                print(
                    f"A document named '{document_name}' already exists. "
                    "The scenario doesn't change documents it didn't create.\n"
                    "Enter a different name.\n"
                )
                continue
            break
        # Record the name only now that this scenario has created the document, so
        # that cleanup never deletes a document that already existed.
        self.document_name = document_name
        status = doc_desc.get("Status", "Unknown")
        print(f"Document created with status: {status}")

        # Verify the document
        print(f"\nVerifying document '{self.document_name}'...")
        doc = self.ssm_wrapper.describe_document(self.document_name)
        print(f"  Status:       {doc.get('Status')}")
        print(f"  Owner:        {doc.get('Owner')}")
        print(f"  DocumentType: {doc.get('DocumentType')}")
        q.ask("\nPress Enter to continue...")

    def _step1_share_via_ram(self) -> None:
        """
        Step 1: Share the SSM document with an organization or OU using RAM.
        """
        print("\n--- Step 1: Share the Document Using RAM ---\n")
        print(
            "To share the document via RAM, you need the ARN of the SSM document\n"
            "and the ARN of the target organization or OU.\n"
        )

        account_id = self._get_account_id()
        region = self.ssm_wrapper.ssm_client.meta.region_name
        document_arn = (
            f"arn:aws:ssm:{region}:{account_id}:document/{self.document_name}"
        )
        print(f"SSM Document ARN: {document_arn}\n")

        if self.principal_arn:
            principal_arn = self.principal_arn
            print(
                f"Sharing with the OU created for this scenario:\n  {principal_arn}\n"
            )
        else:
            principal_arn = q.ask(
                "Enter the ARN of the target organization or OU\n"
                "(e.g., arn:aws:organizations::123456789012:organization/o-exampleorgid\n"
                " or   arn:aws:organizations::123456789012:ou/o-orgid/ou-rootid-ouid): ",
                q.non_empty,
            )

        share_name = q.ask(
            "\nEnter a name for the RAM resource share (e.g., SSM-Document-OrgShare): ",
            q.non_empty,
        )

        print(f"\nCreating RAM resource share '{share_name}'...")
        # RAM can take a few minutes to recognize newly created OUs, and the
        # organization itself right after sharing is turned on. Until then,
        # CreateResourceShare fails with UnknownResourceException, so retry.
        max_attempts = 24
        resource_share = dict()  # The loop either sets this or raises.
        for attempt in range(1, max_attempts + 1):
            try:
                resource_share = self.ram_wrapper.create_resource_share(
                    name=share_name,
                    resource_arns=[document_arn],
                    principals=[principal_arn],
                    allow_external_principals=False,
                    # RAM tags use lowercase "key" and "value". SSM tags, as used
                    # when creating the document, use "Key" and "Value".
                    tags=[{"key": "Feature", "value": "SsmDocumentSharing"}],
                )
                break
            except ClientError as err:
                if err.response["Error"]["Code"] != "UnknownResourceException":
                    raise
                if attempt == max_attempts:
                    self._explain_share_not_ready()
                    raise
                print(
                    "RAM doesn't recognize the OU yet. This is normal for a few "
                    "minutes after an OU is created or sharing is enabled.\n"
                    "Waiting 15 seconds and trying again "
                    f"(attempt {attempt} of {max_attempts})..."
                )
                time.sleep(15)
        self.resource_share_arn = resource_share.get("resourceShareArn")
        share_status = resource_share.get("status")
        print("Resource share created:")
        print(f"  ARN:    {self.resource_share_arn}")
        print(f"  Status: {share_status}")
        q.ask("\nPress Enter to continue...")

    def _explain_share_not_ready(self) -> None:
        """
        Explains what to do when RAM still doesn't recognize the OU after every
        retry. The question about cleanup follows this message.
        """
        if self.stack_name:
            reason = (
                "RAM hasn't finished setting up sharing with the organization, so\n"
                "the share wasn't created. This can happen the first time RAM sharing\n"
                "is turned on, and it can take longer than this scenario waits.\n"
                "\nIt is safe to run the scenario again. When you choose to create the\n"
                "OUs, setup turns RAM sharing on again."
            )
        else:
            reason = (
                "RAM doesn't recognize the OU, so the share wasn't created. Check\n"
                "that the OU ARN is correct and that RAM sharing with the organization\n"
                "is turned on in the management account. Then run the scenario again."
            )
        print(f"\n{reason}\nYou will be asked whether to clean up what was created.")

    def _step2_verify_ram_share(self) -> None:
        """
        Step 2: Verify the RAM resource share status.
        """
        print("\n--- Step 2: Verify the RAM Resource Share ---\n")

        print("Waiting a few seconds for the resource share to activate...")
        time.sleep(5)

        shares = self.ram_wrapper.get_resource_shares(
            resource_owner="SELF",
            resource_share_arns=[self.resource_share_arn],
        )

        if shares:
            share = shares[0]
            print("Resource share details:")
            print(f"  Name:            {share.get('name')}")
            print(f"  ARN:             {share.get('resourceShareArn')}")
            print(f"  Owning Account:  {share.get('owningAccountId')}")
            print(f"  Status:          {share.get('status')}")
            creation_time = share.get("creationTime")
            if creation_time:
                print(f"  Created:         {creation_time}")
        else:
            print("No resource share found with the specified ARN.")

        q.ask("\nPress Enter to continue...")

    def _step3_add_additional_ou(self) -> None:
        """
        Step 3: Add an additional OU principal to the resource share.
        """
        print("\n--- Step 3: Add an Additional OU to the Resource Share ---\n")

        add_ou = q.ask(
            "Would you like to add a second OU to the resource share? (y/n) ",
            q.is_yesno,
        )
        if not add_ou:
            print("Skipping additional OU association.")
            return

        if self.suggested_second_ou_arn:
            self.second_ou_arn = self.suggested_second_ou_arn
            print(
                f"Using the second OU created for this scenario:\n  {self.second_ou_arn}"
            )
        else:
            self.second_ou_arn = q.ask(
                "\nEnter the ARN of the second OU\n"
                "(e.g., arn:aws:organizations::123456789012:ou/o-orgid/ou-rootid-secondouid): ",
                q.non_empty,
            )

        print(f"\nAssociating OU '{self.second_ou_arn}' with the resource share...")
        associations = self.ram_wrapper.associate_resource_share(
            resource_share_arn=self.resource_share_arn,
            principals=[self.second_ou_arn],
        )

        for assoc in associations:
            print(f"  Association type: {assoc.get('associationType')}")
            print(f"  Status:           {assoc.get('status')}")
            print(f"  Entity:           {assoc.get('associatedEntity')}")

        q.ask("\nPress Enter to continue...")

    def _step4_verify_ram_principals(self) -> None:
        """
        Step 4: Verify the resource share from RAM after adding principals.

        A document shared through RAM is managed by RAM. SSM rejects
        DescribeDocumentPermission and ModifyDocumentPermission for it with an
        InvalidDocumentOperation error, so the sharing state is read from RAM.
        """
        print("\n--- Step 4: Verify the Resource Share from RAM ---\n")
        print(
            "A document shared through RAM is managed by RAM, so SSM's\n"
            "account-level permission APIs don't apply to it. RAM reports\n"
            "the sharing state instead.\n"
        )

        shares = self.ram_wrapper.get_resource_shares(
            resource_owner="SELF",
            resource_share_arns=[self.resource_share_arn],
        )
        if shares:
            share = shares[0]
            print(f"Resource share '{share.get('name')}':")
            print(f"  Status:                    {share.get('status')}")
            print(
                f"  Allows external principals: "
                f"{share.get('allowExternalPrincipals')}"
            )
            print(f"  Last updated:              {share.get('lastUpdatedTime')}")
        else:
            print("No resource share found with the specified ARN.")

        q.ask("\nPress Enter to continue...")

    def _step5_direct_account_sharing(self) -> None:
        """
        Step 5: Demonstrate traditional account-level sharing for comparison,
        using a second document that is not shared through RAM.
        """
        print("\n--- Step 5: Direct Account-Level Sharing (Comparison) ---\n")
        print(
            "For comparison, this step shows the traditional method of sharing\n"
            "with individual accounts using ModifyDocumentPermission. This method\n"
            "is limited to 1,000 accounts total (20 per API call), while RAM can\n"
            "share with entire organizations or OUs.\n"
            "\nA document shared through RAM can't also be shared this way, so\n"
            "this step creates a second document.\n"
        )

        do_direct = q.ask(
            "Would you like to demonstrate direct account sharing? (y/n) ",
            q.is_yesno,
        )
        if not do_direct:
            print("Skipping direct account sharing demonstration.")
            return

        direct_document_name = f"{self.document_name}-direct"
        print(f"\nCreating SSM Automation document '{direct_document_name}'...")
        try:
            self.ssm_wrapper.create_document(
                name=direct_document_name,
                content=SAMPLE_AUTOMATION_CONTENT,
                document_type="Automation",
                document_format="YAML",
            )
        except ClientError as err:
            if err.response["Error"]["Code"] != "DocumentAlreadyExists":
                raise
            print(
                f"A document named '{direct_document_name}' already exists, so "
                "this step is skipped. The scenario doesn't change documents it "
                "didn't create."
            )
            return
        # Record the name only now that this scenario has created the document.
        self.direct_document_name = direct_document_name

        self.direct_share_account_id = q.ask(
            "\nEnter an AWS account ID to share with (e.g., 444455556666): ",
            q.non_empty,
        )

        print(
            f"\nSharing document '{self.direct_document_name}' with account "
            f"'{self.direct_share_account_id}'..."
        )
        self.ssm_wrapper.modify_document_permission(
            name=self.direct_document_name,
            permission_type="Share",
            account_ids_to_add=[self.direct_share_account_id],
        )
        print("Direct sharing applied successfully.")

        print("\nVerifying permissions with DescribeDocumentPermission...")
        permissions = self.ssm_wrapper.describe_document_permission(
            name=self.direct_document_name, permission_type="Share"
        )
        account_ids = permissions.get("AccountIds", list())
        print(f"Document is now shared with accounts: {account_ids}")

        q.ask("\nPress Enter to continue...")

    def _step6_list_documents(self) -> None:
        """
        Step 6: List documents to confirm visibility.
        """
        print("\n--- Step 6: List Documents to Confirm Visibility ---\n")

        filters = [{"Key": "Owner", "Values": ["Self"]}]
        documents = self.ssm_wrapper.list_documents(filters=filters)

        found = False
        print("Your SSM documents (owned by Self):")
        for doc in documents:
            doc_name = doc.get("Name", "")
            doc_type = doc.get("DocumentType", "")
            doc_owner = doc.get("Owner", "")
            if doc_name == self.document_name:
                print(f"  *** {doc_name} (Type: {doc_type}, Owner: {doc_owner}) ***")
                found = True
            else:
                print(f"      {doc_name} (Type: {doc_type}, Owner: {doc_owner})")

        if found:
            print(f"\nDocument '{self.document_name}' confirmed in list.")
        else:
            print(f"\nWarning: Document '{self.document_name}' not found in list.")

        q.ask("\nPress Enter to continue...")

    def delete_resource_share_when_ready(
        self, resource_share_arn: str, timeout_seconds: int = 60
    ) -> bool:
        """
        Deletes a resource share. A share can't be deleted while one of its
        associations is still being updated, which fails with an
        InvalidStateTransitionException. This waits and tries again until the
        share is deleted or the timeout passes.

        :param resource_share_arn: The ARN of the resource share to delete.
        :param timeout_seconds: How long to keep trying, in seconds.
        :return: True if the share was deleted.
        :raise ClientError: If the deletion fails for any other reason, or if it
                            still fails when the timeout passes.
        """
        deadline = time.monotonic() + timeout_seconds
        while True:
            try:
                return self.ram_wrapper.delete_resource_share(resource_share_arn)
            except ClientError as err:
                if (
                    err.response["Error"]["Code"] != "InvalidStateTransitionException"
                    or time.monotonic() >= deadline
                ):
                    raise
                print(
                    "  The share is still being updated. Waiting 5 seconds and "
                    "trying again..."
                )
                time.sleep(5)

    def _cleanup(self) -> None:
        """
        Cleans up all resources in the correct dependency order.
        """
        print("\n--- Cleanup ---\n")

        # 1. Remove additional OU from resource share (if added)
        if self.second_ou_arn and self.resource_share_arn:
            print(f"Removing OU '{self.second_ou_arn}' from resource share...")
            try:
                associations = self.ram_wrapper.disassociate_resource_share(
                    resource_share_arn=self.resource_share_arn,
                    principals=[self.second_ou_arn],
                )
                for assoc in associations:
                    print(f"  Disassociation status: {assoc.get('status')}")
                time.sleep(3)
            except ClientError as err:
                logger.error("Error disassociating OU: %s", err)

        # 2. Delete the RAM resource share
        if self.resource_share_arn:
            print(f"\nDeleting RAM resource share '{self.resource_share_arn}'...")
            try:
                success = self.delete_resource_share_when_ready(self.resource_share_arn)
                print(f"  Deletion successful: {success}")
                time.sleep(3)
            except ClientError as err:
                logger.error("Error deleting resource share: %s", err)

        # 3. Remove direct account-level sharing and delete the second document
        if self.direct_document_name:
            if self.direct_share_account_id:
                print(
                    f"\nRemoving direct sharing of '{self.direct_document_name}' "
                    f"with account '{self.direct_share_account_id}'..."
                )
                try:
                    self.ssm_wrapper.modify_document_permission(
                        name=self.direct_document_name,
                        permission_type="Share",
                        account_ids_to_remove=[self.direct_share_account_id],
                    )
                    print("  Direct sharing removed.")
                except ClientError as err:
                    logger.error("Error removing direct sharing: %s", err)
            print(f"\nDeleting SSM document '{self.direct_document_name}'...")
            try:
                self.ssm_wrapper.delete_document(self.direct_document_name)
                print("  Document deleted successfully.")
            except ClientError as err:
                logger.error("Error deleting document: %s", err)

        # 4. Delete the SSM document
        if self.document_name:
            print(f"\nDeleting SSM document '{self.document_name}'...")
            try:
                self.ssm_wrapper.delete_document(self.document_name)
                print("  Document deleted successfully.")
            except ClientError as err:
                logger.error("Error deleting document: %s", err)

        # 5. Delete the stack that created the OUs (if any)
        if self.stack_name:
            print(
                f"\nDeleting stack '{self.stack_name}', which removes the OUs. "
                "This can take a few minutes..."
            )
            try:
                self.org_setup.delete_stack(self.stack_name)
                print("  Stack deleted successfully.")
            except (ClientError, WaiterError) as err:
                logger.error(
                    "Error deleting stack %s. Delete it manually in the "
                    "AWS CloudFormation console: %s",
                    self.stack_name,
                    err,
                )

        print("\nCleanup complete.")
```
Create a class that wraps document operations.  

```python
class SsmDocumentWrapper:
    """Encapsulates AWS Systems Manager document operations."""

    def __init__(self, ssm_client: boto3.client):
        """
        :param ssm_client: A Boto3 SSM client.
        """
        self.ssm_client = ssm_client

    @classmethod
    def from_client(cls) -> "SsmDocumentWrapper":
        """
        Instantiates this class from a default Boto3 SSM client.

        :return: An instance of SsmDocumentWrapper.
        """
        ssm_client = boto3.client("ssm")
        return cls(ssm_client)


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


    def list_documents(
        self,
        filters: Optional[List[Dict[str, Any]]] = None,
    ) -> List[Dict[str, Any]]:
        """
        Lists SSM documents in the current account and Region using pagination.

        :param filters: Optional list of DocumentKeyValuesFilter objects.
        :return: A list of document identifiers.
        """
        if filters is None:
            filters = list()
        try:
            documents = list()
            params = dict()
            if filters:
                params["Filters"] = filters
            paginator = self.ssm_client.get_paginator("list_documents")
            for page in paginator.paginate(**params):
                documents.extend(page.get("DocumentIdentifiers", list()))
            logger.info("Listed %d SSM document(s).", len(documents))
            return documents
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidFilterKey":
                logger.error(
                    "Invalid filter key. Supported keys: Owner, Name, "
                    "PlatformTypes, DocumentType, TargetType."
                )
            raise
```
Create a class that wraps resource share operations.  

```python
class RamWrapper:
    """Encapsulates AWS Resource Access Manager (RAM) operations."""

    def __init__(self, ram_client: boto3.client):
        """
        :param ram_client: A Boto3 RAM client.
        """
        self.ram_client = ram_client

    @classmethod
    def from_client(cls) -> "RamWrapper":
        """
        Instantiates this class from a default Boto3 RAM client.

        :return: An instance of RamWrapper.
        """
        ram_client = boto3.client("ram")
        return cls(ram_client)


    def create_resource_share(
        self,
        name: str,
        resource_arns: Optional[List[str]] = None,
        principals: Optional[List[str]] = None,
        allow_external_principals: bool = False,
        tags: Optional[List[Dict[str, str]]] = None,
    ) -> Dict[str, Any]:
        """
        Creates a resource share with specified resources and principals.

        :param name: A descriptive name for the resource share.
        :param resource_arns: List of ARNs of resources to include in the share.
        :param principals: List of principal ARNs (orgs, OUs, or accounts) to share with.
        :param allow_external_principals: Whether to allow sharing outside the org.
        :param tags: Optional list of tags to attach to the resource share. RAM tags
                     use lowercase keys, such as {"key": "Name", "value": "Demo"}.
                     SSM tags use capitalized keys, such as
                     {"Key": "Name", "Value": "Demo"}.
        :return: The resource share object from the response.
        """
        if resource_arns is None:
            resource_arns = list()
        if principals is None:
            principals = list()
        if tags is None:
            tags = list()
        try:
            params = dict()
            params["name"] = name
            # Always send this value. The RAM default is true, so leaving it out
            # would allow sharing with accounts outside your organization.
            params["allowExternalPrincipals"] = allow_external_principals
            if resource_arns:
                params["resourceArns"] = resource_arns
            if principals:
                params["principals"] = principals
            if tags:
                params["tags"] = tags
            response = self.ram_client.create_resource_share(**params)
            resource_share = response.get("resourceShare", dict())
            logger.info(
                "Created RAM resource share '%s' with status '%s'.",
                name,
                resource_share.get("status"),
            )
            return resource_share
        except ClientError as err:
            if err.response["Error"]["Code"] == "MalformedArnException":
                logger.error(
                    "Malformed ARN in request. Verify resource ARN format "
                    "(arn:aws:ssm:region:account-id:document/name) and "
                    "principal ARN format "
                    "(arn:aws:organizations::account-id:organization/o-id)."
                )
            raise


    def associate_resource_share(
        self,
        resource_share_arn: str,
        resource_arns: Optional[List[str]] = None,
        principals: Optional[List[str]] = None,
    ) -> List[Dict[str, Any]]:
        """
        Adds principals or resources to an existing resource share.

        :param resource_share_arn: The ARN of the resource share to update.
        :param resource_arns: Optional list of resource ARNs to add.
        :param principals: Optional list of principal ARNs to add.
        :return: List of resource share association objects.
        """
        if resource_arns is None:
            resource_arns = list()
        if principals is None:
            principals = list()
        try:
            params = dict()
            params["resourceShareArn"] = resource_share_arn
            if resource_arns:
                params["resourceArns"] = resource_arns
            if principals:
                params["principals"] = principals
            response = self.ram_client.associate_resource_share(**params)
            associations = response.get("resourceShareAssociations", list())
            logger.info(
                "Associated %d item(s) with resource share '%s'.",
                len(associations),
                resource_share_arn,
            )
            return associations
        except ClientError as err:
            if err.response["Error"]["Code"] == "OperationNotPermittedException":
                logger.error(
                    "Not permitted to associate with resource share '%s'. "
                    "Verify IAM permissions include ram:AssociateResourceShare "
                    "and that AWS Organizations integration is enabled in RAM.",
                    resource_share_arn,
                )
            raise


    def get_resource_shares(
        self,
        resource_owner: str = "SELF",
        resource_share_arns: Optional[List[str]] = None,
    ) -> List[Dict[str, Any]]:
        """
        Retrieves details about resource shares you own or that are shared
        with you. Uses a paginator, so the results include every page.

        :param resource_owner: 'SELF' for owned shares, 'OTHER-ACCOUNTS' for shares
                               received from others.
        :param resource_share_arns: Optional list of resource share ARNs to filter by.
        :return: List of resource share objects.
        """
        if resource_share_arns is None:
            resource_share_arns = list()
        try:
            params = dict()
            params["resourceOwner"] = resource_owner
            if resource_share_arns:
                params["resourceShareArns"] = resource_share_arns
            shares = list()
            paginator = self.ram_client.get_paginator("get_resource_shares")
            for page in paginator.paginate(**params):
                shares.extend(page.get("resourceShares", list()))
            logger.info("Retrieved %d resource share(s).", len(shares))
            return shares
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidParameterException":
                logger.error(
                    "Invalid parameter. Verify resourceOwner is 'SELF' or "
                    "'OTHER-ACCOUNTS' and ARNs are properly formatted."
                )
            raise


    def disassociate_resource_share(
        self,
        resource_share_arn: str,
        resource_arns: Optional[List[str]] = None,
        principals: Optional[List[str]] = None,
    ) -> List[Dict[str, Any]]:
        """
        Removes principals or resources from a resource share.

        :param resource_share_arn: The ARN of the resource share to update.
        :param resource_arns: Optional list of resource ARNs to remove.
        :param principals: Optional list of principal ARNs to remove.
        :return: List of resource share association objects.
        """
        if resource_arns is None:
            resource_arns = list()
        if principals is None:
            principals = list()
        try:
            params = dict()
            params["resourceShareArn"] = resource_share_arn
            if resource_arns:
                params["resourceArns"] = resource_arns
            if principals:
                params["principals"] = principals
            response = self.ram_client.disassociate_resource_share(**params)
            associations = response.get("resourceShareAssociations", list())
            logger.info(
                "Disassociated %d item(s) from resource share '%s'.",
                len(associations),
                resource_share_arn,
            )
            return associations
        except ClientError as err:
            if err.response["Error"]["Code"] == "UnknownResourceException":
                logger.error(
                    "Resource share or principal not found. Verify the resource "
                    "share ARN '%s' exists and the principal is currently "
                    "associated.",
                    resource_share_arn,
                )
            raise


    def delete_resource_share(self, resource_share_arn: str) -> bool:
        """
        Deletes the specified resource share.

        :param resource_share_arn: The ARN of the resource share to delete.
        :return: True if deletion was successful.
        """
        try:
            response = self.ram_client.delete_resource_share(
                resourceShareArn=resource_share_arn
            )
            success = response.get("returnValue", False)
            logger.info("Deleted resource share '%s': %s.", resource_share_arn, success)
            return success
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidStateTransitionException":
                logger.error(
                    "Resource share '%s' is not in a valid state for deletion. "
                    "Ensure all associations are removed and the share is ACTIVE.",
                    resource_share_arn,
                )
            raise
```
+ For API details, see the following topics in *AWS SDK for Python (Boto3) API Reference*.
  + [CreateDocument](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/CreateDocument)
  + [DeleteDocument](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/DeleteDocument)
  + [DescribeDocument](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/DescribeDocument)
  + [DescribeDocumentPermission](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/DescribeDocumentPermission)
  + [ListDocuments](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/ListDocuments)
  + [ModifyDocumentPermission](https://docs.aws.amazon.com/goto/boto3/ssm-2014-11-06/ModifyDocumentPermission)

------

For a complete list of AWS SDK developer guides and code examples, see [Using this service with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.