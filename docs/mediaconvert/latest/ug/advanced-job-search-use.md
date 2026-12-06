

# Using job search

You can search for jobs by using MediaConvert console or use the AWS CLI.

------
#### [ MediaConvert Console ]

To search jobs by using the MediaConvert console:

1. Open the MediaConvert console and choose **Search**.

1. Choose the filter criteria that match your search requirements. You can select and combine multiple filter types.

1. For each filter type, you can specify one or more values to match against your job history.

1. Choose **Search** to initiate the query. MediaConvert processes your search criteria asynchronously and displays results as they become available.

1. Review the search results in the jobs table.

Search results display in a paginated table format that includes job ID, queue, status, date and time, and warning counts. You can customize the visible columns and page size.

------
#### [ AWS CLI ]

The AWS CLI provides programmatic access to search capabilities through a two-step asynchronous process. You first start a jobs query, then retrieve the results using the query ID.

Note that the `search` operation is deprecated. Instead, use the `start-jobs-query` operation.

**Step 1: Start a jobs query**

Use the `start-jobs-query` command to initiate a search with your filter criteria. The command returns a query ID that you use to retrieve results.

```
aws mediaconvert start-jobs-query \
    --region region-name-1 \
    --cli-input-json file://jobs-query-filters.json
```

The following example shows a filter for jobs with a specific input file:

```
{
    "FilterList": [ 
        { "Key": "fileInput", "Values": [ "my-movie.mp4"] } 
    ]
}
```

The command returns a query ID that you use to retrieve results:

```
{
    "Id": "1234567890987-1ab2c3"
}
```

**Step 2: Get query results**

Use the `get-jobs-query-results` command with the query ID to retrieve your search results.

```
aws mediaconvert get-jobs-query-results \
    --region region-name-1 \
    --id 1234567890987-1ab2c3
```

While the query is processing, the response shows the current status:

```
{
    "Status": "PROGRESSING"
}
```

When the query completes, the response includes the matching jobs and pagination information:

```
{
    "Status": "COMPLETE",
    "Jobs": [...],
    "NextToken": "abcdefghijklmnop123456789"
}
```

For queries with many results, use the `NextToken` value in subsequent `get-jobs-query-results` calls to retrieve additional pages of results.

For more information about CLI commands for search, see the [AWS CLI command reference for start-jobs-query](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/mediaconvert/start-jobs-query.html) and [get-jobs-query-results](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/mediaconvert/get-jobs-query-results.html).

**Complete CLI workflow example**

The following example demonstrates a complete workflow for searching jobs with multiple filter criteria:

1. Create a filter file named `complex-search-filters.json`:

   ```
   {
       "FilterList": [
           { "Key": "FileInput", "Values": [ "episode_", "_trailer.mp4" ] },
           { "Key": "Status", "Values": [ "COMPLETE" ] },
           { "Key": "VideoCodec", "Values": [ "H_264", "H_265" ] }
       ]
   }
   ```

1. Start the jobs query:

   ```
   aws mediaconvert start-jobs-query \
       --region region-name-1 \
       --cli-input-json file://complex-search-filters.json
   ```

1. Retrieve the results using the returned query ID:

   ```
   aws mediaconvert get-jobs-query-results \
       --region region-name-1 \
       --id 1234567890987-1ab2c3
   ```

This search finds completed jobs that processed files starting with "episode\_" or ending with "\_trailer.mp4", and used either H.264 or H.265 video codecs.

------