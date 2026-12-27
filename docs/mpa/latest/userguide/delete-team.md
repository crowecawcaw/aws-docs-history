

# Delete an approval team

When you sign in to your organization's management account, you can request to delete your approval teams by navigating to the Multi-party approval console. This creates an approval session for the request if the team is active.

## Delete an approval team
<a name="delete-team-steps"></a>

To delete a team, complete the following steps.

 **Minimum permissions** 

To delete a team, you need permission to run the following actions:
+ `mpa:DeleteInactiveApprovalTeamVersion` (If deleting an inactive team)
+ `mpa:StartActiveApprovalTeamDeletion` (If deleting an active team)

If you are using the AWS Management Console, you also need permission to run the following actions:
+ `kms:Decrypt`
+ `organizations:DescribeOrganization`
+ `organizations:ListDelegatedAdministrators`
+ `sso:DescribeInstance`
+ `sso:GetSharedSsoConfiguration`
+ `sso:ListInstances`
+ `sso-directory:DescribeUsers`
+ `sso-directory:SearchUsers`

------
#### [ AWS Management Console ]

**To delete a team**

1. Open the Organizations console at [https://console.aws.amazon.com/organizations/](https://console.aws.amazon.com/organizations/).

1. On the left navigation, choose **Multi-party approval**.

1. On the **Team** column, select a team to view its details.

1. On the team page, choose **Delete**.

1. On the **Delete team** dialog box, confirm the deletion and choose **Delete approval team**.

------
#### [ AWS CLI & AWS SDKs ]

**To delete a team**  
You can use one of the following operations:
+ AWS CLI: [list-approval-teams](https://docs.aws.amazon.com/cli/latest/reference/mpa/list-approval-teams.html), [start-active-approval-team-deletion](https://docs.aws.amazon.com/cli/latest/reference/mpa/start-active-approval-team-deletion.html), and [delete-inactive-approval-team-version](https://docs.aws.amazon.com/cli/latest/reference/mpa/delete-inactive-approval-team-version.html)

  1. Run the following command to return a list of Amazon Resource Names (ARNs) for your teams:

     ```bash
     $ C:\> aws mpa list-approval-teams
     ```

  1. **For active teams**

     Run the following command to request to delete an active team:

     ```bash
     $ C:\> aws mpa start-active-approval-team-deletion \
       --arn arn:aws:mpa:{{region}}:{{123456789012}}:approval-team/{{TeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}
     ```

     **For inactive teams**

     Run the following command to get the version ID:

     ```bash
     $ C:\> aws mpa get-approval-team --arn arn:aws:mpa:{{region}}:{{123456789012}}:approval-team/{{TeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}
     ```

     Run the following command to delete an inactive team:

     ```bash
     $ C:\> aws mpa delete-inactive-approval-team-version \
       --arn arn:aws:mpa:{{region}}:{{123456789012}}:approval-team/{{TeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}} \
       --version-id {{string}}
     ```
+ AWS SDKs: [ListApprovalTeams](https://docs.aws.amazon.com/mpa/latest/APIReference/API_ListApprovalTeams.html), [StartActiveApprovalTeamDeletion](https://docs.aws.amazon.com/mpa/latest/APIReference/API_StartActiveApprovalTeamDeletion.html), and [DeleteInactiveApprovalTeamVersion](https://docs.aws.amazon.com/mpa/latest/APIReference/API_DeleteInactiveApprovalTeamVersion.html)

------

**What to do next**  
After you request to delete an active team, the workflow status is **Delete pending locking** while Multi-party approval checks with integrated services that support deletion protection. If no service denies the request, the workflow status changes to **Delete pending approval** and the approval session starts. If the workflow status changes to **Delete failed validation**, see [Deletion protection](#delete-team-deletion-protection). You can monitor the team status in the Multi-party approval console or using the AWS CLI & AWS SDKs. For more information, see [View team](admin-view-team.md). To cancel a request, see [Cancel session](cancel-session.md).

## Considerations
<a name="delete-team-considerations"></a>

### Deletions of active teams require team approval
<a name="delete-team-approval"></a>

The request to delete an active team must be approved by the team. If the team is inactive, you do not need team approval.

### Deletion protection
<a name="delete-team-deletion-protection"></a>

Some integrated services prevent you from deleting an approval team while the team protects one of their resources. For example, Multi-party approval for AWS Organizations prevents you from deleting a team that protects the primary email address of your management account.

When you request to delete an active team, Multi-party approval first checks with these services. While the check is in progress, the team's workflow status is **Delete pending locking**. If a service reports that the team still protects one of its resources, the service denies the request, and the workflow status changes to **Delete failed validation**. The team stays active and continues to protect its resources.

To see which services denied the request, use one of the following methods:
+ In the Multi-party approval console, view the error banner on the team details page. The banner lists the services that denied the request.
+ If you use the API, call [GetApprovalTeam](https://docs.aws.amazon.com/mpa/latest/APIReference/API_GetApprovalTeam.html). When the workflow status is `DELETE_FAILED_VALIDATION`, the response includes `DeletionFailureDetails`, a list with the `ServiceName` of each service that denied the request.

To delete the team, open the console for each service that denied the request. In each console, remove the team from the resource or assign a different team. Then request to delete the team again.

Other integrated services don't prevent you from deleting a team that protects their resources. These services provide workflows for reassigning protected resources to available teams. For more information, see the **Learn more** column in [What operations are currently supported with Multi-party approval](what-is.md#mpa-integrations-supported).