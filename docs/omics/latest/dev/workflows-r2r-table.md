

# Available Ready2Run workflows in HealthOmics

The following table lists the Ready2Run workflows that are available in HealthOmics. 

You can log in to the [HealthOmics console](https://console.aws.amazon.com/omics/home#/ready2run) to view detailed information about these workflows, including input parameters and workflow diagrams. For pricing information about Ready2Run workflows, see [HealthOmics Pricing](https://aws.amazon.com/healthomics/pricing/).

**Note**  
Each Ready2Run workflow has a maximum input file size. These maximum file sizes aren't adjustable.


| Workflow name | Publisher | Subscription required? | Maximum input file size (GiB) | Estimated run time (HH:MM) | 
| --- | --- | --- | --- | --- | 
| Bases2Fastq for 2x150  | Element Biosciences | No | 1000 | 1:45 | 
| Bases2Fastq for 2x300  | Element Biosciences | No | 1000 | 1:30 | 
| Bases2Fastq for 2x75  | Element Biosciences | No | 500 | 0:45 | 
| Sentieon Germline BAM WES for up to 300x  | Sentieon, Inc. | Yes | 9 | 1:00 | 
| Sentieon Germline BAM WGS for up to 32x  | Sentieon, Inc. | Yes | 18 | 1:30 | 
| Sentieon Germline FASTQ WES for up to 100x  | Sentieon, Inc. | Yes | 5 | 0:45 | 
| Sentieon Germline FASTQ WES for up to 300x  | Sentieon, Inc. | Yes | 26 | 2:00 | 
| Sentieon Germline FASTQ WGS for up to 32x  | Sentieon, Inc. | Yes | 51 | 3:30 | 
| Sentieon LongRead for ONT  | Sentieon, Inc. | Yes | 25 | 1:30 | 
| Sentieon LongRead for PacBio HiFi  | Sentieon, Inc. | Yes | 58 | 4:00 | 
| Sentieon Somatic WES  | Sentieon, Inc. | Yes | 50 | 2:30 | 
| Sentieon Somatic WGS  | Sentieon, Inc. | Yes | 113 | 4:30 | 

When you use a Ready2Run workflow, your workflow is preconfigured and can't be edited. In contrast to private workflows, Ready2Run workflows don't support the following:
+ Increasing the maximum input file size
+ Changing the compute resources or run storage 
+ Changing the workflow definition or containers
+ Adding runs to a run group
+ Sharing the workflow

If the publisher has shared the Ready2Run workflow on GitHub, you can make your own private workflow based on the Ready2Run workflow. The following table shows where to find the workflows for each publisher.


| Publisher | Workflows on GitHub | 
| --- | --- | 
| Element Biosciences | For information, contact Element Biosciences | 
| Sentieon | [Sentieon workflows](https://github.com/Sentieon/sentieon-amazon-omics) | 