# Logging strategy

The best way to explaine the strategy is looking at the followed picture.

![](https://github.com/EVATool/fae-architecture-log/blob/main/assets/loglv.png)

The default LOG-Level will be WARN. 

You can see that every potential harmful problem should be log on this level.

If excaptions will thrown, these must be catch at the backend and will NEVER give to the frontend. The Frontend will get a code with a message that describe the problem.
In the LOG the admin can find the full log of the excaption and more informations to understand the situation. The parameters will probably help.

Every Rest-Call will log on INFO in the controller. Because the default is WARN, the LOG will not be full of that.

DEBUG will use to log every call of a methode and with the parameters.

The last level FATAL will not be used.