

# Fields for activating a motion graphics overlay

This table shows the fields that apply for an action to activate a motion graphics overlay. 


| Field | Description | 
| --- | --- | 
| Action type | Motion Graphics Activate. | 
| Action name | A name for this activation action. For example, the name of the motion graphic asset.  | 
| Start type  | Fixed or Immediate. | 
| Date and time | The date and time (in UTC format) that the channel must activate the motion graphics overlay. The time should be at least 60 seconds later than the time that you submit the action. <br />Note that the time is the wall clock time, not the timecode in the input. | 
| Duration | Optional. The duration in milliseconds for the motion graphic to remain on the video. If you omit this field or set it to 0, the duration is unlimited and the motion graphic will remain until you create a deactivate action. | 
| URL | The URL of the motion graphics asset. This asset is always an HTML file. The URL follows this syntax:`<protocol>://<path>/<file>.html`<br />For example:<br />`https://example.com/ticker_tape.html` | 
| Credentials | Complete this section only if the server where the motion graphics asset is stored requires user authentication from MediaLive.<br />Enter the user name provided by the owner of the server. For the password, enter the name of the password stored on the AWS Systems Manager Parameter Store. Don't enter the password itself. For more information, see [Requirements for AWS Systems Manager password parameters](requirements-for-EC2.md). | 
| Overlay | Appears only if the channel has a motion graphics overlay on a smart crop output. Complete this section to activate the graphic for that output.<br />**Overlay name**: The overlay that is configured in the channel.<br />**URL**: The URL of the HTML page for the smart crop output.<br />**Username (optional)** and **Password parameter (optional)**: The credentials for the server where this page is stored, if the server requires them.<br />For more information, see [Adding a motion graphics overlay to a smart crop output](feature-mgi-smart-crop.md). | 