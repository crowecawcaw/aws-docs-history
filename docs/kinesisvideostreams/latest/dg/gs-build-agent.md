

# Build the Amazon Kinesis Video Streams Edge Agent

**Build the Amazon Kinesis Video Streams Edge Agent**

1. Download the `tar` file using the link that was provided to you.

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
The jar included with the `kvs-edge-agent.tar.gz` does not have the dependencies. Use the following steps to build those libraries.

   Navigate to the `kvs-edge-agent` folder that contains `pom.xml`. 

   Type `mvn clean package`.

   This generates a jar file containing the dependencies the Amazon Kinesis Video Streams Edge Agent requires at `kvs-edge-agent/target/libs.jar`.

1. Place the `libs.jar` into the folder that contains the component's artifacts.

   Type `mv ./target/libs.jar ./KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}/`.

1. Set environment variables using the values from previous steps. The following table provides descriptions for the variables.


<table>
<thead>
  <tr><th>Environment Variable Name</th><th>Required</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><code>AWS_REGION</code></td><td>Yes</td><td>The Region that is used.<br /><b>Example:</b> us-west-2</td></tr>
  <tr><td><code>AWS_IOT_CA_CERT</code></td><td>Yes</td><td>File path to the CA certificate used to establish trust with the backend service through TLS.<br /><b>Example:</b> <code>/file/path/to/AmazonRootCA1.pem</code></td></tr>
  <tr><td><code>AWS_IOT_CORE_CERT</code></td><td>Yes</td><td>File path to the X.509 certificate.<br /><b>Example:</b> <code>/file/path/to/certificateID-certificate.pem.crt</code></td></tr>
  <tr><td><code>AWS_IOT_CORE_CREDENTIAL_ENDPOINT</code></td><td>Yes</td><td>The <a href="https://docs.aws.amazon.com/iot/latest/developerguide/authorizing-direct-aws.html">AWS IoT Core credential endpoint provider</a> endpoint for your AWS account.<br /><b>Example:</b> <code>credential-account-specific-prefix.credentials.iot.aws-region.amazonaws.com</code></td></tr>
  <tr><td><code>AWS_IOT_CORE_DATA_ATS_ENDPOINT</code></td><td>Yes</td><td>The <a href="https://docs.aws.amazon.com/general/latest/gr/iot-core.html#iot-core-data-plane-endpoints">AWS IoT Core data plane endpoint</a> for your AWS account.<br /><b>Example:</b> <code>data-account-specific-prefix.iot.aws-region.amazonaws.com</code></td></tr>
  <tr><td><code>AWS_IOT_CORE_PRIVATE_KEY</code></td><td>Yes</td><td>File path to the private key used in the public/private key pair. For more information, see <a href="https://docs.aws.amazon.com/iot/latest/developerguide/key-management.html">Key management in AWS IoT</a>.<br /><b>Example:</b> <code>/file/path/to/certificateID-private.pem.key</code></td></tr>
  <tr><td><code>AWS_IOT_CORE_ROLE_ALIAS</code></td><td>Yes</td><td>The name of the role alias pointing to the AWS IAM role to use when connecting to AWS IoT Core.<br /><b>Example:</b> <code>kvs-edge-role-alias</code></td></tr>
  <tr><td><code>AWS_IOT_CORE_THING_NAME</code></td><td>Yes</td><td>The name of the AWS IoT thing that the application is being run on.<br /><b>Example:</b> <code>my-edge-device-thing</code></td></tr>
  <tr><td><code>GST_PLUGIN_PATH</code></td><td>Yes</td><td>File path pointing to the folder that contains the <code>gstkvssink</code> and <code>IngestorPipelineJNI</code> platform-dependent libraries. Lets GStreamer load these plugins. For more information, see <a href="examples-gstreamer-plugin.md#examples-gstreamer-plugin-download">Download, build, and configure the GStreamer element</a>.<br /><b>Example:</b> <code>/download-location/kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/EdgeAgentVersion/</code></td></tr>
  <tr><td><code>LD_LIBRARY_PATH</code></td><td>Yes</td><td>File path pointing to the directory containing the <code>cproducer</code> and <code>KinesisVideoProducer</code> platform-dependent libraries.<br /><b>Example:</b> <code>/download-location/kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/EdgeAgentVersion/lib/</code></td></tr>
  <tr><td><code>AWS_KVS_EDGE_CLOUDWATCH_ENABLED</code></td><td>No</td><td>Determines if the Amazon Kinesis Video Streams Edge Agent will post job health metrics onto Amazon CloudWatch. <br />Accepted values: <code>TRUE</code>/<code>FALSE</code> (case insensitive). Defaults to <code>FALSE</code> if not provided.<br /><b>Example:</b> FALSE</td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_LEVEL</code></td><td>No</td><td>The level of logging the Amazon Kinesis Video Streams Edge Agent outputs.<br />Accepted values: <ul><li> OFF </li><li> ALL </li><li> FATAL </li><li> ERROR </li><li> WARN </li><li> INFO, default, if not provided </li><li> DEBUG </li><li> TRACE </li></ul><br /><b>Example:</b> <code>INFO</code></td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_MAX_FILE_SIZE</code></td><td>No</td><td>Once the log file reaches this size, a rollover will occur.<ul><li> <b>Min:</b> 0 </li><li> <b>Max:</b> 10000 </li><li> <b>Default:</b> 20, if not provided </li><li> <b>Units:</b> Megabytes (MB) </li></ul><br /><b>Example:</b> 5</td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_OUTPUT_DIRECTORY</code></td><td>No</td><td>The file path pointing to the directory where the Amazon Kinesis Video Streams Edge Agent logs are output. Defaults to <code>./log</code> if not provided.<br /><b>Example:</b> <code>/file/path/</code></td></tr>
  <tr><td><code>AWS_KVS_EDGE_LOG_ROLLOVER_COUNT</code></td><td>No</td><td>The number of rolled-over logs to keep before deleting.<ul><li> <b>Min:</b> 1 </li><li> <b>Max:</b> 100 </li><li> <b>Default:</b> 10, if not provided </li></ul><br /><b>Example:</b> 20</td></tr>
  <tr><td><code>AWS_KVS_EDGE_RECORDING_DIRECTORY</code></td><td>No</td><td>File path pointing to the directory recorded media will be written to. Defaults to the current directory if not provided.<br /><b>Example:</b> <code>/file/path/</code></td></tr>
  <tr><td><code>GST_DEBUG</code></td><td>No</td><td>Specifies the level of GStreamer logs to output. For more information, see the <a href="https://gstreamer.freedesktop.org/documentation/gstreamer/running.html?gi-language=c">GStreamer documentation</a>.<br /><b>Example:</b> 0</td></tr>
  <tr><td><code>GST_DEBUG_FILE</code></td><td>No</td><td>Specifies the output file of the GStreamer debug logs. If unset, debug logs get output to standard error. For more information, see the <a href="https://gstreamer.freedesktop.org/documentation/gstreamer/running.html?gi-language=c">GStreamer documentation</a>.<br /><b>Example:</b> <code>/tmp/gstreamer-logging.log</code></td></tr>
