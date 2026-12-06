

# Using Python libraries with AWS Glue

 You can install additional Python modules and libraries for use with AWS Glue ETL. For AWS Glue 2.0 and above, AWS Glue uses the Python Package Installer (pip3) to install additional modules used by AWS Glue ETL. AWS Glue provides multiple options to bring the additional Python modules to your AWS Glue job environment. You can use the `--additional-python-modules` parameter to bring in new modules using zip files containing bundled Python wheels (also known as "zip of wheels", available for AWS Glue 5.0 and above), individual Python wheel files, requirements files (requirements.txt, available for AWS Glue 5.0 and above), or a list of comma-separated Python modules. It could also be used to change the version of the python modules provided in the AWS Glue environment (see [Python modules already provided in AWS Glue](#glue-modules-provided) for more details). 

 For AWS Glue 5.0 and above, the recommended way to install Python modules is to run your job in a Python virtual environment (venv). For more information, see [(Recommended) Using a Python virtual environment in AWS Glue 5.0 or above](#glue-python-library-virtual-environments). 

**Topics**
+ [(Recommended) Using a Python virtual environment in AWS Glue 5.0 or above](#glue-python-library-virtual-environments)
+ [Installing additional Python modules with pip in AWS Glue 2.0 or later](#addl-python-modules-support)
+ [Including Python files with PySpark native features](#extra-py-files-support)
+ [Programming scripts that use visual transforms](#aws-glue-programming-with-cvt)
+ [Zipping libraries for inclusion](#aws-glue-programming-python-libraries-zipping)
+ [Loading Python libraries in AWS Glue Studio notebooks](#aws-glue-programming-python-libraries-notebooks)
+ [Loading Python libraries in a development endpoint in AWS Glue 0.9/1.0](#aws-glue-programming-python-libraries-dev-endpoint)
+ [Using Python libraries in a job or JobRun](#aws-glue-programming-python-libraries-job)
+ [Proactively analyze Python dependencies](#aws-glue-programming-analyzing-python-dependencies)
+ [Python modules already provided in AWS Glue](#glue-modules-provided)
+ [Appendix A: Creating a Zip of Wheels Artifact](#glue-python-library-zip-of-wheels-appendix)
+ [Appendix B: AWS Glue environment details](#glue-python-libraries-environment-details)

## (Recommended) Using a Python virtual environment in AWS Glue 5.0 or above
<a name="glue-python-library-virtual-environments"></a>

For AWS Glue 5.0 and above, running your job inside a Python virtual environment (venv) is the recommended way to install Python modules. Use a virtual environment for new jobs, and consider moving existing jobs to one.

With `--additional-python-modules` alone, pip resolves your dependencies from PyPI on every job run, so a new upstream release can change what your job installs. A virtual environment resolves them once and reuses the result, so later runs install the same versions. AWS Glue supports two ways to use one, and they differ in when that resolution happens and in which parameters you set:
+ **Service-generated virtual environment** – Available in AWS Glue 6.0 and later. You add the `--python-virtual-env-storage-prefix` parameter and keep your existing `--additional-python-modules` value. AWS Glue resolves your modules on the first job run, caches the virtual environment in Amazon S3, and reuses it on later runs, so no local build is required. Because AWS Glue creates it with `--system-site-packages`, the virtual environment inherits the modules already present in the base environment.
+ **Manually built virtual environment** – Available in AWS Glue 5.0 and later. You build the virtual environment on your local machine or in a CI/CD pipeline, upload it to Amazon S3, and reference it with the `--python-virtual-env` parameter. Your dependencies are resolved at build time, before any job runs. This gives you the most control, and it is the approach to use for complex dependency trees or when your build runs in a pipeline.

**Important**  
The two approaches differ in whether your job still has access to the modules listed in [Python modules already provided in AWS Glue](#glue-modules-provided):  
A **manually built** virtual environment replaces the Python environment entirely and inherits none of those modules. You must include every package your job needs, including packages that were previously available from the base environment such as boto3, numpy, and pandas.
A **service-generated** virtual environment inherits those modules, so this requirement does not apply.

For a comparison of the two approaches, migration steps for jobs that currently use `--additional-python-modules`, and troubleshooting guidance, see [Using Python virtual environments with AWS Glue](aws-glue-programming-python-virtual-environments.md).

## Installing additional Python modules with pip in AWS Glue 2.0 or later
<a name="addl-python-modules-support"></a>

AWS Glue uses the Python Package Installer (pip3) to install additional modules to be used by AWS Glue ETL. You can use the `--additional-python-modules` parameter with a list of comma-separated Python modules to add a new module or change the version of an existing module. You can install built wheel artifacts either through a zip of wheels or a standalone wheel artifact by uploading the file to Amazon S3, then including the path to the Amazon S3 object in your list of modules. For more information about setting job parameters, see [Using job parameters in AWS Glue jobs](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-glue-arguments.html).

 You can pass additional options to pip3 with the `--python-modules-installer-option` parameter. For example, you could pass `--only-binary` to force pip to install only pre-built artifacts for the packages specified by `--additional-python-modules`. For more examples, see [ Building Python modules from a wheel for Spark ETL workloads using AWS Glue 2.0 ](https://aws.amazon.com/blogs/big-data/building-python-modules-from-a-wheel-for-spark-etl-workloads-using-aws-glue-2-0/). 

### Best Practices for Python Dependency Management
<a name="glue-python-library-best-practices"></a>

For AWS Glue 5.0 and above, AWS Glue recommends running your job in a Python virtual environment (venv). Instead of resolving your dependencies from PyPI on every job run, a virtual environment resolves them once and reuses the result, so later runs install the same versions. For more information, see [(Recommended) Using a Python virtual environment in AWS Glue 5.0 or above](#glue-python-library-virtual-environments).

If you do use `--additional-python-modules` for a production workload, package all your Python dependencies as wheel files in a single zip artifact. Compared to the other `--additional-python-modules` forms, this provides:
+ **Deterministic execution**: Exact control over which package versions are installed
+ **Reliability**: No dependency on external package repositories during job execution
+ **Performance**: Single download operation instead of multiple network calls
+ **Offline installation**: Works in private VPC environments without internet access

#### Important Considerations
<a name="glue-python-library-important-considerations"></a>

Under the [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/), you are responsible for managing additional Python modules, libraries, and their dependencies. This includes:
+ **Security updates**: Regularly updating packages to address security vulnerabilities
+ **Version compatibility**: Ensuring packages are compatible with your AWS Glue version
+ **Testing**: Validating that your packaged dependencies work correctly in the Glue environment

If you have minimal dependencies, you may consider using individual wheel files instead.

The following sections describe the ways to specify modules with `--additional-python-modules`. For AWS Glue 5.0 and above, consider [(Recommended) Using a Python virtual environment in AWS Glue 5.0 or above](#glue-python-library-virtual-environments) instead.

### Installing additional Python libraries in AWS Glue 5.0 or above using Zip of Wheels
<a name="glue-python-library-installing-zip-of-wheels"></a>

AWS Glue 5.0 and above supports packaging multiple wheel files into a single zip artifact containing bundled Python wheels for more reliable and deterministic dependency management. To use this approach, create a zip file containing all your wheel dependencies and their transitive dependencies with the `.gluewheels.zip` suffix, upload it to Amazon S3, and reference it using the `--additional-python-modules` parameter. Be sure to add `--no-index` to the `--python-modules-installer-option` job parameter. With this configuration, the zip of wheels file essentially acts as a local index for pip to resolve dependencies from at runtime. This eliminates dependencies on external package repositories like PyPI during job execution, providing greater stability and consistency for production workloads. For example: 

```
--additional-python-modules s3://amzn-s3-demo-bucket/path/to/zip-of-wheels-1.0.0.gluewheels.zip
--python-modules-installer-option --no-index
```

For Instructions on how to create a zip of wheels file, see [Appendix A: Creating a Zip of Wheels Artifact](#glue-python-library-zip-of-wheels-appendix).

### Installing additional Python libraries using Wheel
<a name="glue-python-library-installing-wheel"></a>

AWS Glue supports installing custom Python packages using wheel (.whl) files stored in Amazon S3. To include wheel files in your AWS Glue jobs, provide a comma-separated list of your wheel files stored in s3 to the `--additional-python-modules` job parameter. For example: 

```
--additional-python-modules s3://amzn-s3-demo-bucket/path/to/package-1.0.0-py3-none-any.whl,s3://your-bucket/path/to/another-package-2.1.0-cp311-cp311-linux_x86_64.whl
```

This approach also supports when you need custom distributions, or packages with native dependencies that are pre-compiled for the correct operating system. For more examples, see [ Building Python modules from a wheel for Spark ETL workloads using AWS Glue 2.0](https://aws.amazon.com/blogs/big-data/building-python-modules-from-a-wheel-for-spark-etl-workloads-using-aws-glue-2-0/). 

### Installing additional Python libraries in AWS Glue 5.0 or above using requirements.txt
<a name="addl-python-modules-requirements-txt"></a>

In AWS Glue 5.0\+, you can provide the defacto-standard `requirements.txt` to manage Python library dependencies. To do that, provide following two job parameters:
+ Key: `--python-modules-installer-option`

  Value: `-r`
+ Key: `--additional-python-modules`

  Value: `s3://path_to_requirements.txt`

AWS Glue 5.0 nodes initially load python libraries specified in `requirements.txt`.

Here's a sample requirements.txt:

```
awswrangler==3.9.1
elasticsearch==8.15.1
PyAthena==3.9.0
PyMySQL==1.1.1
PyYAML==6.0.2
pyodbc==5.2.0
pyorc==0.9.0
redshift-connector==2.1.3
scipy==1.14.1
scikit-learn==1.5.2
SQLAlchemy==2.0.36
```

**Important**  
Use this option with caution, especially in production workloads. Pulling dependencies from PyPI at runtime is highly risky because you cannot be sure what artifact pip resolves to. Using unpinned library versions is especially risky since it pulls latest version of the python modules, which can introduce breaking changes or bring in incompatible python module. This could result in job failure due to python installation failure in AWS Glue job environment. While pinning library version increases stability, pip resolution is still not fully deterministic, so similar issues can arise. As a best practice, AWS Glue recommends using frozen artifacts such as zip of wheels or individual wheel files (see [Installing additional Python libraries in AWS Glue 5.0 or above using Zip of Wheels](#glue-python-library-installing-zip-of-wheels) for more details). 

**Important**  
If you do not pin the versions of your transitive dependencies, a primary dependency may pull incompatible transitive dependency versions. As a best practice, all library versions should be pinned for increased consistency in AWS Glue jobs. Even better, AWS Glue recommends packaging your dependencies into a zip of wheels file to ensure maximum consistency and reliability for your production workloads. 

### Installing additional Python libraries directly configuring as comma separated list
<a name="glue-python-library-installing-comma-separated-list"></a>

To update or to add a new Python module AWS Glue allows passing `--additional-python-modules` parameter with a list of comma-separated Python modules as values. For example to update/ add scikit-learn module use the following key/value: `"--additional-python-modules", "scikit-learn==0.21.3"`. You have two options to directly configure the python modules.
+ **Pinned Python Module**

  `"--additional-python-modules", "scikit-learn==0.21.3,ephem==4.1.6"`
+ **Unpinned Python Module: (Not recommended for Production Workloads)**

  `"--additional-python-modules", "scikit-learn>==0.20.0,ephem>=4.0.0"`

  OR

  `"--additional-python-modules", "scikit-learn,ephem"`

**Important**  
Use this option with caution, especially in production workloads. Pulling dependencies from PyPI at runtime is highly risky because you cannot be sure what artifact pip resolves to. Using unpinned library versions is especially risky since it pulls latest version of the python modules, which can introduce breaking changes or bring in incompatible python module. This could result in job failure due to python installation failure in AWS Glue job environment. While pinning library version increases stability, pip resolution is still not fully deterministic, so similar issues can arise. As a best practice, AWS Glue recommends using frozen artifacts such as zip of wheels or individual wheel files (see [Installing additional Python libraries in AWS Glue 5.0 or above using Zip of Wheels](#glue-python-library-installing-zip-of-wheels) for more details).

**Important**  
If you do not pin the versions of your transitive dependencies, a primary dependency may pull incompatible transitive dependency versions. As a best practice, all library versions should be pinned for increased consistency in AWS Glue jobs. Even better, AWS Glue recommends packaging your dependencies into a zip of wheels file to ensure maximum consistency and reliability for your production workloads. 

## Including Python files with PySpark native features
<a name="extra-py-files-support"></a>

AWS Glue uses PySpark to include Python files in AWS Glue ETL jobs. You will want to use `--additional-python-modules` to manage your dependencies when available. You can use the `--extra-py-files` job parameter to include Python files. Dependencies must be hosted in Amazon S3 and the argument value should be a comma delimited list of Amazon S3 paths with no spaces. This functionality behaves like the Python dependency management you would use with Spark. For more information on Python dependency management in Spark, see [Using PySpark Native Features](https://spark.apache.org/docs/latest/api/python/tutorial/python_packaging.html#using-pyspark-native-features) page in Apache Spark documentation. `--extra-py-files` is useful in cases where your additional code is not packaged, or when you are migrating a Spark program with an existing toolchain for managing dependencies. For your dependency tooling to be maintainable, you will have to bundle your dependencies before submitting. 

## Programming scripts that use visual transforms
<a name="aws-glue-programming-with-cvt"></a>

 When you create a AWS Glue job using the AWS Glue Studio visual interface, you can transform your data with managed data transform nodes and custom visual transforms. For more information about managed data transform nodes, see [Transform data with AWS Glue managed transforms](edit-jobs-transforms.md). For more information about custom visual transforms, see [Transform data with custom visual transforms](custom-visual-transform.md). Scripts using visual transforms can only be generated when your job **Language** is set to use Python.

 When generating a AWS Glue job using visual transforms, AWS Glue Studio will include these transforms in the runtime environment using the `--extra-py-files` parameter in the job configuration. For more information about job parameters, see [Using job parameters in AWS Glue jobs](aws-glue-programming-etl-glue-arguments.md). When making changes to a generated script or runtime environment, you will need to preserve this job configuration for your script to run successfully.

## Zipping libraries for inclusion
<a name="aws-glue-programming-python-libraries-zipping"></a>

Unless a library is contained in a single `.py` file, it should be packaged in a `.zip` archive. The package directory should be at the root of the archive, and must contain an `__init__.py` file for the package. Python will then be able to import the package in the normal way.

If your library only consists of a single Python module in one `.py` file, you do not need to place it in a `.zip` file.

## Loading Python libraries in AWS Glue Studio notebooks
<a name="aws-glue-programming-python-libraries-notebooks"></a>

 To specify Python libraries in AWS Glue Studio notebooks, see [ Installing additional Python modules. ](https://docs.aws.amazon.com/glue/latest/dg/manage-notebook-sessions.html#specify-default-modules) 

## Loading Python libraries in a development endpoint in AWS Glue 0.9/1.0
<a name="aws-glue-programming-python-libraries-dev-endpoint"></a>

If you are using different library sets for different ETL scripts, you can either set up a separate development endpoint for each set, or you can overwrite the library `.zip` file(s) that your development endpoint loads every time you switch scripts.

You can use the console to specify one or more library .zip files for a development endpoint when you create it. After assigning a name and an IAM role, choose **Script Libraries and job parameters (optional)** and enter the full Amazon S3 path to your library `.zip` file in the **Python library path** box. For example:

```
s3://{{bucket}}/{{prefix/}}site-packages.zip
```

If you want, you can specify multiple full paths to files, separating them with commas but no spaces, like this:

```
s3://bucket/prefix/lib_A.zip,s3://bucket_B/prefix/lib_X.zip
```

If you update these `.zip` files later, you can use the console to re-import them into your development endpoint. Navigate to the developer endpoint in question, check the box beside it, and choose **Update ETL libraries** from the **Action** menu.

In a similar way, you can specify library files using the AWS Glue APIs. When you create a development endpoint by calling [CreateDevEndpoint action (Python: create\_dev\_endpoint)](aws-glue-api-dev-endpoint.md#aws-glue-api-dev-endpoint-CreateDevEndpoint), you can specify one or more full paths to libraries in the `ExtraPythonLibsS3Path` parameter, in a call that looks this:

```
dep = glue.create_dev_endpoint(
             EndpointName="{{testDevEndpoint}}",
             RoleArn="{{arn:aws:iam::123456789012}}",
             SecurityGroupIds="{{sg-7f5ad1ff}}",
             SubnetId="{{subnet-c12fdba4}}",
             PublicKey="{{ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCtp04H/y...}}",
             NumberOfNodes={{3}},
             ExtraPythonLibsS3Path="{{s3://bucket/prefix/lib_A.zip,s3://bucket_B/prefix/lib_X.zip}}")
```

When you update a development endpoint, you can also update the libraries it loads using a [DevEndpointCustomLibraries](aws-glue-api-dev-endpoint.md#aws-glue-api-dev-endpoint-DevEndpointCustomLibraries) object and setting the `UpdateEtlLibraries ` parameter to `True` when calling [UpdateDevEndpoint (update\_dev\_endpoint)](aws-glue-api-dev-endpoint.md#aws-glue-api-dev-endpoint-UpdateDevEndpoint).

## Using Python libraries in a job or JobRun
<a name="aws-glue-programming-python-libraries-job"></a>

When you are creating a new Job on the console, you can specify one or more library .zip files by choosing **Script Libraries and job parameters (optional)** and entering the full Amazon S3 library path(s) in the same way you would when creating a development endpoint:

```
s3://bucket/prefix/lib_A.zip,s3://bucket_B/prefix/lib_X.zip
```

If you are calling [CreateJob (create\_job)](aws-glue-api-jobs-job.md#aws-glue-api-jobs-job-CreateJob), you can specify one or more full paths to default libraries using the `--extra-py-files` default parameter, like this:

```
job = glue.create_job(Name='{{sampleJob}}',
                      Role='{{Glue_DefaultRole}}',
                      Command={'Name': 'glueetl',
                               'ScriptLocation': '{{s3://my_script_bucket/scripts/my_etl_script.py}}'},
                      DefaultArguments={'--extra-py-files': '{{s3://bucket/prefix/lib_A.zip,s3://bucket_B/prefix/lib_X.zip}}'})
```

Then when you are starting a JobRun, you can override the default library setting with a different one:

```
runId = glue.start_job_run(JobName='{{sampleJob}}',
                           Arguments={'--extra-py-files': '{{s3://bucket/prefix/lib_B.zip}}'})
```

## Proactively analyze Python dependencies
<a name="aws-glue-programming-analyzing-python-dependencies"></a>

 To proactively identify potential dependency issues before deploying to AWS Glue, you can use the dependency analysis tool to validate your Python packages against your target AWS Glue environment. 

 AWS provides an open-source Python dependency analyzer tool specifically designed for AWS Glue environments. This tool is available in the AWS Glue samples repository and can be used locally to validate your dependencies before deployment. 

 This analysis helps ensure your dependencies follow the recommended practice of pinning all library versions for consistent production deployments. For more details, please see the tool's [ README ](https://github.com/aws-samples/aws-glue-samples/tree/master/utilities/glue_python_dependency_analyzer). 

### Using the AWS Glue Dependency Analyzer
<a name="w2aac71c11c14c18c43c11b1"></a>

 The AWS Glue Python Dependency Analyzer helps identify unpinned dependencies and version conflicts by simulating pip installation with platform-specific constraints that match your target AWS Glue environment. 

```
# Analyze a single Glue job
python glue_dependency_analyzer.py -j my-glue-job

# Analyze multiple jobs with specific AWS configuration
python glue_dependency_analyzer.py -j job1 -j job2 --aws-profile production --aws-region us-west-2
```

 The tool will flag: 
+  Unpinned dependencies that could install different versions across job runs 
+  Version conflicts between packages 
+  Dependencies not available for your target AWS Glue environment 

## Analyze and fix job failures due to Python dependencies with Amazon Q Developer
<a name="aws-glue-programming-analyze-job-failures-with-amazon-q"></a>

 Amazon Q Developer is a generative artificial intelligence (AI) powered conversational assistant that can help you understand, build, extend, and operate AWS applications. You can download it by following the instructions in the Getting started guide for Amazon Q. 

 Amazon Q Developer can be used to analyze and fix job failures due to python dependency. We suggest using the following prompt by replacing the job <Job-Name> placeholder with the name of your glue job. 

```
I have an AWS Glue job named <Job-Name> that has failed due to Python module installation conflicts. Please assist in diagnosing and resolving this issue using the following systematic approach. Proceed once sufficient information is available.

Objective: Implement a fix that addresses the root cause module while minimizing disruption to the existing working environment.

Step 1: Root Cause Analysis
• Retrieve the most recent failed job run ID for the specified Glue job
• Extract error logs from CloudWatch Logs using the job run ID as a log stream prefix
• Analyze the logs to identify:
  • The recently added or modified Python module that triggered the dependency conflict
  • The specific dependency chain causing the installation failure
  • Version compatibility conflicts between required and existing modules

Step 2: Baseline Configuration Identification
• Locate the last successful job run ID prior to the dependency failure
• Document the Python module versions that were functioning correctly in that baseline run
• Establish the compatible version constraints for conflicting dependencies

Step 3: Targeted Resolution Implementation
• Apply pinning by updating the job's additional_python_modules parameter
• Pin only the root cause module and its directly conflicting dependencies to compatible versions, and do not remove python modules unless necessary
• Preserve flexibility for non-conflicting modules by avoiding unnecessary version constraints
• Deploy the configuration changes with minimal changes to the existing configuration and execute a validation test run. Do not change the Glue versions.

Implementation Example:
Scenario: Recently added pandas==2.0.0 to additional_python_modules
Error: numpy version conflict (pandas 2.0.0 requires numpy>=1.21, but existing job code requires numpy<1.20)
Resolution: Update additional_python_modules to "pandas==1.5.3,numpy==1.19.5"
Rationale: Use pandas 1.5.3 (compatible with numpy 1.19.5) and pin numpy to last known working version

Expected Outcome: Restore job functionality with minimal configuration changes while maintaining system stability.
```

 The prompt instructs Q to: 

1. Fetch the latest failed job run ID

1. Find associated logs and details

1. Find successful job runs to detect any changed Python packages

1. Make any configuration fixes and trigger another test run

## Python modules already provided in AWS Glue
<a name="glue-modules-provided"></a>

To change the version of these provided modules, provide new versions with the `--additional-python-modules` job parameter.

------
#### [ AWS Glue version 6.1 ]

AWS Glue version 6.1 includes the following Python modules out of the box. Compared with AWS Glue version 6.0, the Python interpreter moves from 3.13 to 3.14, `certifi` is updated, and `duckdb` is newly included; all other module versions are unchanged.
+ aiobotocore==3.4.0
+ aiohappyeyeballs==2.6.1
+ aiohttp==3.13.5
+ aioitertools==0.13.0
+ aiosignal==1.4.0
+ appdirs==1.4.4
+ attrs==26.1.0
+ boto3==1.42.84
+ botocore==1.42.84
+ certifi==2026.10.23
+ charset-normalizer==3.4.7
+ choreographer==1.2.1
+ contourpy==1.3.3
+ cycler==0.12.1
+ distlib==0.4.0
+ duckdb==1.5.6
+ filelock==3.25.2
+ fonttools==4.62.1
+ frozenlist==1.8.0
+ fsspec==2026.3.0
+ googleapis-common-protos==1.75.0
+ grpcio-status==1.81.0
+ grpcio==1.81.0
+ idna==3.11
+ iniconfig==2.3.0
+ jmespath==1.1.0
+ kaleido==1.2.0
+ kiwisolver==1.5.0
+ logistro==2.0.1
+ matplotlib==3.10.8
+ multidict==6.7.1
+ narwhals==2.19.0
+ numpy==2.4.4
+ orjson==3.11.8
+ packaging==26.0
+ pandas==2.3.3
+ pillow==12.2.0
+ pip==24.0
+ platformdirs==4.9.6
+ plotly==6.7.0
+ pluggy==1.6.0
+ propcache==0.4.1
+ protobuf==7.35.0
+ pyarrow==23.0.1
+ Pygments==2.20.0
+ pyparsing==3.3.2
+ pytest-timeout==2.4.0
+ pytest==9.0.3
+ python-dateutil==2.9.0.post0
+ python-discovery==1.2.2
+ pytz==2026.1.post1
+ PyYAML==6.0.3
+ requests==2.33.1
+ s3fs==2026.3.0
+ s3transfer==0.16.0
+ seaborn==0.13.2
+ setuptools==79.0.1
+ simplejson==3.20.2
+ six==1.17.0
+ tenacity==9.1.2
+ typing\_extensions==4.15.0
+ tzdata==2026.1
+ urllib3==2.6.3
+ uv==0.11.6
+ virtualenv==21.2.1
+ wrapt==2.1.2
+ yarl==1.23.0
+ zstandard==0.25.0

------
#### [ AWS Glue version 6.0 ]

AWS Glue version 6.0 includes the following Python modules out of the box:
+ aiobotocore==3.4.0
+ aiohappyeyeballs==2.6.1
+ aiohttp==3.13.5
+ aioitertools==0.13.0
+ aiosignal==1.4.0
+ appdirs==1.4.4
+ attrs==26.1.0
+ boto3==1.42.84
+ botocore==1.42.84
+ certifi==2026.2.25
+ charset-normalizer==3.4.7
+ choreographer==1.2.1
+ contourpy==1.3.3
+ cycler==0.12.1
+ distlib==0.4.0
+ filelock==3.25.2
+ fonttools==4.62.1
+ frozenlist==1.8.0
+ fsspec==2026.3.0
+ googleapis-common-protos==1.75.0
+ grpcio-status==1.81.0
+ grpcio==1.81.0
+ idna==3.11
+ iniconfig==2.3.0
+ jmespath==1.1.0
+ kaleido==1.2.0
+ kiwisolver==1.5.0
+ logistro==2.0.1
+ matplotlib==3.10.8
+ multidict==6.7.1
+ narwhals==2.19.0
+ numpy==2.4.4
+ orjson==3.11.8
+ packaging==26.0
+ pandas==2.3.3
+ pillow==12.2.0
+ pip==24.0
+ platformdirs==4.9.6
+ plotly==6.7.0
+ pluggy==1.6.0
+ propcache==0.4.1
+ protobuf==7.35.0
+ pyarrow==23.0.1
+ Pygments==2.20.0
+ pyparsing==3.3.2
+ pytest-timeout==2.4.0
+ pytest==9.0.3
+ python-dateutil==2.9.0.post0
+ python-discovery==1.2.2
+ pytz==2026.1.post1
+ PyYAML==6.0.3
+ requests==2.33.1
+ s3fs==2026.3.0
+ s3transfer==0.16.0
+ seaborn==0.13.2
+ setuptools==79.0.1
+ simplejson==3.20.2
+ six==1.17.0
+ tenacity==9.1.2
+ typing\_extensions==4.15.0
+ tzdata==2026.1
+ urllib3==2.6.3
+ uv==0.11.6
+ virtualenv==21.2.1
+ wrapt==2.1.2
+ yarl==1.23.0
+ zstandard==0.25.0

------
#### [ AWS Glue version 5.1 ]

AWS Glue version 5.1 includes the following Python modules out of the box:
+ aiobotocore==2.25.1
+ aiohappyeyeballs==2.6.1
+ aiohttp==3.13.2
+ aioitertools==0.12.0
+ aiosignal==1.4.0
+ appdirs==1.4.4
+ attrs==25.4.0
+ boto3==1.40.61
+ botocore==1.40.61
+ certifi==2025.10.5
+ charset-normalizer==3.4.4
+ choreographer==1.2.0
+ contourpy==1.3.3
+ cycler==0.12.1
+ distlib==0.4.0
+ filelock==3.20.0
+ fonttools==4.60.1
+ frozenlist==1.8.0
+ fsspec==2025.10.0
+ idna==3.11
+ iniconfig==2.3.0
+ jmespath==1.0.1
+ kaleido==1.2.0
+ kiwisolver==1.4.9
+ logistro==2.0.1
+ matplotlib==3.10.7
+ multidict==6.7.0
+ narwhals==2.10.2
+ numpy==2.3.4
+ orjson==3.11.4
+ packaging==25.0
+ pandas==2.3.3
+ pillow==12.0.0
+ pip==24.0
+ platformdirs==4.5.0
+ plotly==6.4.0
+ pluggy==1.6.0
+ propcache==0.4.1
+ pyarrow==22.0.0
+ Pygments==2.19.2
+ pyparsing==3.2.5
+ pytest-timeout==2.4.0
+ pytest==8.4.2
+ python-dateutil==2.9.0.post0
+ pytz==2025.2
+ requests==2.32.5
+ s3fs==2025.10.0
+ s3transfer==0.14.0
+ seaborn==0.13.2
+ setuptools==79.0.1
+ simplejson==3.20.2
+ six==1.17.0
+ tenacity==9.1.2
+ typing\_extensions==4.15.0
+ tzdata==2025.2
+ urllib3==2.5.0
+ uv==0.9.7
+ virtualenv==20.35.4
+ wrapt==1.17.3
+ yarl==1.22.0

------
#### [ AWS Glue version 5.0 ]

AWS Glue version 5.0 includes the following Python modules out of the box:
+ aiobotocore==2.13.1
+ aiohappyeyeballs==2.3.5
+ aiohttp==3.10.1
+ aioitertools==0.11.0
+ aiosignal==1.3.1
+ appdirs==1.4.4
+ attrs==24.2.0
+ boto3==1.34.131
+ botocore==1.34.131
+ certifi==2024.7.4
+ charset-normalizer==3.3.2
+ contourpy==1.2.1
+ cycler==0.12.1
+ fonttools==4.53.1
+ frozenlist==1.4.1
+ fsspec==2024.6.1
+ idna==2.10
+ jmespath==0.10.0
+ kaleido==0.2.1
+ kiwisolver==1.4.5
+ matplotlib==3.9.0
+ multidict==6.0.5
+ numpy==1.26.4
+ packaging==24.1
+ pandas==2.2.2
+ pillow==10.4.0
+ pip==23.0.1
+ plotly==5.23.0
+ pyarrow==17.0.0
+ pyparsing==3.1.2
+ python-dateutil==2.9.0.post0
+ pytz==2024.1
+ requests==2.32.2
+ s3fs==2024.6.1
+ s3transfer==0.10.2
+ seaborn==0.13.2
+ setuptools==59.6.0
+ six==1.16.0
+ tenacity==9.0.0
+ tzdata==2024.1
+ urllib3==1.25.10
+ virtualenv==20.4.0
+ wrapt==1.16.0
+ yarl==1.9.4

------
#### [ AWS Glue version 4.0 ]

AWS Glue version 4.0 includes the following Python modules out of the box:
+ aiobotocore==2.4.1
+ aiohttp==3.8.3
+ aioitertools==0.11.0
+ aiosignal==1.3.1
+ async-timeout==4.0.2
+ asynctest==0.13.0
+ attrs==22.2.0
+ avro-python3==1.10.2
+ boto3==1.24.70
+ botocore==1.27.59
+ certifi==2021.5.30
+ chardet==3.0.4
+ charset-normalizer==2.1.1
+ click==8.1.3
+ cycler==0.10.0
+ Cython==0.29.32
+ fsspec==2021.8.1
+ idna==2.10
+ importlib-metadata==5.0.0
+ jmespath==0.10.0
+ joblib==1.0.1
+ kaleido==0.2.1
+ kiwisolver==1.4.4
+ matplotlib==3.4.3
+ mpmath==1.2.1
+ multidict==6.0.4
+ nltk==3.7
+ numpy==1.23.5
+ packaging==23.0
+ pandas==1.5.1
+ patsy==0.5.1
+ Pillow==9.4.0
+ pip==23.0.1
+ plotly==5.16.0
+ pmdarima==2.0.1
+ ptvsd==4.3.2
+ pyarrow==10.0.0
+ pydevd==2.5.0
+ pyhocon==0.3.58
+ PyMySQL==1.0.2
+ pyparsing==2.4.7
+ python-dateutil==2.8.2
+ pytz==2021.1
+ PyYAML==6.0.1
+ regex==2022.10.31
+ requests==2.23.0
+ s3fs==2022.11.0
+ s3transfer==0.6.0
+ scikit-learn==1.1.3
+ scipy==1.9.3
+ setuptools==49.1.3
+ six==1.16.0
+ statsmodels==0.13.5
+ subprocess32==3.5.4
+ sympy==1.8
+ tbats==1.1.0
+ threadpoolctl==3.1.0
+ tqdm==4.64.1
+ typing\_extensions==4.4.0
+ urllib3==1.25.11
+ wheel==0.37.0
+ wrapt==1.14.1
+ yarl==1.8.2
+ zipp==3.10.0

------
#### [ AWS Glue version 3.0 ]

AWS Glue version 3.0 includes the following Python modules out of the box:,
+ aiobotocore==1.4.2
+ aiohttp==3.8.3
+ aioitertools==0.11.0
+ aiosignal==1.3.1
+ async-timeout==4.0.2
+ asynctest==0.13.0
+ attrs==22.2.0
+ avro-python3==1.10.2
+ boto3==1.18.50
+ botocore==1.21.50
+ certifi==2021.5.30
+ chardet==3.0.4
+ charset-normalizer==2.1.1
+ click==8.1.3
+ cycler==0.10.0
+ Cython==0.29.4
+ docutils==0.17.1
+ enum34==1.1.10
+ frozenlist==1.3.3
+ fsspec==2021.8.1
+ idna==2.10
+ importlib-metadata==6.0.0
+ jmespath==0.10.0
+ joblib==1.0.1
+ kiwisolver==1.3.2
+ matplotlib==3.4.3
+ mpmath==1.2.1
+ multidict==6.0.4
+ nltk==3.6.3
+ numpy==1.19.5
+ packaging==23.0
+ pandas==1.3.2
+ patsy==0.5.1
+ Pillow==9.4.0
+ pip==23.0
+ pmdarima==1.8.2
+ ptvsd==4.3.2
+ pyarrow==5.0.0
+ pydevd==2.5.0
+ pyhocon==0.3.58
+ PyMySQL==1.0.2
+ pyparsing==2.4.7
+ python-dateutil==2.8.2
+ pytz==2021.1
+ PyYAML==5.4.1
+ regex==2022.10.31
+ requests==2.23.0
+ s3fs==2021.8.1
+ s3transfer==0.5.0
+ scikit-learn==0.24.2
+ scipy==1.7.1
+ six==1.16.0
+ Spark==1.0
+ statsmodels==0.12.2
+ subprocess32==3.5.4
+ sympy==1.8
+ tbats==1.1.0
+ threadpoolctl==3.1.0
+ tqdm==4.64.1
+ typing\_extensions==4.4.0
+ urllib3==1.25.11
+ wheel==0.37.0
+ wrapt==1.14.1
+ yarl==1.8.2
+ zipp==3.12.0

------
#### [ AWS Glue version 2.0 ]

AWS Glue version 2.0 includes the following Python modules out of the box:
+ avro-python3==1.10.0
+ awscli==1.27.60
+ boto3==1.12.4
+ botocore==1.15.4
+ certifi==2019.11.28
+ chardet==3.0.4
+ click==8.1.3
+ colorama==0.4.4
+ cycler==0.10.0
+ Cython==0.29.15
+ docutils==0.15.2
+ enum34==1.1.9
+ fsspec==0.6.2
+ idna==2.9
+ importlib-metadata==6.0.0
+ jmespath==0.9.4
+ joblib==0.14.1
+ kiwisolver==1.1.0
+ matplotlib==3.1.3
+ mpmath==1.1.0
+ nltk==3.5
+ numpy==1.18.1
+ pandas==1.0.1
+ patsy==0.5.1
+ pmdarima==1.5.3
+ ptvsd==4.3.2
+ pyarrow==0.16.0
+ pyasn1==0.4.8
+ pydevd==1.9.0
+ pyhocon==0.3.54
+ PyMySQL==0.9.3
+ pyparsing==2.4.6
+ python-dateutil==2.8.1
+ pytz==2019.3
+ PyYAML==5.3.1
+ regex==2022.10.31
+ requests==2.23.0
+ rsa==4.7.2
+ s3fs==0.4.0
+ s3transfer==0.3.3
+ scikit-learn==0.22.1
+ scipy==1.4.1
+ setuptools==45.2.0
+ six==1.14.0
+ Spark==1.0
+ statsmodels==0.11.1
+ subprocess32==3.5.4
+ sympy==1.5.1
+ tbats==1.0.9
+ tqdm==4.64.1
+ typing-extensions==4.4.0
+ urllib3==1.25.8
+ wheel==0.35.1
+ zipp==3.12.0

------

## Appendix A: Creating a Zip of Wheels Artifact
<a name="glue-python-library-zip-of-wheels-appendix"></a>

We demonstrate by example how to create a zip of wheels artifact. The example shown downloads the packages `cryptography` and `scipy` into a zip of wheels artifact and copies the zip of wheels to an Amazon S3 location.

1. You must run the commands to create the zip of wheels in an Amazon Linux environment similar to Glue's environment. See [Appendix B: AWS Glue environment details](#glue-python-libraries-environment-details). Glue 5.1 uses AL2023 with python version 3.11. Create Dockerfile that will build this environment:

   ```
   FROM --platform=linux/amd64 public.ecr.aws/amazonlinux/amazonlinux:2023-minimal
   
   # Install Python 3.11, pip, and zip utility
   RUN dnf install -y python3.11 pip zip && \
       dnf clean all
   
   WORKDIR /build
   ```

1. Create a requirements.txt file

   ```
   cryptography
   scipy
   ```

1. Build and spin up docker container

   ```
   # Build docker image
   docker build --platform linux/amd64 -t glue-wheel-builder .
   
   # Spin up container
   docker run --platform linux/amd64 -v $(pwd)/requirements.txt:/input/requirements.txt:ro -v $(pwd):/output -it glue-wheel-builder bash
   ```

1. Run the following commands in the docker image

   ```
   # Create a directory for the wheels
   mkdir wheels
   
   # Copy requirements.txt into wheels directory
   cp /input/requirements.txt wheels/
   
   # Download the wheels with the correct platform and Python version
   pip3 download \
       -r wheels/requirements.txt \
       --dest wheels/ \
       --platform manylinux2014_x86_64 \
       --python-version 311 \
       --only-binary=:all:
   
   # Package the wheels into a zip archive with the .gluewheels.zip suffix
   zip -r mylibraries-1.0.0.gluewheels.zip wheels/
   
   # Copy zip to output
   cp mylibraries-1.0.0.gluewheels.zip /output/
   
   # Exit the container
   exit
   ```

1. Upload zip of wheels to Amazon S3 location

   ```
   aws s3 cp mylibraries-1.0.0.gluewheels.zip s3://amzn-s3-demo-bucket/example-prefix/
   ```

1. Optional cleanup

   ```
   rm mylibraries-1.0.0.gluewheels.zip
   rm Dockerfile
   rm requirements.txt
   ```

1. Run the Glue job with the following job args:

   ```
   --additional-python-modules s3://amzn-s3-demo-bucket/example-prefix/mylibraries-1.0.0.gluewheels.zip
   --python-modules-installer-option --no-index
   ```

## Appendix B: AWS Glue environment details
<a name="glue-python-libraries-environment-details"></a>


**Glue Version Compatibility and Installation Methods**  

| AWS Glue version | Python version | Base image | glibc version | Compatible platform tags | 
| --- | --- | --- | --- | --- | 
| 6.1 | 3.14 | [Amazon Linux 2023 (AL2023)](https://aws.amazon.com/linux/amazon-linux-2023/) | 2.34 | For arm64 (Graviton) workers:<br />manylinux\_2\_34\_aarch64<br />manylinux\_2\_28\_aarch64<br />manylinux2014\_aarch64<br />For x86\_64 workers:<br />manylinux\_2\_34\_x86\_64<br />manylinux\_2\_28\_x86\_64<br />manylinux2014\_x86\_64 | 
| 6.0 | 3.13 | [Amazon Linux 2023 (AL2023)](https://aws.amazon.com/linux/amazon-linux-2023/) | 2.34 | For arm64 (Graviton) workers:<br />manylinux\_2\_34\_aarch64<br />manylinux\_2\_28\_aarch64<br />manylinux2014\_aarch64<br />For x86\_64 workers:<br />manylinux\_2\_34\_x86\_64<br />manylinux\_2\_28\_x86\_64<br />manylinux2014\_x86\_64 | 
| 5.1 | 3.11 | [Amazon Linux 2023 (AL2023)](https://aws.amazon.com/linux/amazon-linux-2023/) | 2.34 | manylinux\_2\_34\_x86\_64<br />manylinux\_2\_28\_x86\_64<br />manylinux2014\_x86\_64 | 
| 5.0 | 3.11 | [Amazon Linux 2023 (AL2023)](https://aws.amazon.com/linux/amazon-linux-2023/) | 2.34 | manylinux\_2\_34\_x86\_64<br />manylinux\_2\_28\_x86\_64<br />manylinux2014\_x86\_64 | 
| 4.0 | 3.10 | [Amazon Linux 2 (AL2)](https://aws.amazon.com/amazon-linux-2/) | 2.26 | manylinux2014\_x86\_64 | 
| 3.0 | 3.7 | [Amazon Linux 2 (AL2)](https://aws.amazon.com/amazon-linux-2/) | 2.26 | manylinux2014\_x86\_64 | 
| 2.0 | 3.7 | [Amazon Linux AMI (AL1)](https://aws.amazon.com/amazon-linux-ami/) | 2.17 | manylinux2014\_x86\_64 | 

 Under the [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/), you are responsible for the management of additional Python modules, libraries, and their dependencies that you use with your AWS Glue ETL jobs. This includes applying updates and security patches. 

 AWS Glue does not support compiling native code in the job environment. However, AWS Glue jobs run within an Amazon-managed Linux environment. You may be able to provide your native dependencies in a compiled form through a Python wheel file. Please refer to above table for AWS Glue version compatibility details. 

**Important**  
 Using incompatible dependencies can result in runtime issues, particularly for libraries with native extensions that must match the target environment's architecture and system libraries. Each AWS Glue version runs on a specific Python version with pre-installed libraries and system configurations. 