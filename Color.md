### 2.2.1 Color

The color class, declared as `cas.color` in CAS, is used for color representation for everything that has anything to do with color. For example, colored text for hud text/message? Takes in `cas.color`. Colored image? Also uses `cas.color`.

**Constructor**

Parameters | Description
--- | ---
<code>new(red,&nbsp;green,&nbsp;blue)</code> | The parameters represent the color values the instance should hold.

**Static fields**

Field name | Description
--- | ---
`cas.color.white` | An instance of `cas.color`, represents the color white (255 255 255).
`cas.color.lightGray` | An instance of `cas.color`, represents the color light gray (196 196 196).
`cas.color.gray` | An instance of `cas.color`, represents the color gray (128 128 128).
`cas.color.darkGray` | An instance of `cas.color`, represents the color dark gray (64 64 64).
`cas.color.black` | An instance of `cas.color`, represents the color black (0 0 0).
`cas.color.red` | An instance of `cas.color`, represents the color red (255 0 0).
`cas.color.pink` | An instance of `cas.color`, represents the color pink (255 0 128).
`cas.color.orange` | An instance of `cas.color`, represents the color orange (255 128 0).
`cas.color.yellow` | An instance of `cas.color`, represents the color yellow (255 255 0).
`cas.color.green` | An instance of `cas.color`, represents the color green (0 255 0).
`cas.color.magenta` | An instance of `cas.color`, represents the color magenta (255 0 255).
`cas.color.cyan` | An instance of `cas.color`, represents the color cyan (0 255 255).
`cas.color.blue` | An instance of `cas.color`, represents the color blue (0 0 255).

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
`__tostring` | Converts color values into CS2D coloring format string, which looks like `©<red><green><blue>`. Adds necessary zeros when needed. For example, let's say that red, green and blue values of the instance are 10, 50, 100. Then by calling the `tostring()` Lua function on this instance will return a string which looks like `©010050100`.

**Example**

    MY_COLOR = cas.color.new(128, 77, 150) -- Creating a new instance of color.
    
    MY_IMAGE = cas.hudImage.new("gfx/block.bmp") -- Creating the first test image.
        :setPosition(320, 240) -- Setting its position.
        :setColor(MY_COLOR) -- Setting its color to the color of the newly created instance.
    
    MY_COLOR:setRGB(0, 0, 0) -- Changing the color value to black.
    
    MY_ANOTHER_IMAGE = cas.hudImage.new("gfx/block.bmp") -- Creating the second test image.
        :setPosition(320, 340) -- Setting its position.
        :setColor(MY_COLOR) -- Changing its color to the color of the instance, which was changed to black.

---

[Section 2.2.2 - Debug](https://github.com/InfiniteRain/CS2D-AmplifiedScripting/wiki/Debug#222---debug)