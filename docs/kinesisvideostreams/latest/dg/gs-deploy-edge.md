

# Deploy the Amazon Kinesis Video Streams Edge Agent AWS IoT Greengrass component on the device

Do the following to deploy the Amazon Kinesis Video Streams Edge Agent AWS IoT Greengrass component on the device:

**Deploy the component**

1. Download the `tar` file using the provided link.

   If you completed the Amazon Kinesis Video Streams Edge Agent interest form, check your email for the download link. If you haven't completed the form, complete it [here](https://pages.awscloud.com/GLOBAL-launch-DL-KVS-Edge-2023-learn.html).

1. Verify the checksum.

1. Extract the binaries and jar in your device.

   Type: `tar -xvf kvs-edge-agent.tar.gz`.

   After extraction, your folder structure will look like the following:

   ```bash
   kvs-edge-agent/LICENSE
   kvs-edge-agent/THIRD-PARTY-LICENSES
   kvs-edge-agent/pom.xml
   kvs-edge-agent/KvsEdgeComponent
   kvs-edge-agent/KvsEdgeComponent/recipes
   kvs-edge-agent/KvsEdgeComponent/recipes/recipe.yaml
   kvs-edge-agent/KvsEdgeComponent/artifacts
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/edge_log_config                   
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/kvs-edge-agent.jar
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/libgstkvssink.so
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/libIngestorPipelineJNI.so
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/lib
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/lib/libcproducer.so
   kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/lib/libKinesisVideoProducer.so
   ```
**Note**  
The release folder name should be set up in a way that reflects the latest binary release number. For example, a 1.0.0 release will have the folder name set as 1.0.0. 

1. Build the dependencies jar. 
**Note**  
The jar included with the kvs-edge-agent.tar.gz does not have the dependencies. Use the following steps to build those libraries.

   Navigate to the `kvs-edge-agent` folder that contains `pom.xml`. 

   Type `mvn clean package`.

   This will generate a jar file containing the dependencies the Amazon Kinesis Video Streams Edge Agent requires at `kvs-edge-agent/target/libs.jar`.

1. Place the libs.jar into the folder that contains the component’s artifacts.

   Type `mv ./target/libs.jar ./KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/`.

1. **Optional.** Configure properties. The Amazon Kinesis Video Streams Edge Agent accepts the following environment variables in AWS IoT Greengrass mode:


<table>
<thead>
  <tr><th>Environment Variable Name</th><th>Required</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><code>AWS_REGION</code></td><td>Yes</td><td>The Region that is used.<br /><b>Example:</b> us-west-2<br />AWS IoT Greengrass Core software automatically sets this value for you. For more information, see the <a href="https://docs.aws.amazon.com/greengrass/v2/developerguide/component-environment-variables.html">Component environment variable reference</a> topic in the AWS IoT Greengrass Version 2 Developer Guide.</td></tr>
  <tr><td><code>GST_PLUGIN_PATH</code></td><td>Yes</td><td>File path pointing to the folder containing the <code>gstkvssink</code> and <code>IngestorPipelineJNI</code> platform-dependent libraries. This lets GStreamer load these plugins. For more information, see <a href="examples-gstreamer-plugin.md#examples-gstreamer-plugin-download">Download, build, and configure the GStreamer element</a>.<br /><b>Example:</b> <code>/download-location/kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/EdgeAgentVersion/</code></td></tr>
  <tr><td><code>LD_LIBRARY_PATH</code></td><td>Yes</td><td>File path pointing to the directory containing the <code>cproducer</code> and <code>KinesisVideoProducer</code> platform-dependent libraries.<br /><b>Example:</b> <code>/download-location/kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/EdgeAgentVersion/lib/</code></td></tr>
  <tr><td><code>AWS_KVS_EDGE_CLOUDWATCH_ENABLED</code></td><td>No</td><td>Determines if the Amazon Kinesis Video Streams Edge Agent will post job health metrics onto Amazon CloudWatch. <br />Accepted values: <code>TRUE</code>/<code>FALSE</code> (case insensitive). Defaults to <code>FALSE</code> if not provided.<br /><b>Example:</b> FALSE</td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_LEVEL</code></td><td>No</td><td>The level of logging the Amazon Kinesis Video Streams Edge Agent outputs.<br /><b>Accepted values: </b><ul><li> OFF </li><li> ALL </li><li> FATAL </li><li> ERROR </li><li> WARN </li><li> INFO, default, if not provided </li><li> DEBUG </li><li> TRACE </li></ul><br /><b>Example:</b> <code>INFO</code></td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_MAX_FILE_SIZE</code></td><td>No</td><td>Once the log file reaches this size, a rollover will occur.<ul><li> <b>Min:</b> 1 </li><li> <b>Max:</b> 100 </li><li> <b>Default:</b> 20, if not provided </li><li> <b>Units:</b> Megabytes (MB) </li></ul><br /><b>Example:</b> 5</td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_OUTPUT_DIRECTORY</code></td><td>No</td><td>The file path pointing to the directory where the Amazon Kinesis Video Streams Edge Agent logs are output. Defaults to <code>./log</code> if not provided.<br /><b>Example:</b> <code>/file/path/</code></td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_ROLLOVER_COUNT</code></td><td>No</td><td>The number of rolled-over logs to keep before deleting.<ul><li> <b>Min:</b> 1 </li><li> <b>Max:</b> 100 </li><li> <b>Default:</b> 10, if not provided </li></ul><br /><b>Example:</b> 20</td></tr>
  <tr><td><code>AWS_KVS_EDGE_RECORDING_DIRECTORY</code></td><td>No</td><td>File path pointing to the directory recorded media will be written to. Defaults to the current directory if not provided.<br /><b>Example:</b> <code>/file/path/</code></td></tr>
  <tr><td><code>GREENGRASS_ROOT_DIRECTORY</code></td><td>No</td><td>The file path to the AWS IoT Greengrass root directory.<br />This defaults to <code>/greengrass/v2/</code> if not provided.<br /><b>Example:</b> <code>/file/path/</code></td></tr>
  <tr><td><code>GST_DEBUG</code></td><td>No</td><td>Specifies the level of GStreamer logs to output. For more information, see the <a href="https://gstreamer.freedesktop.org/documentation/gstreamer/running.html?gi-language=c">GStreamer documentation</a>.<br /><b>Example:</b> 0</td></tr>
  <tr><td><code>GST_DEBUG_FILE</code></td><td>No</td><td>Specifies the output file of the GStreamer debug logs. If unset, debug logs get output to standard error. For more information, see the <a href="https://gstreamer.freedesktop.org/documentation/gstreamer/running.html?gi-language=c">GStreamer documentation</a>.<br /><b>Example:</b> <code>/tmp/gstreamer-logging.log</code></td></tr>
