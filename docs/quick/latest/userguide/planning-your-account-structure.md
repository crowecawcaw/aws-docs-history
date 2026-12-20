

# Planning your account structure in AWS Quick

Before you sign up, plan how many AWS Quick accounts your organization needs and how you'll keep teams separate within an account. Also choose the AWS Region that holds your account identity, called your *home Region*.

These choices set where you manage users, how teams share assets, and where you configure capacity.

We recommend that you use a single AWS Quick account for your organization. A single account gives you one place to connect all of your apps and data, one place to manage users, and one place to manage fine-grained permissions. This makes it easier to apply consistent governance, share assets, and audit access across your organization.

To keep Quick subscription creation centralized on your approved account, you can use service control policies in AWS Organizations. For more information, see [Restricting sign-up with service control policies in AWS Quick](restricting-sign-up-with-service-control-policies.md).

If your account uses IAM federation, you can use namespaces to keep teams, projects, or business units separate. Namespaces aren't available with IAM Identity Center. For more information, see [Supporting multitenancy with isolated namespaces](supporting-multitenancy-with-isolated-namespaces.md).

## How a single account works across AWS Regions
<a name="quick-across-regions"></a>

Your AWS Quick account works in every AWS Region where AWS Quick is available. Any resource that you create stays in the Region where you create it.

Not every capability is available in every Region. In some Regions, AWS Quick offers only AWS Quick Sight business intelligence features. To see which capabilities each Region has, see [URLs, endpoints, and IP addresses](regions-and-ip-ranges.md#regions-qs).

You configure capacity separately in each Region where you work with data. Quick Index stores the files that agents use to answer questions in chat, and SPICE (Super-fast, Parallel, In-memory Calculation Engine) is the in-memory storage for business intelligence. For details, see [Managing index capacity in AWS Quick](managing-index-capacity.md) and [Managing SPICE capacity in AWS Quick](managing-spice-capacity.md).

## Choosing your home Region
<a name="home-region"></a>

Your home Region is the AWS Region that you select when you set up your AWS Quick subscription. It's also called your account's identity Region, because it holds your account identity and handles user sign-in. It must be a supported AWS Quick Region. AWS Quick creates your index in your home Region. For how Index storage is allocated across Regions, see [Managing index capacity in AWS Quick](managing-index-capacity.md).

For the list of supported Regions, and for how AWS Quick processes AI inference across Regions within your geography, see [Regions and IP ranges for AWS Quick](regions-and-ip-ranges.md) and [Cross-Region inference](regions-and-ip-ranges.md#cross-region-inference).