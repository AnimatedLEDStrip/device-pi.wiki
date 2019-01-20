# Pixel Run with Trail
## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|color2|Optional|[CCBlack](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/ccpresets/CCPresets.kt#L73)|
|delay|Optional|10|
|direction|Required|

## Description
Like a [Pixel Run](Pixel-Run) animation, but the 'running' pixel has a trail behind it where the pixels fade from 
color1 to color2 over ~20 iterations.