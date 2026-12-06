

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Finding a campaign template

Before you create a campaign, find the AWS-authored template it draws its assets from. Use the `SearchCampaignTemplates` API action to browse the whole catalog or to search it with filters. Templates are read-only, and a campaign's template is fixed when you create the campaign.

To browse the catalog, send only the `Catalog`. To narrow the results, add a free-text query or one or more facet filters:
+ **`SearchText`** — matches the template name. Omit it to browse the whole catalog.
+ **`Industry`** — one or more industries, such as `FINANCIAL_SERVICES` or `TELECOMMUNICATIONS`.
+ **`UseCase`** — one or more campaign use cases.
+ **`Language`** — one or more languages, as BCP 47 tags such as `en`, `ja`, or `pt-BR`. A template has one language, and a campaign takes the language of its template.
+ **`AwsServices`** — one or more AWS services that the template promotes.
+ **`Collection`** — the browsing context, either `GENERAL` or `BUILD_WITH_AI`.

Values within one filter are combined with OR, and different filters are combined with AND. Filter values are matched exactly and are case-sensitive.

The response returns `TotalResults`, the count across the whole matching set, and a page of `CampaignTemplates`. Each summary includes the template's `Id`, `Name`, `LanguageCode`, `Collection`, `Industry`, and `AwsServices`. Use the `Id` as the `CampaignTemplateId` when you create a campaign.

The following JSON request body browses the Build with AI collection in Japanese:

```json
{
    "Catalog": "AWS",
    "Collection": ["BUILD_WITH_AI"],
    "Language": ["ja"]
}
```

The following JSON shows the response:

```json
{
    "TotalResults": 1,
    "CampaignTemplates": [
        {
            "Id": "tmpl-build-with-ai-ja",
            "Name": "Build with AI (Japanese)",
            "LanguageCode": "ja",
            "Collection": "BUILD_WITH_AI"
        }
    ]
}
```