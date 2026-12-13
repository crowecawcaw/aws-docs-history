

# Fields for deactivating a motion graphics overlay

This table shows the fields that apply for an action to deactivate a motion graphics overlay. If the channel has a motion graphics overlay on a smart crop output, the action removes both the full-frame graphic and the overlay graphic.


| Field | Description | 
| --- | --- | 
| Action type | Motion Graphics Deactivate.  | 
| Action name | A name for this deactivation action. For example, deactivate\_motion\_graphic. | 
| Start type  | Fixed or Immediate. | 
| Date and time | If the **Start type** is **Fixed**, specify the date and time (in UTC format) that the channel must deactivate the motion graphics overlay. The time should be at least 60 seconds later than the time that you submit the action. <br />Note that the time is the wall clock time, not the timecode in the input. | 