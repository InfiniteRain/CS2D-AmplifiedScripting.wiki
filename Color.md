### Color

The color class, declared as `cas.color` in CAS, is used for color representation for everything that has to do with color. For example, colored text for hud text/message? Takes in `cas.color`. Colored image? Also uses `cas.color`.

**Constructor**

Parameters | Description
--- | ---
`cas.color.new(red, green, blue)` | The parameters represent the color values the instance should hold.

**Instance methods**

Method name | Description
--- | ---
`setRGB(red, green, blue)` | Sets the color values the instance should represent.
`setRed(red)` | Sets the red value of the instance.
`setGreen(green)` | Sets the green value of the instance.
`setBlue(blue)` | Sets the blue value of the instance.
`getRGB()` | Returns the red, green and blue values (three values).
`getRed()` | Returns the red value of the instance.
`getGreen()` | Returns the green value of the instance.
`getBlue()` | Returns the blue value of the instance.

**Metamethods**

Metamethod | Description
--- | ---
`__tostring` | Converts color values into CS2D coloring format string, which is `©<red><green><blue>`. Adds necessary zeros when needed. For example, if red, green and blue values of an instance are 10, 50, 100; calling a tostring() Lua function on this instance will return a string which looks like `©010050100`.