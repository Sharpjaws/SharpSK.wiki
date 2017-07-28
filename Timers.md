# **Variable-less Timers**
Introduced since 1.6.1B


**Introduction:**
With variable-less timers you don't need to store variables for timers in the skript database.
Instead the timers are actually temporarily running threads handled by Java itself. 
You can create as many timers as you want, but  way too many timers running at the same time may actually crash/lag your server depending on strong the CPU is.

**Creating Timers:**
To create a timer we start off with this:
```create timer "testtimer" for 30 seconds```

This will create a timer instance that is now active and running in the background.
You can have multiple instances running at the same time but you can't create a timer with the same name twice. This is intentional and its purpose is to avoid confusion or possible bugs in the timer system.