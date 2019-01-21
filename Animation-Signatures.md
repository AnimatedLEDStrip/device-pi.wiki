## Reading an Animation Signature
An animation signature is a visual representation of an animation where the whole animation can be seen at once. Each row of pixels is a single render of the LED strip and each column is one pixel. This is an example using the [Sparkle to Color](Sparkle-to-Color) animation signature:

![Animation Signature Key](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/use-lambdas/animation-signatures/Animation%20Signature%20Key.png)

Longer animations may require multiple columns to show the whole signature in a reasonably sized image. Each set of columns is separated by a few columns of dark gray pixels. An example of this is the [Stack](Stack) animation's signature:

![Stack Signature](https://github.com/AnimatedLEDStrip/AnimatedLEDStripKotlinPi/blob/master/animation-signatures/stack.png)

## Usage
Animation signatures are useful for debugging new animations. They can be enabled by passing `imageDebugging = true` as an argument when creating an AnimatedLEDStrip or LEDStrip. It may seem like your strip pauses for a few milliseconds every few seconds, this is when the last 1000 renders are being saved to the output file. Thus we recommend only using this for debugging purposes.

Animation signatures are saved to a file called `signature_{date_time}.csv`. This .csv file can then be converted to a .png image with a script.