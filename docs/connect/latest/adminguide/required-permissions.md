

# Assign permissions to create and run tests in Connect Customer

The following security profile permissions control who can view, create, edit, publish, run, and delete test cases in Connect Customer, including test cases that use a synthetic customer. These permissions are in the **Test Management** section of the **Security profiles** page. By default, the Admin security profile includes all Test Management permissions. To give other users access, add these permissions to their security profile.

The following screenshot shows the **Test Management** section with the Test Cases row and its permissions selected.

![The Test Management section of the Security profiles page, showing the Test Cases permissions View, Edit, Create, Remove, Execute, and Publish.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-security-profile-test-management.png)


**Test Cases permissions**


| Permission | What it enables | 
| --- | --- | 
| Test Cases – View | View test cases, their settings, and their test run results. You see detailed results only for test cases you have permission to view. | 
| Test Cases – Create | Create test cases, including configuring the scenario and persona for a synthetic customer. | 
| Test Cases – Edit | Change a test case's settings, scenario, persona, and interaction groups. | 
| Test Cases – Publish | Publish a saved test case so it can run. | 
| Test Cases – Execute | Run test cases and end a test run that is in progress. | 
| Test Cases – Remove | Delete test cases. | 

**Note**  
The synthetic customer, scenario, and persona don't have separate permissions. They are part of the test case and use the Test Cases permissions.

**Common permission sets**


| Role | Assign these Test Cases permissions | 
| --- | --- | 
| Reviewer, who reviews test results | View | 
| Tester, who runs existing test cases | View, Execute | 
| Test author, who builds and maintains test cases | View, Create, Edit, Publish, Execute | 
| Test administrator | View, Create, Edit, Publish, Execute, Remove | 

**To assign Test Management permissions**

1. Log in to your Connect Customer instance, and navigate to **Users**, **Security profiles**.

1. Choose the security profile you want to change, or choose **Add new security profile**.

1. In the **Test Management** section, choose **Edit**, and then select the **Test Cases** permissions for the role.

1. Choose **Save**.

1. To give users the permissions, assign the security profile to them on the **Users** page.