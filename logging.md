# Logging strategy

The best way to explaine the strategy is looking at the followed picture.

![](https://github.com/EVATool/fae-architecture-log/blob/main/assets/loglv.png)

The default console LOG-Level will be WARN. If you change the LEVEL to another, the application maybe will run slower or faster. 
You can see that every potential harmful problem should be log on this level.

If exceptions will thrown, these must be catch at the backend and will NEVER give to the frontend. The Frontend will get a code with a message that describe the problem.
In the LOG the admin can find the full log of the exception and more informations to understand the situation. The parameters will probably help.

    public void variantCreated(ApplicationEvent event) {
        try {
            ...
        } catch (JSONException err) {
            logger.error("Parameter:[{}]\nExcaption:[{}]",event,err);
        }
    }

Every Rest-Call will log on INFO in the controller. Remember that the console default is WARN, so if you want to see the output, you must change the Log-Level in the properties.
The calls must log with the HTTP-Verb an the rest of the URL, but without the parameters.

    @GetMapping("/requirements")
    public List<RequirementDTO> getRequirementList() {
        logger.info("/requirements");
        ...
    }
    INFO 7796 --- [nio-8080-exec-1] c.e.r.c.RequirementsController           : [GET]/requirements

    @PostMapping("/requirements")
    public RequirementDTO newRequirement(@RequestBody RequirementDTO requirementDTO) {
        logger.info("[POST]/requirements");
        ...
    }
    INFO 7796 --- [nio-8080-exec-1] c.e.r.c.RequirementsController           : [POST]/requirements

    @DeleteMapping("/requirements/{id}")
    public RequirementDTO deleteRequirement(@PathVariable UUID id) {
        logger.info("[DELETE]/requirements/{id}");
        ...
    }
    INFO 7796 --- [nio-8080-exec-1] c.e.r.c.RequirementsController           : [DELETE]/requirements/{id}

DEBUG will use to log every call of a methode and with the parameters. Remember that you will see all Logs from INFO too.

    private RequirementDTO map(List<Requirement> resultList) {
        logger.debug("map for [{}]",resultList);
        ...
    }
    DEBUG 18656 --- [nio-8080-exec-2] c.e.r.s.RequirementMapper                : map for [[com.evatool.requirements.entity.Requirement@16fa71d0, com.evatool.requirements.entity.Requirement@3592c719]]

The last level, FATAL, is not used because there are no FATAL issues in the production of this project that should shut down the server.