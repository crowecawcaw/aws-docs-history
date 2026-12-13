

# Testing and validation

AWS Transform performs testing and validation steps to ensure your modernized code builds and to check its fidelity to the original code. Some of these steps are built in and some are optional. Refer to the following sections for more information.

[Build verification](#dotnet-testing-build-verification) ensures the transformed application builds.

[Unit test features](#dotnet-testing-unit-tests) port, generate, and execute unit tests.

[Validation features](#dotnet-testing-validation) run your original and transformed projects and confirm they have equivalent functional behavior and UI.

The following table summarizes the testing and validation features, where they apply, and how to enable them. Some features are available only in Visual Studio IDE or web-to-IDE. In web-to-IDE, the [Beam to IDE](dotnet-web-final-summary.md#beam-transformed-repository) feature hands off a web job to the IDE.


| Feature | Benefit | Applies to | How to enable or customize | 
| --- | --- | --- | --- | 
| Build verification | Ensure transformed solution builds on AWS | All projects | Automatic. | 
| Local build verification | Ensure transformed solution builds locally | All projects | Automatic in IDE and web-to-IDE. | 
| Port and execute existing unit tests | Validate unit tests on transformed code | MSTest, NUnit, or xUnit test projects | Automatic. | 
| Generate unit tests after transformation | Improve maintainability of modernized code | All projects | Opt in. In the IDE or web application, choose the Generate unit tests for transformed code option when starting a job, or authorize it in chat. | 
| Code completeness validation | Confirm transformed code is complete (no code left behind) | All projects | Automatic. | 
| Functional equivalence validation | Confirm equivalent before and after functionality | Web API projects | Opt in, IDE or web-to-IDE only. Choose the Run and validate applications option when starting a job. | 
| UI equivalence validation | Confirm equivalent before and after UI | Web projects | Opt in, IDE or web-to-IDE only. Choose the Run and validate applications option when starting a job. | 

## Build verification
<a name="dotnet-testing-build-verification"></a>

AWS Transform verifies that your transformed code builds, and it iterates to correct build errors.

### Service build verification
<a name="dotnet-testing-service-build"></a>

When AWS Transform transforms your code, the service builds your projects and solution on Linux instances on AWS. The agent iterates to correct build errors. The [transformation report](dotnet-report.md) lists any build errors that the agent cannot resolve.

This feature is automatic.

### Local build verification
<a name="dotnet-testing-local-build"></a>

In Visual Studio IDE or web-to-IDE, a local build verification occurs after transformation. This verification confirms that the resulting solution builds on your local machine. The agent iterates to correct build errors. The transformation report lists any build errors that the agent cannot resolve.

This feature is automatic in these scenarios:
+ Transforming in Visual Studio IDE
+ Continuing a web job repository in the IDE through the [Beam to IDE](dotnet-web-final-summary.md#beam-transformed-repository) feature

## Unit test features
<a name="dotnet-testing-unit-tests"></a>

Unit tests are valuable for testing individual class methods. AWS Transform can port and execute existing unit tests, and generate missing unit tests for transformed code.

### Port and run existing unit tests
<a name="dotnet-testing-port-run"></a>

If your original solution contains unit test projects (MSTest, NUnit, xUnit), AWS Transform ports them to the target .NET version. The agent then executes the ported unit tests and summarizes the results in the transformation report. You can also run the ported tests yourself using Visual Studio Test Explorer or the `dotnet test` command.

This feature is automatic.

### Generate unit tests for transformed code
<a name="dotnet-testing-generate"></a>

AWS Transform can optionally generate unit tests for your transformed code. The agent assesses existing unit test coverage (MSTest, NUnit, xUnit) and automatically generates missing unit tests. The generated unit tests target the testable classes in your transformed .NET application, such as business logic and controllers. The transformation report describes the resulting unit test coverage.

**Note**  
AWS Transform generates unit tests **after** modernization. They do not validate original code functionality in the modernized code.

This is an opt-in feature. You can enable unit test generation either at the start of a job or after transformation:
+ **To generate unit tests during transformation:** Start a job. In the job settings, choose the **Generate unit tests for transformed code** option. AWS Transform includes the generated unit tests in the local build verification step.
+ **To generate unit tests after transformation:** Use interactive mode. After transformation, the agent prompts you whether to generate unit tests. AWS Transform does not include these unit tests in the local build verification step, which has already completed. If you generate unit tests at this point, you can make post-transformation code changes first.

## Validation features
<a name="dotnet-testing-validation"></a>

Validation features confirm that the original and transformed code are equivalent.

**Note**  
Validation features are in preview.

### Code completeness
<a name="dotnet-testing-code-completeness"></a>

This feature uses static code analysis to confirm that all original code has a counterpart in the transformed code. It verifies that no code is missing or left behind, such as a stub implementation. If the agent finds a gap, it transforms further to close the gap. The transformation report includes the code completeness results.

This feature is automatic.

### Run and validate
<a name="dotnet-testing-run-validate"></a>

With this feature enabled, AWS Transform launches the original and transformed editions of your projects and compares them for equivalence. UI validation checks front ends for visual equivalence, and functional validation checks back ends for functional equivalence.

If your Visual Studio solution contains multiple configurations, such as Production and Development, agent chat confirms which configuration to use for validation.

AWS Transform launches each project individually to validate it. If the project has dependencies, AWS Transform launches them as well.

**Note**  
The original application must build and run on your machine. If AWS Transform cannot launch an application, the agent asks you for the URL of a running copy, or you can skip validation for that project.

This feature is opt-in and is available only for IDE jobs and web-to-IDE jobs. To enable it, select the **Run and validate** option when starting a job, and confirm permission for AWS Transform to launch applications on local developer machines.

**Note**  
Functional validation invokes your web API endpoints, which might alter or delete data from your underlying data sources.

#### UI validation
<a name="dotnet-testing-ui-validation"></a>

This feature validates that transformed front ends have the same appearance and component layout as the original. This confirms that the front end retains its look and feel. AWS Transform launches the original and transformed web projects, opens each page by its URL, and captures screenshots of the original and transformed pages. It does not click through the application. If the agent detects visual gaps, it transforms further to close them. The transformation report includes the before-and-after screenshots and the validation results.

This feature is limited to web projects. AWS Transform does not interact with the pages, perform sign-in, or submit forms. AWS Transform does not validate pages that require sign-in, and supports only Windows authentication.

#### Functional validation
<a name="dotnet-testing-functional-validation"></a>

This feature validates that transformed back ends have the same functionality as the original, which confirms that the back end returns the same results. AWS Transform launches the original and transformed Web API projects and validates each endpoint it can reach. It captures responses from the original and transformed endpoints for comparison. If the agent detects response gaps, it transforms further to close them. The transformation report includes the before-and-after endpoint results.

This feature is limited to Web API projects. Only the following endpoints are eligible for functional validation testing:
+ Unsecured endpoints
+ Endpoints protected with [NTLM or Kerberos authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/windowsauth?view=aspnetcore-11.0&tabs=visual-studio) on the Microsoft Learn website
+ Endpoints whose authentication is disabled in the local development configuration, using the [IsDevelopment pattern](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/environments?view=aspnetcore-11.0) on the Microsoft Learn website

**Note**  
When AWS Transform invokes your web API endpoints, it might alter or delete data from your underlying data sources. To avoid this, you can review and customize the modernization plan, where the planned endpoint tests are listed. Remove the endpoint tests that you do not want to run.

#### Add generated tests to solution
<a name="dotnet-testing-add-tests"></a>

After validation, the agent asks whether to add the generated tests to your solution. If you agree, AWS Transform adds them as a test project that you can run again later.