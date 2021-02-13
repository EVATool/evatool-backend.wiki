# Tools and Rulessets for Source-Code-Quality

## Introduction
This wiki page explains different automatic rulessets and tools. Here, a deliberately bad example code
is used, which should test the different tools on their procedures.

A **How-To** can be found in the last chapter.

## Automated code-quality
In general, automated code quality has significantly more advantages than manual code quality. In the following these are
called and presented.

- The overall code-quality process is more traceable. Users don't have to remember anything or make any notes. This whole
  process is done for the developer. The developer only sees the results in the end.
- Automated code-quality has no problems with a larger amount of code and developer.
- Automation = consistency. No need to relearn, new people can be quickly introduced to the project.
- Use of a general measurement of the code-quality. This provides a complete view of the overall project code quality.
- Automated code-quality saves a lot of time.

## Automatic static source-code-quality-tools and rulessets
In the following, various automatic static-source-code-quality-tools are presented. A distinction is made between the actual
tools and the associated rulessets. Both variants are explained in more detail in the following.

Static code quality tools describe the code evaluation without having to execute it explicitly.

The following picture shows a deliberately poorly developed example source-code, which is needed for the following
quality-tools. Already marked sections were recognized by IntelliJ itself, here no quality-tool were applied yet.

![Code example](assets/code_without_any_code_quality_tool.PNG)

## Basis for SonarLint and SonarCloud - SonarQube
- Open source software to perform static analysis.
- Scans code, identifies issues, logs them in a centralized database, provides dashboards.
- About 20 languages out of the box:
  - Java
  - C, C++, C#, Objective-c
  - Python
  - PHP
  - ...
- Can keep track of multiple projects individually, multiple modules under each project.
- Dashboards provide overview of each project - breakdown of issues, trends over time.
- Measure give insight into security, maintainability, reliability, complexity, code duplication and more.
- Use of quality profiles with custom rules.
- Quality gates - green/red based on issues detected.
- Direct view of code problems.
- Integrates with common Continuous Integration (CI) engines and build systems.

### Measures
- Reliability measures - how many bugs are in the code and what is the severity of the bugs (how complex?).
- Maintainability - how much technical debt exists within the code?
- Security - the number of vulnerabilities existing in the code.
- Complexity - how difficult is the code to understand? (Is it possible to simplify the code?)
- Documentation - meaningful comments or commented code.
- Duplications - number of duplicated lines of code.
- Coverage - line coverage, condition coverage to determine if the code is being executed.

## Tool - SonarLint
SonarLint is a local IDE plugin based on SonarQube, which measures the actual code-quality. SonarLint should be used with a central database. The database can be SonarQube (own server) or SonarCloud (public database). SonarLint can be easily 
downloaded and installed as a plugin from any common IDE. A manual execution is not necessary because the
tool automatically searches for errors of any kind and displays them in the corresponding SonarLint Console.  
The following picture shows the analysis with SonarLint.

![SonarLint](assets/Code_with_sonarLint.PNG)

The automatic issue generation can be viewed in the SonarLint Console.

![SonarLint console](assets/code_with_sonarLint_details.PNG)

## Cloud-based-tool - SonarCloud
While SonarQube can mainly be implemented and configured on an own server (few advantages but very complex), SonarCloud
is based on the SaaS principle (Software as a Service). Here you have the possibility to publish your own project publicly
on an open source platform to use the functions of SonarQube there. You don't have to worry about specific services or
infrastructure problems, because this work is done for you.

However, the free version of SonarCloud has the disadvantage that the user's own project is publicly visible. For a private
project, a monthly fee must be paid. This fee depends on the number of lines of code. The following picture shows the SonarCloud
Dashboard, where you can find an overall view of the project code-quality.  
The dashboard also shows the changes that were made since the last analysis (yellow).

![SonarCloud Dashboard](assets/sonarcloud_dashboard.PNG)

The issues tab lists the different issues that are currently in the project since the last analysis. Different filters can
be applied on the left side. The issues themselves can be assigned to individual project participants. In addition, they
can be sorted into different categories.

![Issues-tab](assets/issues_tab.PNG)

The previously mentioned measures can be viewed in the Measures tab. On the left side, the measure properties (as already
mentioned in the SonarQube chapter) can be viewed and filtered by them.

![Measures](assets/measures.PNG)

Under the code tab, the code of the actual project can be viewed. Here you can drill down to the actual source code to
view its existing statistics (for example, you can see who wrote which source code).

![Code-tab](assets/code_tab.PNG)

Sonarcloud can be accessed and viewed at any time via [sonarcloud.io](https://sonarcloud.io). When exactly an analysis
is started is defined in the respective branch-.yml file under .github/workflows.

## Rulessets - How they are used
The previously mentioned tools are all based on so-called Rulessets. These describe profiles that analyze a certain sequence
of error sources. In most cases, these tools offer the additional function that the user can edit these profiles according
to his wishes. The user can add, edit and remove rules.

At this point, another advantage of the tools SonarLint and SonarCloud, based on SonarQube, becomes apparent. These tools
have an internal communication. For example, a project created on SonarCloud can set a specific rulesset (profile) and
send it to all developer using SonarLint with a specific repository ID.

This ensures that each developer in the team uses the same rulesset and thus always runs the same tests as the other
developer.

## Cleaned code
A combination of the previously mentioned code-quality tools (SonarLint and SonarCloud) leads to a general reduction as
well as to a better readability of the source code.

![Final Code](assets/finalCode.PNG)

## How to install SonarLint and SonarCloud
- **SonarLint**: Install the plugin inside your IDE
  - For IntelliJ: **File -> settings -> Plugins -> Search for SonarLint -> Install**
  - The plugin will always scan your code. If you want to analyze the code manually, you have multiple options inside
    the SonarLint-Console (bottom) and inside the Analyze-tab on the top.
- **SonarCloud**: The automatic SonarCloud Analyze will always start after a new push on the **main-branch**. The specific
  Github-Action for the main-branch will trigger the analysis. You don't have to do something else for this tool.