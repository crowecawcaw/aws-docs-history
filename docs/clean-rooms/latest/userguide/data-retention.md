

# Data retention in AWS Clean Rooms

AWS Clean Rooms deletes any data that it temporarily reads into a collaboration after the query completes.

Intermediate tables are an exception, because they cache analysis results for reuse within a collaboration. When you populate an intermediate table, AWS Clean Rooms materializes the results and stores them in AWS managed storage within the collaboration. AWS Clean Rooms doesn't export this data outside the collaboration and encrypts it at rest.

Each populate operation creates a new version of the table. AWS Clean Rooms retains each version for the table's retention period, which is 30 days by default. When a version's retention period expires, AWS Clean Rooms deletes the stored data, and you must repopulate the table to use it again. Deleting an intermediate table also deletes its stored data. For more information, see [Intermediate tables in AWS Clean Rooms](working-with-intermediate-tables.md).

When you create a lookalike model, Clean Rooms ML reads your training data and transforms it into a format suitable for the machine learning model. Clean Rooms ML then stores the trained model parameters inside Clean Rooms ML. Clean Rooms ML does not retain a copy of your training data. AWS Clean Rooms SQL queries do not retain any of your data after the query has run. Clean Rooms ML then uses the trained model to summarize the behavior of all of your users. Clean Rooms ML stores a user-level data set for each user in your data for as long as your lookalike model is active.

When you start a lookalike segment generation job, Clean Rooms ML reads the seed data and the behavior summaries from the associated lookalike model. Clean Rooms ML then creates a lookalike segment that is stored within the AWS Clean Rooms service. Clean Rooms ML does not retain a copy of your seed data. Clean Rooms ML stores the user-level output of the job as long as the job is active.

If your seed data comes from an SQL query, the output of that query is only stored in the service for the duration of the job. Clean Rooms ML encrypts the query results at rest and in transit.

If you want to remove your lookalike model or lookalike segment generation job data, use the API to delete it. Clean Rooms ML asynchronously deletes all data associated with the model or job. After this process is complete, Clean Rooms ML deletes the metadata for the model or job and it is no longer visible in the API. Clean Rooms ML retains deleted data for 3 days for disaster recovery purposes. After the job or model is no longer visible in the API and 3 days have passed, Clean Rooms ML permanently deletes all associated data.