

# Choosing the right SPEKE Version

[SPEKE Version 1](https://docs.aws.amazon.com/speke/latest/documentation/the-speke-api.html) supports the use of a single encryption key for all audio and video tracks, and uses [CPIX Version 2.0](https://dashif.org/docs/DASH-IF-CPIX-v2-0.pdf). For audio and video tracks, [SPEKE Version 2.0](https://docs.aws.amazon.com/speke/latest/documentation/the-speke-api-v2.html) supports the use of multiple, distinct encryption keys and uses [CPIX Version 2.3](https://dashif.org/docs/CPIX2.3/Cpix.html). For more information about SPEKE Version 2.0 encryption configurations, see [SPEKE Version 2.0 presets](drm-content-speke-v2-presets.md).

If multiple key encryption, or Content Protection Information Exchange (CPIX) Version 2.3, are mandatory requirements for your content delivery, then SPEKE Version 2.0 is a good choice. However, SPEKE Version 2.0 support is progressive across endpoint types in MediaPackage. This means that some live options, like key rotation, aren't available yet. Take these constraints in consideration when crafting your SPEKE integration strategy. To learn more about the SPEKE Version 2.0 roadmap for MediaPackage, contact your AWS account team.

**Supported protocols and DRM platforms**

The following tables list the different protocols and digital rights management (DRM) platforms that SPEKE Version 1.0 and SPEKE Version 2.0 support.

**Note**  
Irdeto Content Protection is not supported in combination with SPEKE Version 1.0.


<table>
<tbody>
  <tr><td><b>SPEKE Version 1.0 – Support matrix for protocol and DRM system</b></td><td><b>Microsoft PlayReady</b></td><td><b>Google Widevine</b></td><td><b>Apple FairPlay</b></td><td><b>AES-128</b></td></tr>
  <tr><td colspan="5"><b>Live</b></td></tr>
  <tr><td><b>Apple HLS</b></td><td>Not supported</td><td>Not supported</td><td>√<br />Has key rotation</td><td>√<br /> Has key rotation</td></tr>
  <tr><td><b>CMAF Apple HLS</b></td><td>Not supported</td><td>√<br />Has key rotation<br />Supports only cbcs encryption</td><td>√<br />Has key rotation<br />Supports only cbcs encryption</td><td>Not supported</td></tr>
  <tr><td><b>DASH</b></td><td>√<br /> Has key rotation</td><td>√<br />Has key rotation</td><td>Not supported</td><td>Not supported</td></tr>
  <tr><td><b>Microsoft Smooth</b></td><td>√</td><td>Not supported</td><td>Not supported</td><td>Not supported</td></tr>
  <tr><td colspan="5"><b>VOD</b></td></tr>
  <tr><td><b>Apple HLS</b></td><td>Not supported</td><td>Not supported</td><td>√</td><td>√</td></tr>
  <tr><td><b>CMAF Apple HLS</b></td><td>Not supported</td><td>√<br />Supports only cbcs encryption</td><td>√<br />Supports only cbcs encryption</td><td>Not supported</td></tr>
  <tr><td><b>DASH</b></td><td>√</td><td>√</td><td>Not supported</td><td>Not supported</td></tr>
  <tr><td><b>Microsoft Smooth</b></td><td>√</td><td>Not supported</td><td>Not supported</td><td>Not supported</td></tr>
</tbody>
</table>



<table>
<tbody>
  <tr><td><b>SPEKE Version 2.0 – Support matrix for protocol and DRM system</b></td><td><b>Microsoft PlayReady</b></td><td><b>Google Widevine</b></td><td><b>Apple FairPlay</b></td><td><b>Irdeto Content Protection</b></td></tr>
  <tr><td colspan="5"><b>Live</b></td></tr>
  <tr><td><b>CMAF Apple HLS</b></td><td>√<br />Supports cbcs and cenc encryption</td><td>√<br />Supports cbcs and cenc encryption</td><td>√<br />Supports cbcs encryption</td><td>Not supported</td></tr>
  <tr><td><b>DASH</b></td><td>√</td><td>√</td><td>Not supported</td><td>√</td></tr>
  <tr><td colspan="5"><b>VOD</b></td></tr>
  <tr><td><b>CMAF Apple HLS</b></td><td>√<br />Supports only cbcs encryption</td><td>√<br />Supports only cbcs encryption</td><td>√<br />Supports only cbcs encryption</td><td>Not supported</td></tr>
  <tr><td><b>DASH</b></td><td>√</td><td>√</td><td>Not supported</td><td>√</td></tr>
</tbody>
</table>
