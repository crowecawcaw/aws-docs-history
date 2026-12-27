

# Quotas

The following quotas apply to multi-turn reinforcement learning jobs. These quotas are adjustable. To request an increase, open the [Service Quotas console](https://console.aws.amazon.com/servicequotas/home/services/sagemaker/quotas). For more information, see [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html).


| Quota | Default value | Adjustable | 
| --- | --- | --- | 
| Maximum number of concurrent multi-turn reinforcement fine tuning jobs | 1 | Yes | 
| Maximum number of concurrent multi-turn reinforcement evaluation jobs | 1 | Yes | 

**Note**  
Some accounts have a default quota of 0 for multi-turn reinforcement learning jobs. If your account does, request a quota increase in the [Service Quotas console](https://console.aws.amazon.com/servicequotas/home/services/sagemaker/quotas).

API throttling limits for `CreateJob`, `DescribeJob`, and other management APIs are not adjustable. For the full list of Amazon SageMaker AI quotas, see [Amazon SageMaker AI endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sagemaker.html#limits_sagemaker) in the *AWS General Reference*.