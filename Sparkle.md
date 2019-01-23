## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
[![AnimatedLEDStrip Supported](https://img.shields.io/badge/AnimatedLEDStrip-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstrip)
[![AnimatedLEDStripNonConcurrent Supported](https://img.shields.io/badge/AnimatedLEDStripNonConcurrent-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstripnonconcurrent)
[![Repetitive](https://img.shields.io/badge/%20-repetitive-blue.svg)](Repetitive-vs-NonRepetitive)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|delay|Optional|50|

## Description
Each LED is changed to `color1` for `delay` milliseconds before reverting
to its original color. A separate thread is created for each pixel. Each
thread saves its pixel's original color, then waits for 0-5 seconds
before sparkling its pixel.