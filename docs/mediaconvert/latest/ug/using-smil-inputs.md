

# SMIL input requirements

SMIL (Synchronized Multimedia Integration Language) is an adaptive bitrate (ABR) manifest format that references a set of MP4 renditions. Broadcasters and video-on-demand workflows use SMIL manifests to deliver multi-rendition content.

When you specify a SMIL manifest as an input for your MediaConvert job, you provide the manifest URL as your input file URL, the same way that you provide any other input. You can store the manifest and its renditions in Amazon S3, or provide them at an HTTPS location. By default, you don't need to select a rendition. MediaConvert uses the rendition with the highest bitrate.

MediaConvert requests each rendition and caption file at its path relative to the manifest. When you use HTTPS, all of these files must meet the [HTTP input requirements](http-input-requirements.md).

## SMIL input requirements
<a name="smil-input-requirements"></a>

Your SMIL input must conform to the following requirements:


|  |  | 
| --- |--- |
| Input requirement | Details | 
| Manifest format | The input must be a well-formed XML document with a root `<smil>` element. MediaConvert matches element and attribute names case-insensitively. | 
| File extension | The input file URL must end in `.smil` or `.smi` (case-insensitive). MediaConvert checks the extension after it removes any query string. | 
| Manifest structure | The manifest must contain a `<body>` element. MediaConvert gathers renditions from `<video>`, `<audio>`, and `<ref>` elements under `<body>`, the first `<switch>`, or the first `<par>`. At least one rendition element is required. | 
| Rendition files | Each rendition must reference an MP4 file. The `src` attribute (or the `name` attribute as a fallback) specifies a path relative to the manifest location.<br />Absolute paths, URI schemes, path traversal sequences (`..`), and nested SMIL manifests aren't allowed. | 
| Caption sidecars | You specify caption sidecar files with `<textstream>` or `<srt>` elements. Supported sidecar formats are SRT, WebVTT, TTML, and DFXP.<br />If a `<textstream>` references an MP4-wrapped caption file, the job fails. You can still select caption tracks inside a rendition's MP4.<br />To select a caption sidecar, create a caption selector with the sidecar's source type (SRT, WebVTT, or TTML) and do one of the following:<br />+  Set **Source file** to the sidecar's location (the manifest's directory joined with the `<textstream>` `src` value). <br />+  Use track source settings and set the selector's **Language code** to the sidecar's `systemLanguage`. If the manifest contains only one sidecar of that type, you can leave the language code blank.  | 
| Rendition selection | By default (AUTO), MediaConvert selects the rendition with the highest bitrate. MediaConvert uses the manifest's `systemBitrate` attribute first, and falls back to the MP4's moov bitrate. If renditions have the same bitrate, or neither bitrate is available, MediaConvert selects the one with the highest resolution.<br />To select a specific rendition, set the video selector type to STREAM. Specify the stream number that corresponds to the rendition's position in the manifest (1-based). | 
| Limits | A manifest can contain up to 100 renditions and up to 100 caption tracks. | 

## SMIL manifest attributes
<a name="smil-manifest-attributes"></a>

You can set the following attributes on the rendition and caption elements in your SMIL manifest:

`systemBitrate`  
Specifies the rendition's bitrate for AUTO selection. If this attribute is absent or invalid, MediaConvert uses the bitrate from the MP4's moov box instead.

`systemLanguage` (or `language`)  
Sets the language for audio tracks. You can provide a comma-separated list for per-track assignment. Entry N applies to track N, and tracks beyond the list inherit the last entry. MediaConvert normalizes the values to ISO 639-2.  
On `<textstream>` and `<srt>` elements, `systemLanguage` identifies the caption track for caption selectors that use a language code. Only the first entry is used. It doesn't set the output caption language, which comes from the caption description.

`audioName`  
Sets the display name for audio tracks. You can provide a comma-separated list for per-track assignment, with the same rules as `systemLanguage`.  
When the audio description doesn't set `streamName`, MediaConvert uses the audio name from the SMIL manifest in HLS, DASH, and CMAF output manifests.

`includeAudio`  
Controls whether MediaConvert includes the rendition's audio. Set this attribute to `false` or `0` to suppress audio. You can provide a comma-separated list for per-track suppression. The default is `true`, which includes all audio.

`subtitleName` (on `<textstream>` or `<srt>` elements)  
Sets the display name for caption tracks. When the caption description doesn't set `languageDescription`, MediaConvert uses this name in HLS, DASH, CMAF, and MSS output manifests.

## Features compatible with SMIL inputs
<a name="smil-compatible-features"></a>

With SMIL inputs, you can use the following features:
+ Input clipping (using `inputClippings` in the job settings)
+ Input stitching (non-passthrough transcode with multiple SMIL inputs)
+ Video passthrough (REMUX\_ALL mode preserves all renditions)
+ Image insertion
+ Sidecar caption selectors (SRT, WebVTT, TTML, and DFXP through `<textstream>`)
+ In-file caption track selectors (for caption tracks inside the rendition MP4)

## SMIL input feature restrictions
<a name="smil-feature-restrictions"></a>

When your input is a SMIL manifest, your job is restricted in these ways:
+ SMIL inputs aren't compatible with accelerated transcoding.
+ SMIL timing attributes (`clipBegin`, `clipEnd`, `begin`, `dur`, and `end`) aren't supported. If present, they produce a warning and MediaConvert ignores them. Use `inputClippings` to trim your input.
+ Passthrough (REMUX\_ALL) isn't compatible with input stitching when you use multiple inputs.
+ Each rendition must reference an MP4 file. Other container formats, such as MPEG-TS, aren't supported as SMIL renditions.
+ MediaConvert reads renditions only from directly under `<body>`, the first `<switch>`, and the first `<par>`. Media inside `<seq>`, `<excl>`, or a second `<switch>` or `<par>` produces a warning and MediaConvert ignores it.
+ If a `<textstream>` references an SCC, SAMI (`.smi`), WAV, or MPEG-TS file, MediaConvert produces a warning and skips it. Skipped sidecars still count toward the 100-caption limit.
+ If you encrypt your SMIL input files and set `decryptionSettings` on the input, encrypt the manifest, every rendition, and every caption sidecar file with the same key and initialization vector (IV). MediaConvert decrypts all of them with the key and IV in your input's `decryptionSettings`.