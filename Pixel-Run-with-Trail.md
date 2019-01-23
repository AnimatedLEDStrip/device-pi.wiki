## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
[![AnimatedLEDStrip Supported](https://img.shields.io/badge/AnimatedLEDStrip-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstrip)
[![AnimatedLEDStripNonConcurrent Supported](https://img.shields.io/badge/AnimatedLEDStripNonConcurrent-supported-green.svg)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/wiki#animatedledstripnonconcurrent)
[![Repetitive](https://img.shields.io/badge/%20-repetitive-blue.svg)](Repetitive-vs-NonRepetitive)

|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|color2|Optional|[CCBlack](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.ccpresets/-c-c-black.html)|
|delay|Optional|10|
|direction|Required|

## Description
Like a [Pixel Run](Pixel-Run) animation, but the 'running' pixel has a trail behind it where the pixels fade from 
`color1` to `color2` over ~20 iterations.