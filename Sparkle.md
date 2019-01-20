# Sparkle
## [Animation Info](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/animatedledstrip/leds/AnimationInfo.kt)
|Parameter|Requirement|Default|
|:-:|:-:|:-:|
|color1|Required|
|delay|Optional|50|

## Description
Each LED is changed to color1 for delay milliseconds before reverting
to its original color. A separate thread is created for each pixel. Each
thread saves its pixel's  original color, then waits for 0-5 seconds
before sparkling its pixel.