</tbody>
</table>


1. Clear the GStreamer cache. Type:

   ```bash
   rm ~/.cache/gstreamer-1.0/registry.{{your-os-architecture}}.bin
   ```

   For more information, see the [GStreamer registry documentation](https://gstreamer.freedesktop.org/documentation/gstreamer/gstregistry.html?gi-language=c).

1. Prepare and run the java command. The Amazon Kinesis Video Streams Edge Agent accepts the following arguments:


<table>
<thead>
  <tr><th>Java Property Name</th><th>Required</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><code>java.library.path</code></td><td>No</td><td>File path pointing to the folder containing the <code>gstkvssink</code> and <code>IngestorPipelineJNI</code> dependent libraries. If not provided, the Amazon Kinesis Video Streams Edge Agent will search for them in the current directory. The Amazon Kinesis Video Streams Edge Agent won't function correctly if it can't locate these files. <br /><b>Example:</b> <code>/file/path/</code></td></tr>
</tbody>
</table>


   To set these, add `-D{{java-property-name}}={{value}}` to the java command used to run the jar.

   For example:

   ```java
   java -Djava.library.path=/{{download-location}}/kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}} \
     --add-opens java.base/jdk.internal.misc=ALL-UNNAMED \
     -Dio.netty.tryReflectionSetAccessible=true \
     -cp kvs-edge-agent.jar:libs.jar \
     com.amazonaws.kinesisvideo.edge.controller.ControllerApp
   ```
**Important**  
Run the java command above from the same directory as `/{{download-location}}/kvs-edge-agent/KvsEdgeComponent/artifacts/aws.kinesisvideo.KvsEdgeComponent/{{EdgeAgentVersion}}`.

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

   1. To send the file to the Amazon Kinesis Video Streams Edge Agent, type the following in the AWS CLI:

      ```bash
      aws kinesisvideo start-edge-configuration-update --cli-input-json "file://{{example-edge-configuration}}.json"
      ```

1. Repeat the previous step for each stream for the Amazon Kinesis Video Streams Edge Agent.