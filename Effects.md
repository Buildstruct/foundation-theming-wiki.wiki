# Effects
A majority of elements within the new theming system support effects, these allow you to modify position and size of a element with something fun. To initiate effects on a element, you can add the group "effects"
Example:
`nametags: name: effects:`

## effects.bounce
This effect will affect the position of an element, specifically the Y axis (up and down). effects.bounce supports two variables
* `bounce: speed: <integer>` This will control the speed or frequency of a full cycle from down to up to back down. Higher is faster
* `bounce: strength: <integer>` This will control how high the bounce goes, it also does affect speed since no matter the strength, a full cycle is the same duration.