

# Features that affect performance

## Motion graphic overlays
<a name="performance-features-motion-gx"></a>

Motion graphic overlays in the video output can add up to 50% density, compared to an output without overlays. 

For more information, see [Insert a motion graphic overlay in Elemental Live](motion-graphic-overlay.md).

## Color space conversions
<a name="performance-features-color-space"></a>

Color space conversions add compute complexity and require more CPU usage. 

For more information, see [Working with color space](hdr-working-with.md).

## Noise reducer filters
<a name="performance-features-noise-reducer"></a>

Noise reducer filters add up to 10% density when compared to an output without noise reduction. 

The Perceptual filter uses more processing power than the other noise reducer filters. When you use this filter, a node might run fewer events. A strength of 2 uses more processing power than a strength of 1.

For more information, see [Noise reduction](vq-noise-reduction.md).