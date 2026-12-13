

# Resources


| Action | Method | Description | 
| --- | --- | --- | 
| ListResources | GET | Lists discovered resources for a service. Parameters:<br />+  `serviceFunctionId` (string) – Returns only resources in this service function. <br />+  `awsRegion` (string) – Returns only resources in this Region. <br />+  `resourceTypes` (list of up to five resource types) – Returns only resources of these types. <br />+  `billable` (Boolean, default `true`) – Specifies whether to return only billable resources. Set it to `false` to include resources that the next generation of Resilience Hub doesn't bill.  | 