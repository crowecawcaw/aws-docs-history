

# Manage third-party rate cards

A rate card holds the prices the gateway uses to count a third-party endpoint's usage against your spend limits, in US dollars per million tokens for each model. For how the gateway uses a card, see [Pricing third-party traffic](gateway-routing.md#gateway-routing-pricing). A card has numbered versions. A version never changes. Gateways always price with the newest version of each card their active policy names.

You manage rate cards on the Amazon Bedrock control plane endpoint, `bedrock.{{region}}.amazonaws.com`. A rate card belongs to one account and one Region. A gateway policy can name only cards of its own account and Region.

## Rate card operations
<a name="gateway-routing-rate-cards-operations"></a>


| Operation | Method and path | What it does | 
| --- | --- | --- | 
| CreateRateCard | POST /rate-cards | Creates an empty rate card with a name and an optional description, and returns its ID and ARN. The card has no version until you publish one. | 
| CreateRateCardVersion | POST /rate-cards/{{rateCardIdentifier}}/versions | Publishes a rate card document as the card's next version. | 
| GetRateCard | GET /rate-cards/{{rateCardIdentifier}} | Returns the card and the document of its newest version, or of the version named by the rateCardVersion query parameter. | 
| ListRateCards | GET /rate-cards | Lists the account's rate cards in the Region, with each card's newest version number. Paginated with maxResults (1 to 1,000, default 100) and nextToken. | 
| ListRateCardVersions | GET /rate-cards/{{rateCardIdentifier}}/versions | Lists a card's versions, newest first, with the time each was published. Paginated the same way. | 
| UpdateRateCard | PATCH /rate-cards/{{rateCardIdentifier}} | Changes the card's name or description. It doesn't change prices, versions, the card's ID or ARN, or any gateway policy. An empty description removes it. | 
| DeleteRateCard | DELETE /rate-cards/{{rateCardIdentifier}} | Deletes the card and all its versions. Answers 202 with the status DELETING. | 
| GetGatewayRateCardStatement | GET /gateways/{{gatewayIdentifier}}/rate-card-statement | For one gateway, returns each rate card its active policy names, the newest version of each, how many models that version prices, and the models the policy lists that it doesn't price. | 

{{rateCardIdentifier}} is the card's ID or its ARN. If you pass the ARN in a path, URL-encode it.

## Rate card IDs and names
<a name="gateway-routing-rate-cards-names"></a>
+ Amazon Bedrock assigns each card an ID: `rc_` followed by 20 characters, each a lowercase letter or a digit from 2 to 7, for example `rc_examp234567abcdefghi`. A gateway policy names a card by this ID, in `rate_card_ref.id`. An ID is never reused, even after the card is deleted.
+ A card's name is 1 to 30 letters and digits, with single hyphens between them, for example `acme-llm`. Names don't have to be unique and don't identify the card. You can rename a card at any time with `UpdateRateCard`, and policies aren't affected.
+ A description is optional, at most 200 characters.
+ `CreateRateCard` and `CreateRateCardVersion` accept a `clientToken`. A retry with the same token and the same request returns the original result. Reusing a token with a different request fails with `400 ValidationException`.

## Rate card document
<a name="gateway-routing-rate-cards-document"></a>

You publish a version as a JSON document, sent as a string in the `rateCardDocument` member. The document has one member, `models`, keyed by the model name that your policy lists in `operations[].models[].model`:

```json
{
  "models": {
    "gpt-5.4-mini": { "input": "0.25", "output": "2", "cached_input": "0.025" },
    "acme-large":   { "input": "2", "output": "8", "cached_input": "0.2", "cache_write": "2.5" }
  }
}
```
+ `input` and `output` are required: the prices of input and output tokens, in US dollars per million tokens.
+ `cached_input` is optional: the price of input tokens read from the provider's prompt cache. Left out, cached input is priced at the `input` rate.
+ `cache_write` is optional: the price of input tokens written to the provider's prompt cache. Left out, cache writes are priced at the higher of `input` and `cached_input`.

Rules for the document:
+ Write each rate as a JSON string in decimal notation, with no sign or exponent. Include a digit before the decimal point and omit extra leading zeros. For example, use `"0.5"` for half a dollar per million tokens. The service rejects `".5"`, `"002"`, and `"1e2"`. `"0"` means free.
+ A rate can have up to 9 decimal places after trailing fractional zeros are removed. For example, the service stores `"1.500000000000"` as `"1.5"`. A rate can be at most 1,000 US dollars per million tokens. A higher rate is refused, because it is almost always a price written per token by mistake.
+ A card prices at least one model and at most 1,000. Each model name is listed once and uses the same characters as a policy model name. Wildcards aren't allowed: list each model.
+ Any field other than the ones above, at any level, is refused. A document with a `name` member, for example, is refused with `unknown field 'name'`.
+ When a document is refused, the error lists each problem with its JSON path, and no version is stored.
+ `GetRateCard` returns the stored document in normalized form, which can differ in spacing and number spelling from the text you sent.

