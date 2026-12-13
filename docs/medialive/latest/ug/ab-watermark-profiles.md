

# Choosing a custom or Vmask profile

Most channels can use one of the predefined profiles. If you need more control over the watermark, use one of the following profiles:
+ **Custom** — Choose this profile when watermark robustness and detectability are your top priority. You control the embedding strength directly with a target peak signal-to-noise ratio (PSNR), and you control the embedding frequency, including whether MediaLive interprets the value as milliseconds or frames.
+ **Vmask** — Choose this profile when video fidelity is your top priority. Vmask (visibility mask) adapts the watermark to the content of each frame. It detects visually sensitive areas, including faces, and reduces the watermark strength in those areas. The watermark is less visible to viewers but remains effective for forensic detection. Start with one of the **Light**, **Medium**, or **Strong** presets. Choose the **Custom** preset only if you need to set the PSNR and mask strength values yourself.

<a name="ab-watermark-frequency-mode"></a>

**Frequency mode**

In the Custom and Vmask profiles, **Frequency Mode** determines how MediaLive interprets **Embedding Frequency** and **Initial Offset**. If you don't specify a frequency mode, MediaLive uses **Milliseconds**. Except in **None** mode, the embedding frequency must result in an interval from 250 through 5000 milliseconds. For the frame-based modes, MediaLive converts the number of frames to a duration using the highest output frame rate in the output group. If the value is outside this range, MediaLive rejects the channel configuration.


**Frequency mode values**  

| Frequency mode | Embedding frequency | Initial offset | 
| --- | --- | --- | 
| Milliseconds (default) | The maximum interval, in milliseconds, between watermarked frames. MediaLive watermarks at least one frame in each interval. Enter a value from 250 through 5000. | Don't specify. | 
| Frames | The maximum interval, in frames, between watermarked frames. MediaLive watermarks at least one frame in each interval. | Optional. The number of frames before the first watermark. The value can't exceed the embedding frequency. | 
| Periodical | The exact distance, in frames, between watermarked frames. MediaLive watermarks every Nth frame, where N is the embedding frequency. | Optional. The number of frames before the first watermark. The value can't exceed the embedding frequency. | 
| None | Periodic watermarking is turned off, and the embedding frequency has no effect. | Don't specify. | 

For example, with a highest output frame rate of 30 frames per second and **Frames** mode, an embedding frequency of 60 frames is a 2000-millisecond interval, which is valid. An embedding frequency of 5 frames is about 167 milliseconds, which is below the minimum.