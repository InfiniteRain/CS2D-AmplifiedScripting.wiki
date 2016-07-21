### 2.2.4 - Timer

The timer class, declared as `cas.timer`, holds the same functionality as the standard timers of CS2D API, but is much more user friendly. First of all, you don't pass a string as an argument to represent the function, but instead, you pass the function itself. Moreover, it supports more than one parameter, as apposed to standard timers of CS2D API.

Each instance has a function tied to it, so a timer can easily be stopped/started without worrying about it accidentally stopping the wrong timer or all timers altogether. This prevents a lot of bugs.

**Constructor**

Parameters | Description
--- | ---
`new(func)` | The timer function, which is represented by `func` parameter, is the function which runs during each cycle of the timer.

**Destructor**

| Description |
| ----------- |
| Properly disposes of the timer. If it is being run constantly, stops it and frees all the memory allocated for this instance. If it is being run, but not constantly, will finish the remaining repetitions and only then free the memory allocated for this instance. That way you can start a timer without needing to save the instance, like that: `cas.timer.new(cas.console.print):start(1000, 10, "Hello world!")`, which will print out "Hello world!" ten times with an interval of one second without saving the instance of the class. |

**Instance methods**

Method name | Description
--- | ---
<code>start(milliseconds,&nbsp;repetitions&nbsp;[,&nbsp;...])</code> | Starts the timer with the interval of `milliseconds` with `repetitions` repetitions. If any extra parameters passed, they get passed to the timer function. Returns `self`.
<code>startConstantly(milliseconds&nbsp;[,&nbsp;...])</code> | Starts the timer with the interval of `milliseconds` with infinite repetitions. If any extra parameters passed, they get passed to the timer function. Returns `self`.
`stop()` | Stops the timer. Returns `self`.
`isRunning()` | Returns `true` if the timer is currently running (constantly or not), `false` otherwise.
`isRunningConstantly()` | Returns `true` if the timer is being constantly run, `false` otherwise.
`getRepetitions()` | Returns the number of the current repetition.

**Examples**

    AD_TIMER = cas.timer.new(cas.game.messageToChat)
        :startConstantly(60000, "This ad message will show up every minute.")
    SOME_OTHER_TIMER = cas.timer.new(function() cas.game.messageToChat("This message will show up 5 times.") end)
        :start(1000, 5)

---

[Section 2.2.5 - Hook]()