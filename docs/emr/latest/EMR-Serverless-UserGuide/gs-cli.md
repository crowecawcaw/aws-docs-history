

# Getting started from the AWS CLI

This tutorial shows how to create an Amazon EMR Serverless application with the AWS Command Line Interface (AWS CLI). You run a sample job, review its output, and delete the resources you created.

The EMR Serverless jobs and Amazon Simple Storage Service (Amazon S3) storage and requests in this tutorial incur charges to your AWS account.

**Topics**
+ [Prerequisites](#gs-cli-prerequisites)
+ [Step 1: Create an EMR Serverless application](#gs-application-cli)
+ [Step 2: Submit a job run to your EMR Serverless application](#gs-job-run-cli)
+ [Step 3: Review your job run's output](#gs-output-cli)
+ [Step 4: Clean up](#gs-cleanup-cli)

## Prerequisites
<a name="gs-cli-prerequisites"></a>

Before you begin, make sure that you have the following:
+ An AWS account with permissions to use EMR Serverless. For instructions on setting up your account, see [Prerequisites for getting started with EMR Serverless](setting-up.md). For information about the required permissions, see [Grant permissions to use EMR Serverless](getting-started.md#gs-permissions).
+ The AWS CLI version 2 installed and configured. For instructions on installing and configuring the AWS CLI, see [Install and configure the AWS CLI](setting-up.md#setting-up-cli).
+ A Bash or Zsh shell to run the examples.
+ An Amazon S3 bucket dedicated to this tutorial. For instructions on preparing storage, see [Prepare storage for EMR Serverless](getting-started.md#gs-prepare-storage).
+ A job runtime role and its Amazon Resource Name (ARN). For instructions on creating a job runtime role, see [Create a job runtime role](getting-started.md#gs-runtime-role).

Use the same AWS account and AWS Region throughout the tutorial.

Amazon S3 encrypts new object uploads by default, including the script, output, and logs stored by this tutorial. For more information about default encryption, see [Configuring default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html) in the *Amazon S3 User Guide*.

## Step 1: Create an EMR Serverless application
<a name="gs-application-cli"></a>

To display command output without a pager, run the following Bash or Zsh command:

```bash,sh,zsh
export AWS_PAGER=""
```

For help with the EMR Serverless commands, run `aws emr-serverless help`.

Use the [create-application](https://docs.aws.amazon.com/emr-serverless/latest/APIReference/API_CreateApplication.html) command to create your first EMR Serverless application. You need to specify the application type and the Amazon EMR release label associated with the application version you want to use. The name of the application is optional.

------
#### [ Spark ]

To create a Spark application, run the following command.

```bash,sh,zsh
aws emr-serverless create-application \
    --release-label emr-6.6.0 \
    --type "SPARK" \
    --name my-application
```

------
#### [ Hive ]

To create a Hive application, run the following command. 

```bash,sh,zsh
aws emr-serverless create-application \
    --release-label emr-6.6.0 \
    --type "HIVE" \
    --name my-application
```

------

Note the application ID returned in the output. You'll use the ID to start the application and during job submission, referred to after this as the `{{application-id}}`.

Before you move on to [Step 2: Submit a job run to your EMR Serverless application](#gs-job-run-cli), make sure that your application has reached the `CREATED` state with the [get-application](https://docs.aws.amazon.com/emr-serverless/latest/APIReference/API_GetApplication.html) API.

```bash,sh,zsh
aws emr-serverless get-application \
    --application-id {{application-id}}
```

EMR Serverless creates workers to accommodate your requested jobs. By default, these are created on demand, but you can also specify a pre-initialized capacity by setting the `initialCapacity` parameter when you create the application. You can also limit the total maximum capacity that an application can use with the `maximumCapacity` parameter. To learn more about these options, see [Configuring an application when working with EMR Serverless](application-capacity.md).

## Step 2: Submit a job run to your EMR Serverless application
<a name="gs-job-run-cli"></a>

Now your EMR Serverless application is ready to run jobs.

------
#### [ Spark ]

In this step, we use a PySpark script to compute the number of occurrences of unique words across multiple text files. A public, read-only S3 bucket stores both the script and the dataset. The following request stores results under a prefix that is unique to this run and configures S3 logging in the bucket that you created.

**To run a Spark job**

1. Use the following command to copy the sample script we will run into your new bucket.

   ```bash,sh,zsh
   aws s3 cp s3://us-east-1.elasticmapreduce/emr-containers/samples/wordcount/scripts/wordcount.py s3://{{amzn-s3-demo-bucket}}/scripts/
   ```

1. Choose a unique identifier for this submission, such as a universally unique identifier (UUID). Replace `{{run-id}}` with that value throughout the following steps. Use 1–64 letters, numbers, periods, underscores, or hyphens. The request uses this value as its client token and in its output prefix.

1. Save the following request as `spark-job.json`. Keep this file so that you can repeat the same request if its response is lost.

   Replace all of the following values in the request:
   + Replace `{{application-id}}` with your application ID.
   + Replace `{{run-id}}` with the unique identifier that you chose.
   + Replace `{{job-role-arn}}` with the runtime role ARN from [Create a job runtime role](getting-started.md#gs-runtime-role).
   + Replace `{{amzn-s3-demo-bucket}}` with your bucket name.

   ```json
   {
     "applicationId": "{{application-id}}",
     "clientToken": "{{run-id}}",
     "executionRoleArn": "{{job-role-arn}}",
     "name": "wordcount-{{run-id}}",
     "jobDriver": {
       "sparkSubmit": {
         "entryPoint": "s3://{{amzn-s3-demo-bucket}}/scripts/wordcount.py",
         "entryPointArguments": ["s3://{{amzn-s3-demo-bucket}}/emr-serverless-spark/{{run-id}}/output"],
         "sparkSubmitParameters": "--conf spark.executor.cores=1 --conf spark.executor.memory=4g --conf spark.driver.cores=1 --conf spark.driver.memory=4g --conf spark.executor.instances=1"
       }
     },
     "configurationOverrides": {
       "monitoringConfiguration": {
         "s3MonitoringConfiguration": {
           "logUri": "s3://{{amzn-s3-demo-bucket}}/emr-serverless-spark/logs/"
         }
       }
     }
   }
   ```

   The sample script overwrites its output prefix. Use a new run ID and an unused output prefix each time you intentionally start a new job. Reusing a prefix can overwrite results or cause concurrent jobs to write to the same destination.

1. Submit the saved request:

   ```bash,sh,zsh
   aws emr-serverless start-job-run \
       --cli-input-json file://spark-job.json \
       --output json > spark-job-response.json
   ```

   After the command succeeds, read `jobRunId` from `spark-job-response.json`. Use it for `{{job-run-id}}` in the following steps. Keep the response with the request file.

   A successful submission means that EMR Serverless accepted the job, not that the job finished.

   If a connection failure leaves the submission result unknown, repeat the command with the unchanged request file, including the same client token. Omitting the token in a new CLI invocation can submit another job. If you already have a job run ID, check that job instead of submitting it again. Service-side job retry attempts are a separate feature. For more information, see [EMR Serverless Job resiliency](jobs-resiliency.md).

------
#### [ Hive ]

In this tutorial, we create a table, insert a few records, and run a count aggregation query. To run the Hive job, first create a file that contains all Hive queries to run as part of single job, upload the file to S3, and specify this S3 path when you start the Hive job.

**To run a Hive job**

1. Create a file called `hive-query.ql` that contains all the queries that you want to run in your Hive job.

   ```sql
   create database if not exists emrserverless;
   use emrserverless;
   create table if not exists test_table(id int);
   drop table if exists Values__Tmp__Table__1;
   insert into test_table values (1),(2),(2),(3),(3),(3);
   select id, count(id) from test_table group by id order by id desc;
   ```

1. Upload `hive-query.ql` to your S3 bucket with the following command.

   ```bash,sh,zsh
   aws s3 cp hive-query.ql s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/query/hive-query.ql
   ```

1. In the following command, substitute `{{application-id}}` with your own application ID. Substitute `{{job-role-arn}}` with the runtime role ARN you created in [Create a job runtime role](getting-started.md#gs-runtime-role). Replace all `{{amzn-s3-demo-bucket}}` strings with the Amazon S3 bucket that you created, and add `/output` and `/logs` to the path. This creates new folders in your bucket, where EMR Serverless can copy the output and log files of your application.

   ```bash,sh,zsh
   aws emr-serverless start-job-run \
       --application-id {{application-id}} \
       --execution-role-arn {{job-role-arn}} \
       --job-driver '{
           "hive": {
             "query": "s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/query/hive-query.ql",
             "parameters": "--hiveconf hive.log.explain.output=false"
           }
       }' \
       --configuration-overrides '{
         "applicationConfiguration": [{
           "classification": "hive-site",
             "properties": {
               "hive.exec.scratchdir": "s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/hive/scratch",
               "hive.metastore.warehouse.dir": "s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/hive/warehouse",
               "hive.driver.cores": "2",
               "hive.driver.memory": "4g",
               "hive.tez.container.size": "4096",
               "hive.tez.cpu.vcores": "1"
               }
           }],
           "monitoringConfiguration": {
             "s3MonitoringConfiguration": {
               "logUri": "s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/logs"
              }
           }
       }'
   ```

1. Note the job run ID returned in the output. Replace `{{job-run-id}}` with this ID in the following steps.

------

## Step 3: Review your job run's output
<a name="gs-output-cli"></a>

Wait for the job run to reach `SUCCESS` before reviewing its output. A successful `get-job-run` command only means that the status request succeeded. For the possible job run states, see [Job run states](job-states.md).

------
#### [ Spark ]

The following Bash or Zsh shell example uses the AWS CLI to check the job up to 60 times, waiting 10 seconds between checks. It stops on a failed status request, an unexpected state, `FAILED`, or `CANCELLED`.

After `SUCCESS`, the example downloads the comma-separated values (CSV) files from this run's output prefix into a new local directory and displays their first rows. Replace `{{run-id}}` with the value in your saved request:

```bash,zsh
(
    for attempt in {1..60}; do
        job_state=$(aws emr-serverless get-job-run \
            --application-id {{application-id}} \
            --job-run-id {{job-run-id}} \
            --query jobRun.state --output text) || exit 1
        case "$job_state" in
            SUCCESS)
                result_dir=$(mktemp -d "./wordcount-{{run-id}}.XXXXXX") || exit 1
                aws s3 cp \
                    "s3://{{amzn-s3-demo-bucket}}/emr-serverless-spark/{{run-id}}/output/" \
                    "$result_dir/" \
                    --recursive --exclude "*" --include "part-*.csv" || exit 1
                printf 'Downloaded results: %s\n' "$result_dir"
                head -n 10 "$result_dir/"part-*.csv
                exit $?
                ;;
            FAILED|CANCELLED)
                aws emr-serverless get-job-run \
                    --application-id {{application-id}} \
                    --job-run-id {{job-run-id}}
                exit 1
                ;;
            SUBMITTED|QUEUED|PENDING|SCHEDULED|RUNNING|CANCELLING) ;;
            *) printf 'Unexpected job state: %s\n' "$job_state" >&2; exit 1 ;;
        esac
        sleep 10
    done
    printf 'Polling limit reached. Inspect the existing job before continuing.\n' >&2
    exit 1
)
```

Each CSV row contains a word and its count, without a header row. Confirm that the downloaded `part-*.csv` files contain data. Keep the run ID, job run ID, and output prefix together so that results from an earlier job are not mistaken for this run's results.

If the example exits with an error, resolve the status, permission, or download error before treating the workflow as successful. Reaching the polling limit does not cancel the job. Check the same job run ID and its `stateDetails` and logs. You can run the status checks again.

For instructions on cancelling a job run, see [Running jobs from the AWS CLI](jobs-cli.md). Wait for a terminal state before cleaning up.

With your log destination set to `s3://{{amzn-s3-demo-bucket}}/emr-serverless-spark/logs`, you can find the logs for this specific job run under `s3://{{amzn-s3-demo-bucket}}/emr-serverless-spark/logs/applications/{{application-id}}/jobs/{{job-run-id}}`. 

The request in [Step 2: Submit a job run to your EMR Serverless application](#gs-job-run-cli) configures this log destination. For log types and paths, see [Storing logs](logging.md).

------
#### [ Hive ]

You can check for the state of your Hive job with the following command.

```bash,sh,zsh
aws emr-serverless get-job-run \
    --application-id {{application-id}} \
    --job-run-id {{job-run-id}}
```

With your log destination set to `s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/logs`, you can find the logs for this specific job run under `s3://{{amzn-s3-demo-bucket}}/emr-serverless-hive/logs/applications/{{application-id}}/jobs/{{job-run-id}}`. 

For Hive applications, EMR Serverless continuously uploads the Hive driver to the `HIVE_DRIVER` folder, and Tez tasks logs to the `TEZ_TASK` folder, of your S3 log destination. After the job run reaches the `SUCCESS` state, the output of your Hive query becomes available in the Amazon S3 location that you specified in the `monitoringConfiguration` field of `configurationOverrides`. 

------

## Step 4: Clean up
<a name="gs-cleanup-cli"></a>

When you're done working with this tutorial, consider deleting the resources that you created. We recommend that you release resources that you don't intend to use again.

### Delete your application
<a name="delete-application-cli"></a>

Clean up only the application that you created for this tutorial. First, make sure that its jobs have finished or have been cancelled. Stop any automated submissions and make sure no one else will submit jobs to it. The `stop-application` operation requires scheduled and running jobs to finish or be cancelled. Deletion requires the `CREATED` or `STOPPED` state.

Stopping and deleting the application can take a few minutes.

The following Bash or Zsh shell example uses the AWS CLI to check the application up to 60 times, with 10 seconds between checks. It requests a stop when the application is `STARTED`, waits until deletion is allowed, and deletes the application. It verifies deletion by checking for `TERMINATED` or `ResourceNotFoundException`. Other errors stop the example.

```bash,zsh
(
    error_file=$(mktemp) || exit 1
    trap 'rm -f -- "$error_file"' EXIT
    stop_requested=false
    delete_requested=false
    for attempt in {1..60}; do
        if application_state=$(aws emr-serverless get-application \
            --application-id {{application-id}} \
            --query application.state --output text 2>"$error_file"); then
            cat "$error_file" >&2
        else
            error_text=$(cat "$error_file")
            case "$error_text" in
                *"(ResourceNotFoundException)"*)
                    printf 'Application is deleted.\n'
                    exit 0
                    ;;
                *) printf '%s\n' "$error_text" >&2; exit 1 ;;
            esac
        fi
        case "$application_state" in
            CREATED|STOPPED)
                if [ "$delete_requested" = false ]; then
                    aws emr-serverless delete-application \
                        --application-id {{application-id}} || exit 1
                    delete_requested=true
                fi
                ;;
            STARTED)
                if [ "$stop_requested" = false ]; then
                    aws emr-serverless stop-application \
                        --application-id {{application-id}} || exit 1
                    stop_requested=true
                fi
                ;;
            CREATING|STARTING|STOPPING) ;;
            TERMINATED) printf 'Application is deleted.\n'; exit 0 ;;
            *) printf 'Unexpected application state: %s\n' "$application_state" >&2; exit 1 ;;
        esac
        sleep 10
    done
    printf 'Cleanup polling limit reached. Check the application before continuing.\n' >&2
    exit 1
)
```

If a stop or delete request fails, or the polling limit is reached, inspect the application with `get-application` before trying again. A timeout does not prove that the request failed or that the application was deleted. Keep the application ID until you verify deletion.

### Delete your S3 log bucket
<a name="delete-s3-bucket-cli"></a>

To delete your S3 logging and output bucket, use the following command. Replace `{{amzn-s3-demo-bucket}}` with the actual name of the S3 bucket created in [Prepare storage for EMR Serverless](getting-started.md#gs-prepare-storage). Preserve any results or logs that you need before deleting the bucket. Continue only after the tutorial application is deleted, and do not delete a bucket used by other workloads.

```bash,sh,zsh
aws s3 rm s3://{{amzn-s3-demo-bucket}} --recursive
aws s3api delete-bucket --bucket {{amzn-s3-demo-bucket}}
```

### Delete your job runtime role
<a name="delete-runtime-role-cli"></a>

After deleting the tutorial application, delete the runtime role and policy only if you created them for this tutorial and no other workload uses them. Detach the policy from the role, then delete the role and policy.

```bash,sh,zsh
aws iam detach-role-policy \
    --role-name EMRServerlessS3RuntimeRole \
    --policy-arn {{policy-arn}}
```

To delete the role, use the following command.

```bash,sh,zsh
aws iam delete-role \
    --role-name EMRServerlessS3RuntimeRole
```

To delete the policy that was attached to the role, use the following command.

```bash,sh,zsh
aws iam delete-policy \
    --policy-arn {{policy-arn}}
```

For more examples of running Spark and Hive jobs, see [Using Spark configurations when you run EMR Serverless jobs](jobs-spark.md) and [Using Hive configurations when you run EMR Serverless jobs](jobs-hive.md).