## What to expect
<a name="gateway-routing-rate-cards-behavior"></a>
+ **Versions are permanent.** You can't change or delete a single version. Publishing a document identical to the newest version stores nothing and returns that version. To remove versions, delete the card.
+ **A new version can't drop a model that an active policy prices with the card.** If any gateway of your account has an active policy that lists a model with this card, a version that doesn't price that model is refused with `400 ConflictException`, and the message names the models. Activate a policy that no longer lists the model first, or keep the model in the card.
+ **A card that an active policy names can't be deleted.** `DeleteRateCard` answers `400 ConflictException`. Activate a policy version that doesn't name the card, then delete it. Only active policies protect a card: a stored policy version that isn't active and names a deleted card can no longer be activated.
+ `DeleteRateCard` returns HTTP 202 with status `DELETING`. The card can already be gone when you receive this response. A subsequent `GetRateCard` or `DeleteRateCard` for that ID then returns HTTP 404 `ResourceNotFoundException`.
+ **A model the card doesn't price is priced at zero.** If a policy lists a model that the card doesn't price, activation succeeds with a warning, the gateway serves the model, and its usage counts as zero dollars toward spend limits. Use `GetGatewayRateCardStatement` to find such models. Its `unpricedModels` list holds at most 100 names, while `unpricedModelCount` is the full count, so read the count rather than the length of the list.
+ **New prices take effect gradually.** While a new rate card version propagates, some requests can use the previous prices and others the new prices. Each request keeps the prices in effect when the gateway admitted it. The update takes effect without policy reactivation.
+ **`ListRateCards` is eventually consistent.** A card created a moment ago might not be listed yet. Read it with `GetRateCard`, which sees it right away. A page can hold fewer cards than `maxResults` while more remain, so follow `nextToken` until it's absent.
+ **A `ConflictException` can also mean contention.** `CreateRateCard`, `UpdateRateCard` and `CreateRateCardVersion` answer it when other requests change the same records at the same moment. Send `CreateRateCard` again with the same `clientToken`, and send `UpdateRateCard` again. For `CreateRateCardVersion`, read the card's newest version with `GetRateCard` first, then decide whether to publish again.

## Example: create and publish a rate card
<a name="gateway-routing-rate-cards-example"></a>

These requests run in `us-east-1` for account `111122223333`.

1. **Create the card.**

   ```bash
   curl -sS --aws-sigv4 "aws:amz:us-east-1:bedrock" \
     --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
     -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
     -H "content-type: application/json" \
     https://bedrock.us-east-1.amazonaws.com/rate-cards \
     -d '{"name": "acme-llm", "description": "Acme Large prices", "clientToken": "3f1c2b9e-7a4d-4e8b-9c61-5d2a0b7e4f13"}'
   ```

   ```json
   {
     "rateCardId": "rc_examp234567abcdefghi",
     "rateCardArn": "arn:aws:bedrock:us-east-1:111122223333:rate-card/rc_examp234567abcdefghi",
     "name": "acme-llm",
     "createdAt": "2026-12-08T08:04:43Z"
   }
   ```

1. **Publish version 1.** The document is a JSON string inside the request body.

   ```bash
   curl -sS --aws-sigv4 "aws:amz:us-east-1:bedrock" \
     --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
     -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
     -H "content-type: application/json" \
     https://bedrock.us-east-1.amazonaws.com/rate-cards/rc_examp234567abcdefghi/versions \
     -d '{"rateCardDocument": "{\"models\": {\"acme-large\": {\"input\": \"2\", \"output\": \"8\", \"cached_input\": \"0.2\"}}}"}'
   ```

   ```json
   { "rateCardId": "rc_examp234567abcdefghi", "rateCardVersion": "1", "publishedAt": "2026-12-08T08:04:48Z" }
   ```

1. **Name the card in a policy.** In the custom provider's model entry, set `"rate_card_ref": { "id": "rc_examp234567abcdefghi" }`, then create and activate a policy version. See [Third-party endpoints](gateway-routing.md#gateway-routing-third-party).

1. **Check what the gateway prices.**

   ```bash
   curl -sS --aws-sigv4 "aws:amz:us-east-1:bedrock" \
     --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
     -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
     https://bedrock.us-east-1.amazonaws.com/gateways/gw_EXAMPLE1234567890abcd/rate-card-statement
   ```

   ```json
   {
     "gatewayId": "gw_EXAMPLE1234567890abcd",
     "gatewayArn": "arn:aws:bedrock:us-east-1:111122223333:gateway/gw_EXAMPLE1234567890abcd",
     "activePolicyVersion": "1",
     "evaluatedAt": "2026-12-08T08:06:10Z",
     "providers": [{
       "providerId": "acme",
       "rateCardId": "rc_examp234567abcdefghi",
       "rateCardName": "acme-llm",
       "rateCardVersion": "1",
       "rateCardPublishedAt": "2026-12-08T08:04:48Z",
       "pricedModelCount": 1,
       "unpricedModelCount": 0,
       "unpricedModels": []
     }]
   }
   ```

1. **Change a price.** Publish version 2 with the new rates, the same way as step 2.