# Logging strategy

The best way to explaine the strategy is looking at the followed picture.

![](https://github.com/EVATool/fae-architecture-log/blob/main/assets/loglv.png)

The default LOG-Level will be WARN. 

You can see that every potential harmful problem should be log on this level.

If excaptions will thrown, these must be catch at the backend and will NEVER give to the frontend. The Frontend will get a code with a message that describe the problem.
In the LOG the admin can find the full log of the excaption and more informations to understand the situation. The parameters will probably help.

    public void variantCreated(ApplicationEvent event) {
        try {
            ...
        } catch (JSONException err) {
            logger.error("Parameter:[{}]\nExcaption:[{}]",event,err);
        }
    }

Every Rest-Call will log on INFO in the controller. Because the default is WARN, the LOG will not be full of that.

    @GetMapping("/requirements")
    public List<RequirementDTO> getRequirementList() {
        logger.info("/requirements");
        ...
    }

DEBUG will use to log every call of a methode and with the parameters.

    private RequirementDTO map(Requirement requirement) {
        logger.debug("map for [{}]",requirement);
        ...
    }

The last level FATAL will not be used.