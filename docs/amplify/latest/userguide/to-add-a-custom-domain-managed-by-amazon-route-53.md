

# Use a Route 53 domain

**Welcome to the new AWS Amplify**  
Amplify now puts hosting, a Postgres database, and sign-in in one AWS account. Deploy from your terminal or from Git, check every change in a preview first, and roll back in one step if something breaks.  
Looking for Amplify Hosting? See the [Amplify Hosting User Guide](https://docs.aws.amazon.com/amplify/hosting/userguide/welcome.html).

If your domain’s DNS is in an Amazon Route 53 hosted zone in the same AWS account as your app, AWS Amplify manages the domain’s DNS records for you. You don’t add any records yourself.

The hosted zone can be for the domain itself or for a domain above it. For example, a hosted zone for `example.com` also covers `www.example.com` and `staging.example.com`.

Amplify writes the records that the domain needs into the hosted zone: the records for AWS Certificate Manager (ACM) certificate validation and the records that route the domain’s traffic to your app.

For the other DNS modes, see [Use a custom domain](custom-domains.md).

## Add a Route 53 domain in the console
<a name="route-53-domain-console"></a>

1. Sign in to the Amplify console.

1. Choose an app.

1. In the left navigation pane, choose **Domains**.

1. Choose **Add custom domain**.

1. For **Domain name**, choose your domain from the list of your Route 53 domains, or enter a subdomain of one of them. Then choose **Select domain**.

   Because the domain is in a Route 53 hosted zone in your account, the console doesn’t ask how to manage DNS.

1. For **Target**, do one of the following:
   + Choose **Connect to an environment**, and then choose the environment. Only environments that have a successful deployment are listed. For an apex domain, such as `example.com`, you can also select **Also create www. subdomain**.
   + Choose **Redirect to another domain**, and then choose the redirect type and the target domain.

1. Choose **Add domain**.

The domain’s details open, and show the activation progress.

## Add a Route 53 domain using the CLI
<a name="route-53-domain-cli"></a>

The following AWS CLI command adds `www.example.com` to the `production` environment.

```bash
aws amplifygen3 domain add www.example.com --env production
```

When you omit `--dns-type`, the CLI checks whether the domain, or a domain above it, has a public Route 53 hosted zone in your account. If it does, the CLI uses Route 53, with the most specific hosted zone. The CLI ignores private hosted zones, and if the lookup fails, it uses external DNS. To choose Route 53 explicitly, pass `--dns-type route53`.

To wait until the domain is active, run the following command:

```bash
aws amplifygen3 domain verify www.example.com --watch
```

For more information, see [Check verification status](customize-your-app-custom-domains-verify.md).

## Remove a Route 53 domain
<a name="route-53-domain-remove"></a>

When you remove a Route 53 domain, Amplify removes the DNS records that it created in your hosted zone.

```bash
aws amplifygen3 domain remove www.example.com
```