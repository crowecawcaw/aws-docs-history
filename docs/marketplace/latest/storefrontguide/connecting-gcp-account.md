

# Connecting a Google Cloud Marketplace account

If your organization also sells in Google Cloud Marketplace, you can connect your Google Cloud Marketplace seller account to AWS Marketplace Storefront. Its availability depends on your AWS Marketplace Storefront subscription.

## Before you begin
<a name="connecting-gcp-account-before-begin"></a>

Your organization must be approved as a Google Cloud Marketplace vendor. Then complete these steps in Google Cloud:

1. In the Google Cloud console, go to **Manage Resources** and create a project that is separate from your existing projects. Save the project name, number, and ID.

1. Create a service account, and create a JSON key for it. You upload this key to AWS Marketplace Storefront.

1. (Optional) Grant AWS Marketplace Storefront permission to manage listings and carry out marketplace transactions for you. Under **IAM & Admin**, grant access to the principal email address shown on the setup page.

## To connect the account
<a name="connecting-gcp-account-connect-account"></a>

1. In your organization, choose **Create Account**, and choose Google Cloud as the marketplace.

1. Enter the values that the setup page asks for. They are the project name, the Pub/Sub topic, the service account email, the service account JSON key, your Partner/Provider ID, and the Cloud Storage bucket name. The bucket receives revenue and usage metering reports. Google assigns your Partner/Provider ID when it approves your business for the Google Cloud Marketplace Producer Portal.

1. Save the account.

For Google Cloud requirements, see the Google Cloud Marketplace documentation for partners.