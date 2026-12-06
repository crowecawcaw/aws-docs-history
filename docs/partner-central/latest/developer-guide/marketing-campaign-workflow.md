

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Running a campaign end to end

Use this workflow when you want to take a campaign from an empty template to live assets. The steps move from choosing a template through activating and checking the result.

1. Find a campaign template with `SearchCampaignTemplates`.

1. Create a campaign from that template with `CreateCampaign`.

1. Add the campaign's delivery settings with `UpdateCampaign`, such as the sender email, the recipient list, and the end date.

1. Instantiate the template's blueprints as assets with `BatchCreateCampaignAsset`.

1. Edit each asset's content with `UpdateCampaignAsset`.

1. Start activation for the assets with `StartCampaignAssetActivationTask`.

1. Poll the task with `GetCampaignAssetActivationTask`, then fix and reactivate any assets that failed.

The service activates linked assets in dependency order. You name every asset you want live in one task, and the service sequences them. The rest of these topics describe each step in detail.