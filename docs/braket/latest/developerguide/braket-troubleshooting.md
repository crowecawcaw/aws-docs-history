

# Troubleshooting Amazon Braket

Use the troubleshooting information and solutions in this section to help resolve issues with Amazon Braket.

**Topics**
+ [AccessDeniedException](#braket-troubleshooting-access-denied)
+ [An error occurred (ValidationException) when calling the CreateQuantumTask operation](#braket-troubleshooting-create-fail)
+ [An SDK feature does not work](#braket-troubleshooting-sdk)
+ [Hybrid job fails due to ServiceQuotaExceededException](#braket-jobs-quota-troubleshoot)
+ [Components stopped working in notebook instance](#braket-troubleshooting-notebook-issue)
+ [Troubleshooting Python 3.12 Upgrade](braket-troubleshooting-python312.md)
+ [Troubleshooting OpenQASM](braket-troubleshooting-openqasm.md)

## AccessDeniedException
<a name="braket-troubleshooting-access-denied"></a>

If you receive an **AccessDeniedException** when enabling or using Braket, you are likely attempting to enable or use Braket in a region where your restricted role does not have access.

In such cases, contact your internal AWS administrator to understand which of the following conditions apply:
+ If there are role restrictions preventing access to a region.
+ If the role you are attempting to use is permitted to use Braket.

If your role does not have access to a given region when using Braket, then you will be unable to use devices in that particular region.

## An error occurred (ValidationException) when calling the CreateQuantumTask operation
<a name="braket-troubleshooting-create-fail"></a>

If you receive an error similar to: `An error occurred (ValidationException) when calling the CreateQuantumTask operation: Caller doesn't have access to amazon-braket-…​` Check that you are referring to an existing s3\_folder. Braket does not auto create new Amazon S3 buckets and prefixes for you.

If you are accessing the API directly and receiving an error similar to: `Failed to create quantum task: Caller doesn't have access to s3://MY_BUCKET` Check that you are not including `s3://` in the Amazon S3 bucket path.

## An SDK feature does not work
<a name="braket-troubleshooting-sdk"></a>

Your Python version must be 3.10 or above. For Amazon Braket Hybrid Jobs, we recommend Python 3.12.

Verify your SDK and schemas are up-to-date. To update the SDK from the notebook or your python editor, run the following command:

```python
pip install amazon-braket-sdk --upgrade --upgrade-strategy eager
```

To update the schemas, run the following command:

```python
pip install amazon-braket-schemas --upgrade
```

If you are accessing Amazon Braket from your own client, verify your [AWS Region](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html#braket-regions) is set to a region supported by Amazon Braket.

## Hybrid job fails due to ServiceQuotaExceededException
<a name="braket-jobs-quota-troubleshoot"></a>

A hybrid job can fail to be created with a `ServiceQuotaExceededException` if your account exceeds the quota for the number of concurrent hybrid jobs or for hybrid job instances in the current Region. For more information on the service quotas, see the [Quotas](braket-quotas.md) topic.

**To avoid running into these errors:**

1. Check the hybrid jobs that are running in your account, and wait for them to complete or cancel the ones you no longer need.

1. Request a quota increase for the number of concurrent hybrid jobs or for the hybrid job instance type from the [Service Quotas](https://console.aws.amazon.com/servicequotas/home/) console.

1. Handle `ServiceQuotaExceededException` exceptions in your code and retry.

## Components stopped working in notebook instance
<a name="braket-troubleshooting-notebook-issue"></a>

If some components of your notebook stop working, try the following:

1. Download any notebooks you created or modified to a local drive.

1. Stop your notebook instance.

1. Delete your notebook instance.

1. Create new notebook instance with a different name.

1. Upload the notebooks to the new instance.