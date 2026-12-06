

# Setting up the Databricks connection

The Databricks connector supports catalog integration without requiring a new connector. A single Databricks connection provides access to both metadata and data. This differs from AWS Glue Data Catalog, which requires two separate connections.

The connector supports Personal Access Token (PAT) and three-legged OAuth (3LO) authentication. The agentic experience (**Explore Data**) is available for existing Databricks data sources that use a PAT. For the full connection setup, including authentication options and connection details, see [Using Databricks in Quick Sight](quicksight-databricks.md).

**Note**  
Databricks Metrics Views are not yet supported.