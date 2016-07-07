### 2.2.2 - Debug

The debug class, declared as `cas.debug` in CAS, is used for debug logging/messaging. The debug logs won't get printed to the console unless set otherwise. This class was used a lot inside the CAS source, but after finishing everything up I disabled the logging so that it won't annoy anyone. You can use it for your own mod, too.

**Constructor**

Parameters | Description
--- | ---
<code>new(color,&nbsp;tag)</code> | The `color` parameter should be an instance of `cas.color` as it represents the color of the message. The `tag` parameter represents the tag which gets put into the debug logs/messages to differentiate the messages/logs.

**Instance methods**

Method name | Description
--- | ---
`log(message)` | Logs a message. It won't show up unless you activate the logging via `setActive(active)` method.
`infoMessage(message)` | Prints an informational message to the server.
`setActive(active)` | Sets whether or not the logging should be printed out to the console.
`isActive()` | Gets whether or not the logging is active.

**Example**

    DEBUGGER = cas.debug(cas.color.white, "test")
    
    DEBUGGER:infoMessage("This is an informational message.")
    DEBUGGER:log("This message won't show up.")
    DEBUGGER:setActive(true)
    DEBUGGER:log("This message will show up.")

---

[Section 2.2.3 - Console](https://github.com/InfiniteRain/CS2D-AmplifiedScripting/wiki/Console#223---console)