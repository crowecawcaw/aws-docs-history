

# AWS Entity Resolution in AWS Clean Rooms

With AWS Entity Resolution in AWS Clean Rooms, you can translate data from a source to a target, populate an ID mapping table with the translated data, and query the data.

To work with AWS Entity Resolution in AWS Clean Rooms, complete the following steps:

1. Create a collaboration in AWS Clean Rooms and add the AWS accounts you want to invite. You can also join a collaboration you're invited to by creating a membership.

1. Perform ID mapping on two data tables. To do this, associate an existing ID namespace source or create a new one in AWS Entity Resolution.

1. The other member of the collaboration associates an existing ID namespace target or creates a new ID namespace target.

1. Create and populate an ID mapping table from the two associated ID namespaces.

1. The member who can query runs a query across the two data tables by joining on the ID mapping table.

The following diagram summarizes how to work with AWS Entity Resolution in AWS Clean Rooms.

![How to work with AWS Entity Resolution data in AWS Clean Rooms.](https://docs.aws.amazon.com/clean-rooms/latest/userguide/images/how-it-works-identity-data.png)


**Note**  
The currently supported transcoding service provider is LiveRamp, which is available in the following AWS Regions: US East (N. Virginia), US East (Ohio), and US West (Oregon).

**Topics**
+ [ID namespaces in AWS Clean Rooms](working-with-id-namespaces.md)
+ [ID mapping tables in AWS Clean Rooms](working-with-id-mapping-tables.md)