### **A revolutionary replacement for variable-based timers**
Introduced since 1.6.1B


# **Introduction:**
For SharpSK's Variable-less timers you don't need to store variables for all of your timer variables in the skript database. This saves alot of work and it prevents alot of code cluttering from setting up complex timer variable systems.

Instead sharpsk's timers are actually temporarily running background threads handled by Java and sharpsk itself. 
You can create as many timers as you want, Just be careful not to create too many as this could possibly lag out your server depending on how much your computer/server can handle. It's important to not create timers you are not going to need in your scripts.

# **Creating Timers:**
To create a timer you can simply do this:
```create timer "testtimer" for 30 seconds```

This will create a timer instance that is now active and running in the background.
You can have multiple instances running at the same time but you can't create a timer with the same name twice. This is intentional and its purpose is to avoid confusion or possible bugs in the timer system.