

# Attaching inputs to the channel

Before you started to create the MediaLive channel, you should have [created all of inputs](medialive-inputs.md) for all the content sources for the channel. 

You must now attach the inputs to the channel. You can attach multiple inputs to the channel. For detailed information about setting up a channel with more than one input, see [Setting up for input switching](scheduled-input-switching.md). There are [specific rules](eml-limitations-and-rules.md#limits-inputs) about the number and type (push versus pull, for example) of inputs that you can attach to one channel.

**To attach one MediaLive input**

1. On the **Create channel** page, for **Input attachments**, choose **Add**. The **Attach input** section appears.

1. In **Input**, choose an existing input. As soon as you choose the input, information about the input appears. To review this information, see the following sections:
   + [CDI VPC push channel input](input-cdi.md)
   + [Elemental Link push channel input](input-elink.md)
   + [HLS pull channel input](input-hls-pull.md)
   + [MediaConnect push channel input](input-mediaconnect-push.md)
   + [MediaConnect Router channel input](input-mediaconnect-router.md)
   + [MP4 pull channel input](input-mp4-pull.md)
   + [Multicast channel input](input-multicast.md)
   + [RTMP push channel input](input-rtmp-push.md)
   +  [RTMP pull channel input](input-rtmp-pull.md) 
   + [RTP push channel input](input-rtp-push.md)
   + [SMPTE 2110 channel input](input-s2110-pull.md) 
   + [SRT caller channel input](input-srt-pull.md) 
   + [SRT listener channel input](input-srt-push.md) 

1. Complete the **Logical interface names** fields. These fields appear only if you set up the channel to [run in a MediaLive Anywhere cluster](creating-a-channel-step1.md) and the input is a SMPTE 2110 input or a multicast input. 
   + You must specify the logical interface for the incoming content for the input.
   + If the input is a multicast input that has a secondary source, you must specify two different logical interfaces: the **Primary interface** for the multicast URL and the **Secondary interface** for the secondary URL. For more information, see [Multicast channel input](input-multicast.md).
   + If the input is a SMPTE 2110 input and the channel implements SMPTE 2022-7 seamless protection switching, you must also specify the logical interface for that content. Slide the selector beside **Use 2022-7 **to enable the feature. Then select the logical interface to use.

   If you were involved in [designing the MediaLive Anywhere clusters](emla-deploy-design-cluster.md) in your organization, you should know which logical interface or interfaces to select. If you weren't involved in this design, you must obtain this information from the video engineer who was involved. 

1. Enter a name for the attachment. The default name is the name of the input itself.

1. Choose **Confirm**. The **Input attachment** section closes, and the **General input settings** section appears.

1. For information about completing the fields in the **General input settings** section, go to the [next step](creating-a-channel-step2a.md).