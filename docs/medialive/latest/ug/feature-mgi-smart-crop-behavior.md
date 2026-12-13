

# How the full-frame graphic and the overlay graphic interact

The full-frame graphic and the overlay graphic are independent. This table shows the effect of each field and action.


| Field or action | Effect | 
| --- | --- | 
| Activate action with the top-level Url only | Changes the full-frame graphic. An overlay graphic that is running continues to run. | 
| Activate action with Overlays only | Changes the overlay graphic. A full-frame graphic that is running continues to run. | 
| Activate action with the top-level Url and Overlays | Changes both graphics. | 
| Duration | Applies to the full-frame graphic only. The overlay graphic runs until a deactivate action. | 
| Credentials | Apply per graphic. The top-level Username and PasswordParam apply to the full-frame graphic. The fields in Overlays apply to the overlay graphic. | 
| Deactivate action | Removes both graphics. | 