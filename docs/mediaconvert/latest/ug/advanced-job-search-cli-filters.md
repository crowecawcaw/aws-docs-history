

# CLI filter structure and examples

When using the AWS CLI for job searches, you specify filter criteria in a JSON file that contains a `FilterList` array. Each filter in the array corresponds to the filter types available in the MediaConvert console. You can combine multiple filters.

The basic structure of the filter JSON file is:

```
{
    "FilterList": [
        { "Key": "filterType", "Values": [ "value1", "value2" ] },
        { "Key": "anotherFilterType", "Values": [ "value3" ] }
    ]
}
```

The following examples demonstrate how to structure different types of filters:

**Input file filter**  
Filter jobs based on input filename patterns.  

```
{
    "FilterList": [
        { "Key": "fileInput", "Values": [ "video.mp4" ] }
    ]
}
```
Multiple input file patterns. For example, input filenames with "project.mp4" or "episode":  

```
{
    "FilterList": [
        { "Key": "fileInput", "Values": [ "project.mp4", "episode" ] }
    ]
}
```

**Queue filter**  
Filter jobs based on the queue where they were processed.  

```
{
    "FilterList": [
        {  "Key": "queue", "Values": [ "Default" ] }
    ]
}
```
Multiple queues:  

```
{
    "FilterList": [
        {  "Key": "queue", "Values": [ "Default", "Priority", "Batch" ] }
    ]
}
```

**Status filter**  
Filter jobs based on their processing status. Available values: SUBMITTED, PROGRESSING, COMPLETE, ERROR, CANCELED.  

```
{
    "FilterList": [
        {  "Key": "status", "Values": [ "COMPLETE" ] }
    ]
}
```
Multiple statuses. For example, `COMPLETE` or `ERROR`:  

```
{
    "FilterList": [
        {  "Key": "status", "Values": [ "COMPLETE", "ERROR" ] }
    ]
}
```

**Audio codec filter**  
Filter jobs based on audio codec used in transcoding.  

```
{
    "FilterList": [
        {  "Key": "audioCodec", "Values": [ "AAC" ] }
    ]
}
```

**Video codec filter**  
Filter jobs based on video codec used in transcoding.  

```
{
    "FilterList": [
        {  "Key": "videoCodec", "Values": [ "H_264" ] }
    ]
}
```

**Job engine version filters**  
Filter jobs based on requested or actual engine version used.  

```
{
    "FilterList": [
        {  "Key": "jobEngineVersionRequested", "Values": [ "2023-11-27" ] }
    ]
}
```
Or filter by actual engine version used:  

```
{
    "FilterList": [
        {  "Key": "jobEngineVersionUsed", "Values": [ "2023-11-27" ] }
    ]
}
```

**Error code filter**  
Filter jobs based on error code.  

```
{
    "FilterList": [
        {  "Key": "errorCode", "Values": [ "1010" ] }
    ]
}
```

**Combining multiple filters**

You can combine multiple filter types to create precise search queries. The system applies filters using logical AND operations between different filter types, and logical OR operations within the same filter type.

```
{
    "FilterList": [
        {  "Key": "fileInput", "Values": [ "project.mp4" ] },
        {  "Key": "status", "Values": [ "COMPLETE", "ERROR" ] },
        {  "Key": "queue", "Values": [ "Default" ] }
    ]
}
```

This example searches for jobs that:
+ Have input files matching the pattern `project.mp4`
+ Have status of either `COMPLETE` OR `ERROR`
+ Were processed in the `Default` queue