

# Evaluation set limits

The following limits apply to an evaluation set. AWS Context rejects a request that breaks any of them with a `ValidationException`.


| Limit | Value | 
| --- | --- | 
| Scenarios per evaluation | 1–500 | 
| Characters in a query | 35,000 | 
| Characters in an expected answer | 35,000 | 
| Assertions per scenario | 1–100 | 
| Characters in an assertion | 2,048 | 
| Evaluators and metrics per evaluation | At least 1 evaluator or metric | 

The evaluation name is 3 to 63 characters. It must start with a letter, and it can contain letters, numbers, and hyphens (-). Names don’t need to be unique.