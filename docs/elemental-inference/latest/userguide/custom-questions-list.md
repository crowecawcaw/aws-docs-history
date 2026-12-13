

# Listing question sets and versions

To list the versions of a question set, use the `list-question-set-versions` command. The list starts with `DRAFT`, followed by the published versions from the highest number to the lowest. In the following command, replace {{question-set-id}} with the ID of your question set.

```
aws elementalinference list-question-set-versions \
  --id <{{question-set-id}}>
```

The following example shows a response.

```json
{
  "versions": [
    {
      "version": "DRAFT",
      "sha256": "27d0426acbba73d9c118b82871abbef6ff302ed86edef175fd9e8b0d27e8336f",
      "lastModifiedAt": "2026-11-27T18:05:12.345000+00:00"
    },
    {
      "version": "1",
      "description": "Tennis questions with timeout option",
      "sha256": "27d0426acbba73d9c118b82871abbef6ff302ed86edef175fd9e8b0d27e8336f",
      "lastModifiedAt": "2026-11-27T18:06:40.120000+00:00"
    }
  ]
}
```

To list the question sets in your account, use the `list-question-sets` command. Each item contains the ARN, ID, and name of a question set. After you publish the first version of a question set, its item also contains `latestVersion`. The list doesn't include questions. A question set that you just created might take a moment to appear in the list.

```
aws elementalinference list-question-sets
```

Both commands return results in pages. To control the page size, use `--max-results` with a value of 1–100. If the response contains a `nextToken`, pass it with `--next-token` to get the next page. The last page can be empty. Stop when the response doesn't contain a `nextToken`.

Join the token to `--next-token` with an equals sign (=). A token can start with a hyphen (-), and the AWS CLI rejects such a token when you pass it as a separate argument. The following command gets the next page of question sets. Replace {{next-token}} with the `nextToken` value from the previous response.

```
aws elementalinference list-question-sets \
  --max-results 10 \
  --next-token=<{{next-token}}>
```