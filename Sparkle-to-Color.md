## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
[![AnimatedLEDStrip Supported](https://img.shields.io/badge/AnimatedLEDStrip-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstrip)
[![AnimatedLEDStripNonConcurrent Supported](https://img.shields.io/badge/AnimatedLEDStripNonConcurrent-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstripnonconcurrent)
[![Non-Repetitive](https://img.shields.io/badge/%20-non%20repetitive-lightgrey.svg)](Repetitive-vs-NonRepetitive)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|delay|Optional|50|

## Description
Very similar to the [Sparkle](Sparkle) animation, but the LEDs are not reverted to their
original color after the sparkle. A separate thread is created for each
pixel. Each thread waits for 0-5 seconds before sparkling its pixel.

## [Animation Signature](Animation-Signatures)
![Sparkle to Color Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/animation-signatures/sparkle_to_color.png)