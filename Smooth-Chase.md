## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
[![AnimatedLEDStrip Supported](https://img.shields.io/badge/AnimatedLEDStrip-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstrip)
[![AnimatedLEDStripNonConcurrent Supported](https://img.shields.io/badge/AnimatedLEDStripNonConcurrent-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstripnonconcurrent)
[![Repetitive](https://img.shields.io/badge/%20-repetitive-blue.svg)](Repetitive-vs-NonRepetitive)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colorList|Required|
|delay|Optional|50|
|direction|Required|

## Description
The [`colorsFromPalette`](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.leds/colors-from-palette.html) function is used to create a collection of colors for the strip:
*The palette colors are spread out along the strip at approximately equal
intervals. All pixels between these 'pure' pixels are a blend of the
colors of the two nearest pure pixels. The blend ratio is determined by the
location of the pixel relative to the nearest pure pixels.*

The collection created, `palette2`, is a map of `Int`s to `ColorContainer`s
where each integer is a pixel index. Each pixel is set to `palette2[i]`,
where `i` is the pixel index. Then, if the direction is `Direction.FORWARD`,
each pixel is set to `palette2[i + 1]`, then `palette[i + 2]`, etc.
to create the illusion that the animation is 'moving'. If the direction is
`Direction.BACKWARD`, the same happens but with indices `i`, `i-1`, `i-2`, etc.
The index is found with `(i + a) % s`, where `i` is the pixel index, `a` is the
offset for this iteration and `s` is the number of pixels in the strip.

## [Animation Signature](Animation-Signatures)
![Smooth Chase Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/animation-signatures/smooth_chase.png)