

# Editing, archiving, and deleting feeds using the console

To manage an existing feed, open the Elemental Inference console at [https://console.aws.amazon.com/elemental-inference/](https://console.aws.amazon.com/elemental-inference/). In the Region selector, choose the AWS Region where the feed is. In the navigation pane, choose **Feeds**, and then select the feed to open its details page.

On the feed details page, take one of the following actions.
+ To edit a feed – Choose **Actions**, **Edit**. The **Edit feed** page opens with the same sections as the create-feed page, except tags and log deliveries. To change tags, use the **Tags** tab on the feed details page. To set up or change log deliveries, see [Enabling logs](vended-logs-enabling.md). On the **Edit feed** page, each output can also be enabled or disabled, or removed with **Remove**. When you disable an output, the page hides that output's settings, and the outputs that follow it move up. Make your changes, check that each change is under the correct output name, and then choose **Save**. The **Feed outputs** tab is read-only. To change a feed's outputs, edit the feed.

  If you add a feature (an output), make sure that the feed stays within the Enabled outputs per feed quota. Check the applied quota value in the AWS Region where the feed is. For information about viewing quotas, see [Quotas for AWS Elemental Inference](quotas.md).

  An output that was created by an association, for example by an MediaLive channel, is managed by the associated resource. Editing it might affect the associated service.
+ To archive a feed – Choose **Actions**, **Archive**, and then confirm. Archiving removes the feed's association. Archived feeds can no longer be edited or handle traffic, but you can still change their tags on the **Tags** tab and delete them. You can archive only active feeds that have an association.
+ To delete a feed – Choose **Actions**, **Delete**, and then confirm. This permanently deletes the feed. You can't undo this action.

You can also archive or delete feeds directly from the **Feeds** list. Select one or more feeds, and then choose **Actions**.

**Note**  
Archived and deleted feeds can't be edited, but you can still change the tags of an archived feed.