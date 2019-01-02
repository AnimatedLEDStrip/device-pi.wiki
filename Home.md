# AnimatedLEDStrip for Raspberry Pis

## History
The AnimatedLEDStrip project started as a project for the Software Design class at St. Olaf College in spring 2018. Originally, it was a [C++ library for Arduinos](https://github.com/AnimatedLEDStrip/AnimatedLEDStrip) that expanded on the well-known [FastLED](https://github.com/FastLED/FastLED) library. That fall, the project was ported to Kotlin and Raspberry Pis, this time expanding upon the [diozero-ws281x-java](https://github.com/mattjlewis/diozero) library.

## Overview
There are two important classes in the library: `AnimatedLEDStrip` and `AnimatedLEDStripConcurrent`.

### [AnimatedLEDStrip](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/AnimatedLEDStrip.kt)
The AnimatedLEDStrip class is essentially a port of the original C++ AnimatedLEDStrip class.

### [AnimatedLEDStripConcurrent](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/src/main/java/AnimatedLEDStripConcurrent.kt)
This is similar to an AnimatedLEDStrip, but with concurrency added. This is the main focus of development in the library at this time. Most new animations are added here.

Concurrency adds many more possiblities for animations and allows multiple animations to be run in parallel on the same strip. The Pixel Marathon and Stack Overflow animations would not be possible without concurrency.

## Emulation
This library supports emulation of a LED strip (AnimatedLEDStripConcurrent and LEDStripConcurrent only at this point), such as in the `WS281xEmulator` in the [LED_Server](https://github.com/AnimatedLEDStrip/LED_Server) project. This is accomplished with the `EmulatedWS281x` class, which acts like the WS281x class in the diozero-ws281x-java library, but doesn't try to send data to any LEDs.

An emulated LED strip can be requested by passing `emulated = true` as an argument when constructing an AnimatedLEDStripConcurrent or LEDStripConcurrent instance.