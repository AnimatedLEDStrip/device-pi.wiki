# Smooth Chase
## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|colorList|Required|
|delay|Optional|50|
|direction|Required|

## Description
The [colorsFromPalette](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.leds/colors-from-palette.html) function is used to create a collection of colors for the strip:
*The palette colors are spread out along the strip at approximately equal
intervals. All pixels between these 'pure' pixels are a blend of the
colors of the two nearest pure pixels. The blend ratio is determined by the
location of the pixel relative to the nearest pure pixels.*

The collection created, palette2, is a map of integers to ColorContainers
where each integer is a pixel index. Each pixel is set to palette2&#91;i&#93;,
where i is the pixel index. Then, if the direction is Direction.FORWARD,
each pixel is set to palette2&#91;i + 1&#93;, then palette&#91;i + 2&#93;, etc.
to create the illusion that the animation is 'moving'. If the direction is
Direction.BACKWARD, the same happens but with indices i, i-1, i-2, etc.
The index is found with (i + a) mod s, where i is the pixel index, a is the
offset for this iteration and s is the number of pixels in the strip.

## Animation Signature
![Smooth Chase Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/animation-signatures/smooth_chase.png)