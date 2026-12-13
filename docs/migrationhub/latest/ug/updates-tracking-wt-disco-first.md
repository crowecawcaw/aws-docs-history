

AWS Migration Hub and AWS Application Discovery Service retire on March 31, 2027. To keep your migrations moving forward, move to AWS Transform. With AWS Transform, you can accelerate and simplify transforming infrastructure, applications, and code by using AI agents. For more information about AWS Transform, see [AWS Transform](https://aws.amazon.com/transform) on the AWS website.

# Tracking when you use AWS Application Migration Service to perform discovery first and then migrate

If you started performing discovery using AWS discovery tools, the servers list will likely be populated before you start migrating. Migration Hub attempts to automatically map updates from migration tools to servers in the servers list. If it cannot find a match in the discovered servers list, then Migration Hub will add a server corresponding to the migration update to the servers list and automatically map the update to the server.

Sometimes, when using AWS discovery tools, the automatic mapping of migration updates to servers can be incorrect. You can see updates and their mappings on the **Updates** page and can correct the mapping by choosing **Edit**.

See Step 2.a in *To determine if a migration update must be manually mapped to a discovered server* procedures below. If you have to frequently correct mappings after performing discovery, contact [AWS Support](https://aws.amazon.com/contact-us/).

**To determine if a migration update must be manually mapped to a discovered server**

1. In the navigation pane, under **Migrate**, select **Updates**.

1. Verify if the **Mapped servers** column is populated for every row of migration updates.

   1. If the **Mapped servers** column is populated for every row of migration updates, this means auto-mapping was supported by the migration tool and manual mapping is not required. To edit the server mapping, select the server, and then choose **Edit server mapping**.

   1. If one or more rows of the **Mapped servers** columns is *not* populated, this is an indication that manual mapping is required. Proceed to the next set of procedures.