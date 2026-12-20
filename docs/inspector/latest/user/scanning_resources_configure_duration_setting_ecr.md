

# Configuring the Amazon ECR re-scan duration

 The Amazon ECR re-scan duration setting determines how long Amazon Inspector continuously monitors container images in repositories. You configure the re-scan duration for the image last-in-use date, last pull date, and push date. As a best practice, configure the re-scan duration to best suit your environment. 

 If you build images often, choose a shorter scan duration. For images used over long periods of time, choose a longer scan duration. The default scan duration for new accounts, including new accounts added to an organization, is 7 days. 

 Amazon Inspector continues to monitor and re-scan an image as long as it was last in use on a cluster or pushed within 7 days (by default). If an image hasn't been pushed or used on a running container within the configured push and last-in-use dates, Amazon Inspector stops monitoring it. There is an option to change the setting to monitor images by last pull date instead of the last-in-use date, if required. When Amazon Inspector stops monitoring an image, it sets the image scan status code to inactive and reason code to expired. Amazon Inspector then schedules all associated image findings to be closed. 

 If you increase the push date duration, Amazon Inspector applies the change to all actively scanned images in repositories configured for continual scanning. However, inactive images remain inactive, even if you push them within the new duration. 

 When you configure the re-scan duration from a delegated administrator account, Amazon Inspector applies the setting to all member accounts in the organization. If the delegated administrator account does not enable Amazon ECR scanning, it cannot view clusters for an API image. 

 For multi-architecture images, Amazon Inspector identifies the architecture-specific image that a running Amazon ECS task or Amazon EKS pod uses and records the last-in-use date for that image. If a multi-architecture image includes multiple images with the same operating system and architecture that differ only by operating system version or CPU variant, Amazon Inspector can't identify the running image. For these images, configure scanning based on image pull or push events. 

**Note**  
 As of October 15, 2026, the default re-scan duration when you activate Amazon ECR scanning is 7 days. Accounts that already have Amazon ECR scanning activated keep their current re-scan duration settings. 

**Image re-scan duration**  
 The image re-scan duration determines how long Amazon Inspector monitors images. The image re-scan duration includes two modes: **Last in use date** (default) or **Last pull date**. Choose **Last in use date** (default) if you want to use the last-in-use date from your Amazon ECS/Amazon EKS cluster activity. Choose **Last pull date** if you want to use the last pull date from your Amazon ECR images to re-scan images. The following options are available as re-scan durations: 
+  3 days 
+  7 days (default) 
+  14 days 
+  30 days 
+  60 days 
+  90 days 
+  180 days 

**Image push date duration**  
 The image push date duration determines how long Amazon Inspector will continuously monitor images after being pushed to repositories. The following options are available as re-scan durations: 
+  3 days 
+  7 days (default) 
+  14 days 
+  30 days 
+  60 days 
+  90 days 
+  180 days 
+  Lifetime 

**To configure the Amazon ECR re-scan duration**

1.  Sign in using your credentials, and then open the Amazon Inspector console at [https://console.aws.amazon.com/inspector/v2/home](https://console.aws.amazon.com/inspector/v2/home). 

1.  Select the AWS Region where you want to configure the Amazon ECR re-scan duration. 

1.  From the navigation pane, choose **General settings**, and then choose **ECR scanning settings**. 

1.  Under **ECR re-scan duration**, choose the image re-scan mode, and then choose the corresponding duration. 

1.  Under **Image push date**, choose the image push date. 

1.  Choose **Save**. 

## Understanding ECR container image states
<a name="ecr-image-states"></a>

 Inspector only scans `ACTIVE` images in ECR container images. ECR container images in an `ARCHIVED` status are not scanned. To learn more about scanning behaviors, see [Scan behaviors for Amazon ECR scanning](scanning-ecr.md#ecr-scan-behavior). 

 When an ECR container image's image status in ECR transitions to `ACTIVE`, Inspector uses the `lastActivatedAt` field to monitor re-scan duration. 