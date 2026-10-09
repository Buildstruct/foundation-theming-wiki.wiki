A majority of elements within the new theming system support effects, these allow you to modify position and size of a element with something fun. To initiate effects on a element, you can add the group "effects"
Example:
`nametags: name: effects:`

## effects.bounce
This effect will affect the position of an element, specifically the Y axis (up and down). effects.bounce supports three variables
* `bounce: speed: <integer>` This will control the speed or frequency of a full cycle from down to up to back down. Higher is faster
* `bounce: strength: <integer>` This will control how high the bounce goes, it also does affect speed since no matter the strength, a full cycle is the same duration.
* `bounce: offset: <integer>` Offset's the timer used for when the animation started, useful when you want two elements to not bounce together.

## effects.shake
This effect will affect the position of an element, specifically the X axis (left and right). It shares the same variables as effects.bounce
* `shake: speed: <integer>` This will control the speed or frequency of a full cycle from down to left to back to the right. Higher is faster
* `shake: strength: <integer>` This will control how far the shake goes, it also does affect speed since no matter the strength, a full cycle is the same duration.
* `shake: offset: <integer>` Offset's the timer used for when the animation started, useful when you want two elements to not shake together.

## effects.spin
This effect will affect the rotation of an element.
* `spin: speed: <integer>` This will control the speed or frequency of a full cycle of a spin. Higher is faster.
* `spin: offset: <integer>` Offset's the timer used for when the animation started, useful when you want two elements to not spin together.
* `spin: max: <integer>` The maximum value in degrees the spin will achieve (e.g. 90 = turns 90 degrees)
* `spin: start: <integer>` The starting rotation in degrees that the spin will start on
* `spin: reverse: <boolean>` Makes the spin go back and forth, rather than cutting immediately at the end
* `spin: flip: <boolean>` Makes the spin go the opposite direction