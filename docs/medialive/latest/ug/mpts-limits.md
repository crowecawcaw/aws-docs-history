

# Restrictions for multiplexes

Following is a summary of the restrictions associated with multiplexes:
+ There are service quotas for the number of multiplexes you can create. For more information, see [Quotas in MediaLive](limits.md).
+ These limitations apply to a multiplex:
  + Each multiplex produces only one MPTS. The MPTS has two pipelines, so it is sent to two destinations. 
  + All multiplex outputs must include video. 
  + The transport stream bitrate must be from 1,000,000 to 125,000,000 bits per second (1 Mbps to 125 Mbps).
  + The transport stream reserved bitrate must be from 0 to 125,000,000 bits per second (0 Mbps to 125 Mbps). The sum of the minimum bitrates of all the programs plus the reserved bitrate can't exceed the transport stream bitrate.
  + The maximum number of programs in a multiplex depends on the transport stream bitrate. MediaLive rejects a request to add a program that would exceed this maximum. The following table shows the maximum at sample bitrates.


<table>
<thead>
  <tr><th>Transport stream bitrate</th><th>Maximum number of programs</th></tr>
</thead>
<tbody>
  <tr><td>86 Mbps or lower</td><td>60</td></tr>
  <tr><td>90 Mbps</td><td>57</td></tr>
  <tr><td>100 Mbps</td><td>50</td></tr>
  <tr><td>110 Mbps</td><td>44</td></tr>
  <tr><td>120 Mbps</td><td>37</td></tr>
  <tr><td>125 Mbps</td><td>34</td></tr>
</tbody>
</table>


    If your bitrate is between two bitrates in the table, the maximum is between the values in those two rows. When a request exceeds the maximum, the error message gives the maximum for your bitrate.
+ These limitations apply to a program:
  + Each program in a multiplex is single use. It is attached only to one multiplex, and you can use it only for that multiplex.
+ These limitations apply to a channel in a multiplex:
  + Each channel is single use. You can attach it to only one program in the multiplex, and you can use it only for that multiplex. 
  + Each channel contains one and only one output group, of type multiplex. It can't contain any other type of output group.