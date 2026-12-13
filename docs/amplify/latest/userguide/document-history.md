

# Document history for the AWS Amplify User Guide

**Welcome to the new AWS Amplify**  
Amplify now puts hosting, a Postgres database, and sign-in in one AWS account. Deploy from your terminal or from Git, check every change in a preview first, and roll back in one step if something breaks.  
Looking for Amplify Hosting? See the [Amplify Hosting User Guide](https://docs.aws.amazon.com/amplify/hosting/userguide/welcome.html).

 **Latest documentation update:** December 8, 2026

The following table describes the important changes to the AWS Amplify User Guide.


| Change | Description | Date | 
| --- | --- | --- | 
| Starter page in the tutorials | The Deploy a website and Deploy a Next.js app tutorials replace the starter home page that `create-next-app` creates before the first deploy, so the deployed page doesn’t show a button for another hosting provider. | December 8, 2026 | 
| Node.js 24 | The tutorials, Deploy with AI coding agents, and SvelteKit pages require Node.js 24 or later and recommend the latest long-term support release. The GitHub Actions workflow samples set up Node.js 24, and the Lambda function sample uses the `nodejs24.x` runtime. | December 7, 2026 | 
| Data transfer and CDN request limits | The pricing page lists the exact data transfer and CDN request limits for each plan, explains what a CDN request is, and says what to do when you need more. | December 4, 2026 | 
| Frameworks page URL | The Frameworks page now uses `frameworks.html`. Links to its previous URL redirect to the new URL. | December 4, 2026 | 
| IAM Identity Center key requirement | Access control requires an IAM Identity Center instance that uses an AWS owned key. The access control page lists the errors that appear when the instance uses a customer managed key, and how to fix them. | December 3, 2026 | 
| Sign in with aws login | Pages that tell you to sign in to the AWS CLI now recommend `aws login`, or `aws sso login` if you use IAM Identity Center. | December 3, 2026 | 
| Procedural languages removed | Backend databases no longer offer the `pltcl` and `plv8` extensions. | December 3, 2026 | 
| Public release | This is the initial public release of AWS Amplify. | November 30, 2026 | 