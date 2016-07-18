### 2.2.3 - Console

The console class, declared as `cas.console`, is used for basic console functions. At this moment this class has only two static methods, but it's possible that some new functionality will be added to this class.

**Static methods**

Method name | Description
--- | ---
<code>parse(command,&nbsp;...)</code> | Will execute a CS2D console command. Any extra argument for this method will act as a parameter for the console command. Any extra parameter for the command will be incapsulated into quotation marks. For example, `cas.console.parse("mp_infammo", 1)` will execute the command in the following way: `mp_infammo "1"`.
<code>print(message&nbsp;[,&nbsp;color])</code> | Will print a message into the CS2D console. If you provide a `cas.color` instance in the second argument, it will appear in the provided color.

**Example**

    cas.console.parse("mp_infammo", 1)
    cas.console.parse("mp_hud", 0)
    cas.console.print("Settings were set successfully.", cas.color.white)

---

[Section 2.2.4 - Timer](https://github.com/InfiniteRain/CS2D-AmplifiedScripting/wiki/Timer#224---timer)