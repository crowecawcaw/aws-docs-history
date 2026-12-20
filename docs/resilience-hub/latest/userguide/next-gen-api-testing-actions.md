

# Resilience testing


| Action | Method | Description | 
| --- | --- | --- | 
| `ListTestTemplates` | GET | List the available test templates. Filter by source to list recommended templates, your own templates, or templates shared with you. | 
| `GetTestTemplate` | GET | Retrieve a test template, including its actions and parameters. For a custom template, you can request a specific version. | 
| `CreateTestTemplate` | POST | Create a custom test template. | 
| `UpdateTestTemplate` | POST | Update the description and organization access of a custom test template. This doesn't create a new version. | 
| `CreateTestTemplateVersion` | POST | Create a new version of a custom test template with new fault actions or evaluation criteria. | 
| `DeleteTestTemplate` | POST | Delete a custom test template and all of its versions. | 
| `ListTestTemplateVersions` | GET | List the versions of a test template. | 
| `CreateTest` | POST | Create a test for a service from a test template. | 
| `GetTest` | GET | Retrieve a test configuration including parameters, stop conditions, and role. | 
| `UpdateTest` | POST | Update a test configuration including parameters, stop conditions, and role. For a test created from a custom template, you can also move the test to the template's other versions. | 
| `ListTests` | GET | Lists tests for a service. | 
| `DeleteTest` | POST | Delete a test. | 
| `StartTestRun` | POST | Start a test run for a service. | 
| `StopTestRun` | POST | Stop a test run. | 
| `ListTestRuns` | GET | List test runs for a service. | 
| `GetTestRun` | GET | Retrieve a test run including status, parameters, and timestamp. | 
| `ListTestRunEvents` | GET | List the events in a test run's timeline. | 
| `PutTestSources` | POST | Add or update success criteria alarms or observability alarms for a test. | 
| `DeleteTestSources` | POST | Remove success criteria alarms or observability alarms from a test. | 
| `ListTestSources` | GET | List success criteria alarms or observability alarms for a test. | 
| `ListTestRunSources` | GET | List success criteria alarms or observability alarms for a test run. | 
| `ListResolvedTestRunTargetResources` | GET | List the resources that were resolved as targets for a test run. | 
| `ListTestRunSourceEvents` | GET | List the state-change events observed for a monitoring source associated with a test run, such as Amazon CloudWatch alarm state changes. | 
| `ListTestRunDependencies` | GET | List the dependencies a test run blocked, with the classification captured when the run started. | 