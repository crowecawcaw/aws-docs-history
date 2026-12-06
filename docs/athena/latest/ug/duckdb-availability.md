

# Regions and availability

 Amazon Athena, powered by DuckDB is available in Preview in the following AWS Regions. 


|  **Region**  |  **Region code**  | 
| --- | --- | 
|  US West (Oregon)  |  us-west-2  | 
|  US East (N. Virginia)  |  us-east-1  | 
|  US East (Ohio)  |  us-east-2  | 
|  Europe (Ireland)  |  eu-west-1  | 
|  Asia Pacific (Tokyo)  |  ap-northeast-1  | 

AWS CLI and SDK versions released before December 1, 2026 don't support overriding the engine for a single query with `StartQueryExecution` or reading results with `GetQueryResultStream`. Other DuckDB features don't require an update. For more information, see [Ways to work with DuckDB](duckdb-access.md).