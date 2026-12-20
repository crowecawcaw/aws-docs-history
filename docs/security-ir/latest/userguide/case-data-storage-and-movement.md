

# Case data storage and movement

 Case data remains in the AWS Region where you open the security incident case. When you create a case in a specific Region, all logs, metadata, and case information collected for that investigation are stored in that Region. Except as described in this section, this data doesn't move to other Regions. 

**Important**  
 Attachments that you upload to an AWS supported case are automatically scanned for malware. To perform the scan, an attachment might be temporarily processed in an AWS Region other than the Region where your case is stored. The temporary copy is deleted after the scan is complete, and the scan result is stored with your case in your case Region. Organizations with strict data residency requirements should evaluate whether this temporary cross-Region processing is compatible with their compliance obligations. 

 For standard AWS Regions (Regions available by default), case data stays in the Region where the case was created throughout the investigation lifecycle. Case data is retained for the life of the membership, and then deleted three years after the membership is cancelled or terminated. If the AWS account itself is closed, case data is deleted one week after account closure. 

 For AWS opt-in Regions (such as Middle East (Bahrain), Africa (Cape Town), or Asia Pacific (Hong Kong)), case data also remains in the Region where the case was created. However, if you enable Security Incident Response in an opt-in Region, all case data from that Region automatically replicates to the US East (N. Virginia) Region (us-east-1) for centralized case management and analysis. 

**Important**  
 If you operate in opt-in Regions, your case data automatically flows to us-east-1. Organizations with strict data residency requirements must evaluate whether this cross-Region replication is compatible with their compliance obligations. Data never flows between different opt-in Regions, and data from non-opt-in Regions never replicates to opt-in Regions. 