</tbody>
</table>


   Open `kvs-edge-agent/KvsEdgeComponent/recipes/recipe.yaml` and modify the run script to add any of the preceding environment variables.
**Important**  
Make sure that the modified run script doesn't contain any **tab** characters. The AWS IoT Greengrass core software won't be able to read the recipe.

1. Deploy the Amazon Kinesis Video Streams Edge Agent AWS IoT Greengrass component. 

   Type:

   ```bash
   sudo /greengrass/v2/bin/greengrass-cli deployment create \
     --recipeDir <download location>/kvs-edge-agent/KvsEdgeComponent/recipes/ \
     --artifactDir <download location>/kvs-edge-agent/KvsEdgeComponent/artifacts/ \
     --merge "aws.kinesisvideo.KvsEdgeComponent={{EdgeAgentVersion}}"
   ```

   For additional information, see the following sections in the *AWS IoT Greengrass Version 2 Developer Guide*:
   + [AWS IoT Greengrass CLI commands](https://docs.aws.amazon.com/greengrass/v2/developerguide/gg-cli-reference.html)
   + [Deploy AWS IoT Greengrass components to devices](https://docs.aws.amazon.com/greengrass/v2/developerguide/manage-deployments.html)

1. Send configurations to the application using the AWS CLI.

   1. Create a new file, `{{example-edge-configuration}}.json`. 

      Paste the following code into the file. This is a sample configuration that records daily from 9:00:00 AM to 4:59:59 PM (according to the system time on your AWS IoT device). It also uploads the recorded media daily from 7:00:00 PM to 9:59:59 PM.

      For more information, see [StartEdgeConfigurationUpdate](https://docs.aws.amazon.com/kinesisvideostreams/latest/APIReference/API_StartEdgeConfigurationUpdate.html).

      ```json
      {
          "StreamARN": "arn:aws:kinesisvideo:{{your-region}}:{{your-account-id}}:stream/{{your-stream}}/{{0123456789012}}",
          "EdgeConfig": {
              "HubDeviceArn": "arn:aws:iot:{{your-region}}:{{your-account-id}}:thing/{{kvs-edge-agent-demo}}",
              "RecorderConfig": {
                  "MediaSourceConfig": {
                      "MediaUriSecretArn": "arn:aws:secretsmanager:{{your-region}}:{{your-account-id}}:secret:{{your-secret}}-{{dRbHJQ}}",
                      "MediaUriType": "RTSP_URI"
                  },
                  "ScheduleConfig": {
                      "ScheduleExpression": "0 0 9,10,11,12,13,14,15,16 ? * * *",
                      "DurationInSeconds": 3599
                  }
              },
              "UploaderConfig": {
                  "ScheduleConfig": {
                      "ScheduleExpression": "0 0 19,20,21 ? * * *",
                      "DurationInSeconds": 3599
                  }
              },
              "DeletionConfig": {
                  "EdgeRetentionInHours": 15,
                  "LocalSizeConfig": {
                    "MaxLocalMediaSizeInMB": 2800,
                    "StrategyOnFullSize": "DELETE_OLDEST_MEDIA"
                  },
                  "DeleteAfterUpload": true
              }
          }
      }
      ```

   1. Type the following in the AWS CLI to send the file to the Amazon Kinesis Video Streams Edge Agent:

      ```bash
      aws kinesisvideo start-edge-configuration-update --cli-input-json "file://{{example-edge-configuration}}.json"
      ```

1. Repeat the previous step for each stream for the Amazon Kinesis Video Streams Edge Agent.