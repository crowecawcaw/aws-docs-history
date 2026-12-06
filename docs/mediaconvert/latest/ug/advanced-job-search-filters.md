

# Available filter types

Job searches supports multiple filter types that correspond to different job attributes and metadata. You can combine multiple filter types in a single search query to create precise search criteria.

**Queue**  
Filter jobs based on the queue where they were processed. This filter supports exact matching against queue names and allows you to analyze job distribution across your transcoding infrastructure. You can specify multiple queue names to search across several queues simultaneously.  
Use queue filtering to monitor workload distribution, analyze queue performance, or locate jobs processed in specific transcoding environments.

**Status**  
Filter jobs based on their processing status. Available status values include `SUBMITTED`, `PROGRESSING`, `COMPLETE`, `ERROR`, and `CANCELED`. You can select multiple status values to analyze jobs across different processing states.  
Use status filtering to troubleshoot failed jobs, monitor job completion rates, or analyze processing patterns across your transcoding workflows.

**Input file**  
Filter jobs based on input filename.   
For example, use `project_` to find all files with "project\_" in the input filename.

**Audio codec**  
Filter jobs based on the output audio codec in your job settings. 

**Video codec**  
Filter jobs based on the output video codec in your job settings. 

**Job engine version requested**  
Filter jobs based on the MediaConvert engine version that was requested when the job was submitted.  
Use this filter to track jobs that were submitted with specific job engine versions, especially when testing new engine capabilities or maintaining compatibility with specific transcoding features.

**Job engine version used**  
Filter jobs based on the actual MediaConvert job engine version that was used to process the job. This might differ from the requested version.  
Use this filter to analyze which engine versions processed your jobs, troubleshoot version-specific issues, or verify that jobs were processed with expected engine capabilities.

**Error code**  
Filter jobs based on the error code.

**Note**  
When you configure multiple filters, the search system applies them using logical AND operations, meaning jobs must match all specified criteria to appear in the search results.   
Within individual filter types that support multiple values, the system uses logical OR operations, meaning jobs that match any of the specified values for that filter type will be included.