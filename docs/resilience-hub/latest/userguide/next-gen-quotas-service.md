

# Service quotas

The following table lists the quotas for Next generation Resilience Hub.


| \# | Resource | Default quota | Adjustable | 
| --- | --- | --- | --- | 
| 1 | Systems per account per AWS Region | 500 | Yes | 
| 2 | Services per account per AWS Region | 100 | Yes | 
| 3 | User journeys per system | 20 | No | 
| 4 | Assessable Resources per service | 500 | Yes | 
| 5 | Total Resources per service | 20,000 | No | 
| 6 | Input sources per service | 20 | Yes | 
| 7 | Service functions per service | 20 | No | 
| 8 | Resilience policies per account per AWS Region | 100 | No | 
| 9 | Failure mode assessments included per service per month | 2 | No | 
| 10 | Dependencies tracked per service | 10,000 | No | 
| 11 | Cross-account role ARNs per service | 10 | No | 
| 12 | Service metrics per service | 10 | No | 
| 13 | Active test runs per service | 1 | No | 
| 14 | Test sources per test | 5 | No | 
| 15 | Tests per test template | 1 | No | 
| 16 | Assertions per service (AI-generated and user-created combined) | 20 | No | 
| 17 | Custom test templates per account per AWS Region | 100 | No | 
| 18 | Fault actions per custom test template | 10 | No | 
| 19 | Parameters per fault action in a custom test template | 60 | No | 
| 20 | Fault actions that one fault action can start after | 9 | No | 
| 21 | Test duration of a custom test template (longest chain of fault actions) | 720 minutes | No | 
| 22 | Characters in a fault action name in a custom test template | 64 | No | 

Resilience tests run on AWS Fault Injection Service, so AWS FIS service quotas also apply to your test runs. These include quotas for the maximum number of active experiments and the maximum action duration. For more information, see [Quotas and limitations for AWS Fault Injection Service](https://docs.aws.amazon.com/fis/latest/userguide/fis-quotas.html).