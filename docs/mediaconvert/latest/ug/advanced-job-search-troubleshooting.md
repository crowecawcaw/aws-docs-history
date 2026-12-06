

# Troubleshooting job searches

The following is a list of common issues you might encounter while using the MediaConvert job search feature and troubleshooting or resolution steps. 

**No search results**  
First, consider broadening your search criteria by removing some filters, if possible.  
When your search returns no results, verify that your filter criteria match jobs that exist in your account. Check that your filter values are spelled correctly. Filter values must match the exact format used in your MediaConvert jobs. For codec filters, use the exact codec names as they appear in job configurations (e.g., "H\_264" not "H.264"). Queue names in filters should match the queue names in your account exactly, including any custom queue names you've created.  
For CLI searches, each filter type expects an array of values, not a single string. Verify that filter values are provided as arrays even when specifying a single value.   
Search supports partial filename patterns. Do not include additional wildcard patterns, like \*, that are not part of the value that you are searching for.  
If you expect jobs to match your criteria, verify that the jobs were processed in the same AWS Region where you're performing the search. Jobs from other regions won't appear in search results. If you process jobs in multiple regions, perform separate searches in each region to get comprehensive results.  
Search results reflect the job information available at the time the search is processed. Recently submitted jobs might not appear immediately in search results due to processing delays in the MediaConvert service.

**CLI JSON formatting errors**  
If you receive JSON parsing errors when starting a jobs query, verify that your filter file contains valid JSON syntax. Common issues include missing commas, unmatched brackets, or incorrect quotation marks.  
Ensure that filter type names are spelled correctly and match the expected values. Filter type names are case-sensitive and must match exactly as documented.  
Use a JSON validator or formatting tool to check your filter file before submitting the query.

**Query ID not found errors**  
If you receive "query ID not found" errors when retrieving results, verify that you're using the correct query ID returned by the `start-jobs-query` command.  
Query IDs are temporary and expire after a certain period. If you wait too long between starting a query and retrieving results, you may need to start a new query.  
Ensure you're using the same endpoint URL and region for both starting the query and retrieving results.

**Pagination issues with large result sets**  
For CLI searches that return many results, use the `NextToken` value from the response to retrieve additional pages of results.  
If you don't receive a `NextToken` in the response, you have retrieved all available results for your query.  
Large result sets may require multiple API calls to retrieve all results. Plan your automation accordingly if you need to process all results programmatically.