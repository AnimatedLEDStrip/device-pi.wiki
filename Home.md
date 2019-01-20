# AnimatedLEDStrip for Raspberry Pis

## History
The AnimatedLEDStrip project started as a project for the Software Design class at St. Olaf College in spring 2018. Originally, it was a [C++ library for Arduinos](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip) that expanded on the well-known [FastLED](https://github.com/FastLED/FastLED) library. That fall, the project was ported to Kotlin and Raspberry Pis, this time expanding upon the [diozero-ws281x-java](https://github.com/mattjlewis/diozero) library.

## Overview
There are two important classes in the library: `AnimatedLEDStrip` and `AnimatedLEDStripAsynchronous`.

### [AnimatedLEDStrip](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.leds/-animated-l-e-d-strip/index.html)
This is similar to an AnimatedLEDStripAsynchronous, but with concurrency added. This is the main focus of development in the library at this time. Most new animations are added here. Concurrency adds many more possibilities for animations and allows multiple animations to be run in parallel on the same strip. The Pixel Marathon and Stack Overflow animations would not be possible without concurrency.

### [AnimatedLEDStripAsynchronous](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.leds/-animated-l-e-d-strip-asynchronous/index.html)
The AnimatedLEDStripAsynchronous class is essentially a port of the original C++ AnimatedLEDStrip class.

## Emulation
This library supports emulation of a LED strip, such as in the `WS281xEmulator` in the [AnimatedLEDStripServer](https://github.com/AnimatedLEDStrip/AnimatedLEDStripServer) project. This is accomplished with the `EmulatedWS281x` class, which acts like the WS281x class in the diozero-ws281x-java library but doesn't try to send data to any LEDs.

An emulated LED strip can be requested by passing `emulated = true` as an argument when constructing an AnimatedLEDStrip or LEDStrip.