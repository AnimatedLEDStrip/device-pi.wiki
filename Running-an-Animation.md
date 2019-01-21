Animations are run by sending an AnimationData instance to the run method of an AnimatedLEDStrip:
```
val leds = AnimatedLEDStrip(240, 10)
val animation = AnimationData()
                  .animation(Animation.WIPE)
                  .direction(Direction.FORWARD)
                  .color(CCGreen)
leds.run(animation)
```

## [AnimationData](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.leds/-animation-data/index.html)
### Animation Parameters
The `AnimationData` class holds information about the animation that will be run including parameters such as
color, direction, etc. See individual animation pages for details on which parameters are required, optional, or not used for that animation. The parameters it holds are:
- `animation: Animation` - **(required)** The animation that will be run. See the [`Animation`](https://animatedledstrip.github.io/AnimatedLEDStripKotlinPi/animatedledstrip-kotlin-pi/animatedledstrip.leds/-animation/index.html) enum for options.
- `color1: ColorContainer` - The first color.
- `color2: ColorContainer` - The second color.
- `color3: ColorContainer` - The third color.
- `color4: ColorContainer` - The fourth color.
- `color5: ColorContainer` - The fifth color.
- `colorList: List<ColorContainer>` - A list of `ColorContainer`s.
- `continuous: Boolean` - Specifies if an animation will run endlessly until stopped (default = `true`)
- `delay: Int` - The delay time (in milliseconds) to be used in the animation. Usage is animation-dependent but is usually used as the delay between iterations of a loop in the animation.
- `delayMod: Double` - A multiplier that will change the `delay` value. Useful if you don't know what an animation's default delay is but want it to run at a different speed (i.e. 0.5, 2.0, etc.).
- `direction: Direction` - The 'direction' the animation should run. Options are `Direction.FORWARD` (moving away from the signal source) and `Direction.BACKWARD` (moving towards the signal source).
- `spacing: Int` - The spacing used in the animation. Typically the spacing between lit LEDs, such as with the [Multi-Pixel Run](Multi-Pixel-Run)-type animations.

### Creating an AnimationData instance
An AnimationData instance is created with `AnimationData()`. After creation, you can modify the values stored in the instance before running its animation. This can be done in one of two ways:
#### Method Chaining
Every parameter has methods that will set its value and return the AnimationData instance. Thus, method calls can be chained together:
```
val animation1 = AnimationData().animation(Animation.COLOR).color(0xFF)
val animation2 = AnimationData()
                   .animation(Animation.MULTIPIXELRUN)
                   .color1(CCBlue)
                   .direction(Direction.FORWARD)
                   .spacing(5)
```
#### Property Access
All parameters are public, thus they can be set as properties:
```
val animation3 = AnimationData()
animation3.animation = Animation.SPARKLE
animation3.color1 = "0xFFFF"
animation3.delay = 50
```
**Note: It is recommended to set the animation parameter first, as it is required and used to find default values for delay and spacing when applicable.**