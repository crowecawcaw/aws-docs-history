

# Search training plan offerings

After you choose **Training Plans** in the left pane of the SageMaker AI console, and then **Create training plan**, a **Find training plan** form opens up. This form allows you to specify your requirements and search for suitable training plan offerings.

Follow these steps to complete the form:

1. Identify your **Target**: Training plans are specific to their target resource. Specify whether you want to use a plan to run SageMaker training jobs or SageMaker HyperPod clusters.

1. For **Compute type**, you can choose between **Instance** or **UltraServer**. UltraServers are connect multiple Amazon EC2 instances using a low-latency, high-bandwidth accelerator interconnect. For more information, see [Amazon EC2 UltraServers](https://aws.amazon.com/ec2/ultraservers/). To learn about how you can use UltraServers with SageMaker AI, see [UltraServers in SageMaker AI](reserve-capacity-with-training-plans.md#training-plans-ultraservers).

1. Choose your preferred **Instance type** and **Instance count**: For available instance types in a given AWS Region, duration, and quantity options, see [Supported instance types, AWS Regions, and pricing](reserve-capacity-with-training-plans.md#training-plans-supported-instances-and-regions).

1. Define your time parameters: Choose your desired start and end dates, and specify the plan duration within this window.

1. Choose **Find training plans**.

![SageMaker AI console showing the Search training plan offerings page. The interface displays options to select the target resource for the plan (Training job or HyperPod cluster), specify instance type and count, set start and end dates, and input duration. A Find training plans button is visible at the bottom of the form.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-plans/tp-search-training-plan-offerings.png)


SageMaker training plans search for offerings that match your capacity requirements. When matches are found within your specified time frame, they appear at the bottom of the page. Each training plan offering includes the following details:
+ Total plan duration
+ Start and end dates
+ Total upfront price: 

  Hover over the price to view the detailed breakdown of instance hourly rate, instance count, and total hours
+ Total number of plan segments
+ Eligible resources that can use the plan

Clicking the segment detail link opens a modal view with segment-specific details:
+ Duration
+ Start and end dates
+ Availability zone

![SageMaker AI console showing the Search training plan offerings page with input fields for plan requirements, including the target resource type, and the Available plans section displaying a found plan with its start date, duration, end date, total price, segment details, and eligible resources.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/training-plans/tp-available-offerings.png)


If no suitable plans are found or the available plans don't meet your needs, adjust your search criteria by modifying the parameters in the **Training plans requirements** form. Once you find a suitable offering, select it and choose **Next** to continue to the plan reservation page. On this page, you can name your plan, and then review and confirm your selection before finalizing your reservation.

**Note**  
Plans marked `Immediately available` will start within 30 minutes, provided payment is completed no less than 5 minutes before the scheduled start time.