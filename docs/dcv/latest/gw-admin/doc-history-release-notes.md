

# Release notes and document history for Amazon DCV Connection Gateway

This page provides the release notes and document history for Amazon DCV Connection Gateway.

**Topics**
+ [Release Notes](#release-notes)
+ [Document history](#doc-history)

## Amazon DCV Connection Gateway release notes
<a name="release-notes"></a>

This section provides an overview of the major updates, feature releases, and bug fixes for Amazon DCV Connection Gateway. All the updates are organized by release date. We update the documentation frequently to address the feedback that you send us.

**Topics**
+ [2026.0-953— December 11, 2026](#gw-2026-0-953)
+ [2026.0-932— October 13, 2026](#gw-2026-0-932)
+ [2025.0-886— April 1, 2026](#gw-2025-0-886)
+ [2025.0-870— October 22, 2025](#gw-2025-0-870)
+ [2024.0-848— May 16, 2025](#gw-2024-0-848)
+ [2024.0-777— October 31, 2024](#gw-2024-0-777)
+ [2023.1-710— March 6, 2024](#gw-2023-1-710)
+ [2023.1-705— February 26, 2024](#gw-2023-1-705)
+ [2023.1-692— January 29, 2024](#gw-2023-1-692)
+ [2023.1-671— November 9, 2023](#gw-2023-1-671)
+ [2023.0-531— March 28, 2023](#gw-2023-0-531)
+ [2022.2-427— November 11, 2022](#gw-2022-2-427)
+ [2022.1-377— June 29, 2022](#gw-2022-1-377)
+ [2022.0-351— May 19, 2022](#gw-2022-0-351)
+ [2022.0-322— March 23, 2022](#gw-2022-0-322)
+ [2022.0-310— February 23, 2022](#gw-2022-0-310)
+ [2021.3-251— December 20, 2021](#gw-2021-3-251)

### 2026.0-953— December 11, 2026
<a name="gw-2026-0-953"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 953 |  +  Support for Amazon Linux 2027. <br />+  Bug fixes and security improvements.   | 

### 2026.0-932— October 13, 2026
<a name="gw-2026-0-932"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 932 |  +  Improved CPU-based connection throttling. Short load spikes no longer cause connections to be rejected. <br />+  The default for `ciphers-tls` now includes all the cipher suites supported by the Connection Gateway. An unsupported cipher suite in `ciphers-tls` is now a configuration error instead of being silently ignored. <br />+  Security and performance improvements.   | 

### 2025.0-886— April 1, 2026
<a name="gw-2025-0-886"></a>



| Build numbers | New features | Changes and bug fixes | 
| --- | --- | --- | 
| 886 | Add domain name support for StatsD metrics endpoints (IPv4 only supported, IPv6 addresses will log a warning) |  +  Bug fixes related to connection negotiation   | 

### 2025.0-870— October 22, 2025
<a name="gw-2025-0-870"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 870 |  +  Security and performance improvements.   | 

### 2024.0-848— May 16, 2025
<a name="gw-2024-0-848"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 848 |  +  Fixes and performance improvements.   | 

### 2024.0-777— October 31, 2024
<a name="gw-2024-0-777"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 777 |  +  Fixed file storage and printer redirection when using the `local-resources-path` configuration setting. <br />+  Removed runtime dependency on `openssl`. <br />+  Added `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` to the default ciphers. <br />+  Updated WebSocket connection established timeout to 5 seconds. <br />+  Added `quic-establish-timeout` setting.   | 

### 2023.1-710— March 6, 2024
<a name="gw-2023-1-710"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 710 |  +  Minor bug fixes   | 

### 2023.1-705— February 26, 2024
<a name="gw-2023-1-705"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 705 |  +  Updated SSRF/XSS <br />+  Bug fixes and security improvements   | 

### 2023.1-692— January 29, 2024
<a name="gw-2023-1-692"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 692 |  +  Updated SSRF/XSS <br />+  Bug fixes and security improvements   | 

### 2023.1-671— November 9, 2023
<a name="gw-2023-1-671"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 671 |  +  Improved throttling mechanism to take CPU load into account <br />+  Added `enable-tcp-connections-stats` and `enable-quic-connections-stats` flags in the dcv and gateway sections in order to enable detailed connection statistics metrics on client and server side. <br />+  Bug fixes and performance improvements   | 

### 2023.0-531— March 28, 2023
<a name="gw-2023-0-531"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 531 |  +  Added new metrics. <br />+  Fixed a bug preventing the start of the Amazon DCV Connection Gateway on Graviton instances.   | 

### 2022.2-427— November 11, 2022
<a name="gw-2022-2-427"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 427 |  +  Added new metrics.   | 

### 2022.1-377— June 29, 2022
<a name="gw-2022-1-377"></a>



| Build numbers | New features | Changes and bug fixes | 
| --- | --- | --- | 
| 377 |  +  Added support for Ubuntu 22.04 and Rocky Linux 8.5 and higher.   |  +  Fixed a problem preventing QUIC connections to be closed when an error occurs in the server.   | 

### 2022.0-351— May 19, 2022
<a name="gw-2022-0-351"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 351 |  +  Fixed WebSocket performance problem that could occur in case of latency between the gateway and the server.   | 

### 2022.0-322— March 23, 2022
<a name="gw-2022-0-322"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 322 |  +  Handle HTTP DELETE method for DCV resources.   | 

### 2022.0-310— February 23, 2022
<a name="gw-2022-0-310"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 310 |  +  It is now possible to configure the Amazon DCV Connection Gateway to listen on a specific network interface or on specific IPv4 or IPv6 addresses. <br />+  Leverage systemd sandboxing features when they are available. <br />+  Support session resolver URLs with a path.   | 

### 2021.3-251— December 20, 2021
<a name="gw-2021-3-251"></a>



| Build numbers | Changes and bug fixes | 
| --- | --- | 
| 251 |  + The initial release of Amazon DCV Connection Gateway.  | 

## Document history
<a name="doc-history"></a>

The following table describes the documentation for this release of Amazon DCV Connection Gateway.



| Change | Description | Date | 
| --- | --- | --- | 
| Release of Amazon DCV Connection Gateway 2024.0-848; | Amazon DCV Connection Gateway 2023.0-848 is now available. For more information, see [2024.0-848— May 16, 2025](#gw-2024-0-848). | May 16, 2025 | 
| Release of Amazon DCV Connection Gateway 2024.0-777; | Amazon DCV Connection Gateway 2023.0-777 is now available. For more information, see [2024.0-777— October 31, 2024](#gw-2024-0-777). | October 31, 2024 | 
| Release of Amazon DCV Connection Gateway 2023.1-710; | Amazon DCV Connection Gateway 2023.1-710 is now available. For more information, see [2023.1-710— March 6, 2024](#gw-2023-1-710). | March 6, 2024 | 
| Release of Amazon DCV Connection Gateway 2023.1-705; | Amazon DCV Connection Gateway 2023.1-705 is now available. For more information, see [2023.1-705— February 26, 2024](#gw-2023-1-705). | February 26, 2024 | 
| Release of Amazon DCV Connection Gateway 2023.1-692; | Amazon DCV Connection Gateway 2023.1-692 is now available. For more information, see [2023.1-692— January 29, 2024](#gw-2023-1-692). | January 29, 2024 | 
| Release of Amazon DCV Connection Gateway 2023.1-671; | Amazon DCV Connection Gateway 2023.1 is now available. For more information, see [2023.1-671— November 9, 2023](#gw-2023-1-671). | November 9, 2023 | 
| Release of Amazon DCV Connection Gateway 2023.0; | Amazon DCV Connection Gateway 2023.0 is now available. For more information, see [2023.0-531— March 28, 2023](#gw-2023-0-531). | March 28, 2023 | 
| Release of Amazon DCV Connection Gateway 2022.2; | Amazon DCV Connection Gateway 2022.2 is now available. For more information, see [2022.2-427— November 11, 2022](#gw-2022-2-427). | November 11, 2022 | 
| Release of Amazon DCV Connection Gateway 2022.1; | Amazon DCV Connection Gateway 2022.1 is now available. For more information, see [2022.1-377— June 29, 2022](#gw-2022-1-377). | June 29, 2022 | 
| Release of Amazon DCV Connection Gateway 2022.0; | Amazon DCV Connection Gateway 2022.0 is now available. For more information, see [2022.0-310— February 23, 2022](#gw-2022-0-310). | February 23, 2022 | 
| Initial release of Amazon DCV Connection Gateway | The first publication of this content. | December 20, 2021 | 