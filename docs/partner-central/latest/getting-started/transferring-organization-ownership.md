

# Transferring Organization ownership

This migration path transfers root account ownership of an existing AWS Organization to your customer while maintaining billing responsibility through billing transfer.

**Prerequisites:**
+ Organization must be in all-features mode
+ Customer must have an email for root account ownership
+ Organization serves one customer's workloads

**Migration Steps:**

To ensure continuous discount application throughout the migration process without any gaps, follow these steps:

1. 

**Define a new program management account**

   Create a new AWS account that will serve as your program management account and register this account as a program management account in Partner Central. This account will be responsible for the billing and payment for the customer organization.

1. 

**Identify the management account of the existing customer to migrate**

   Identify the AWS account currently serving as the management account (legacy payer account) of the customer's organization that you wish to migrate to billing transfer.

1. 

**Establish a Partner Central channel relationship**

   Create a channel relationship in Partner Central between your new program management account (from step 1) and the customer's legacy payer account (from step 2). As this organization contains your end customers' workloads, you can add the account as an "end customer" relationship.

1. 

**Set up billing transfer**

   From your new program management account, navigate to the AWS Billing and Cost Management console. Select Billing Transfers and create a new transfer by entering your customer's AWS management account identifier. Your customer will receive an email notification and must accept the transfer in their AWS console.

1. 

**Wait for billing transfer to become effective**

   Wait until the billing transfer becomes active, which occurs on the 1st day of the following month after acceptance. Do not proceed with the next steps until the billing transfer is active.

1. 

**Prepare the organization for transfer**

   Update the management account's billing information in the AWS Billing and Cost Management console to reflect your customer's details.

1. 

**Transfer root account ownership**

   Sign in to the Organization's root account. On the [Security credentials](https://console.aws.amazon.com/iam/home#/security_credentials) page of the AWS Identity and Access Management console, remove any partner multi-factor authentication devices or other partner-specific security configurations. On the [Account](https://console.aws.amazon.com/billing/home#/account) page of the AWS Billing and Cost Management console, update the root user email address to your customer's domain. The customer will receive an email to activate their root account access. Complete this step within 60 days of billing transfer going into effect.

1. 

**Verify transfer completion**

   After the customer accepts ownership, verify that billing transfer remains active and your organization continues receiving invoices. The customer should now have full root access to manage their organization while billing responsibility remains with your organization through the established billing transfer.

**Important**  
While full Organization transfer is the technically simplest path for migration, partners should be aware that this approach will expose their historical billing data to the new organization owner. This includes all billing information such as pricing, reserved instances, and saving plans that existed before the transfer of ownership.