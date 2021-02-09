# Tools and Rulessets for Source-Code-Quality

## Introduction
This wiki page explains different manual and automatic methods, rulessets and tools. Here, a deliberately bad example code 
is used, which should test the different tools on their procedures.

## Manual vs. automated code-quality
In general, automated code quality has significantly more advantages than manual code quality. In the following these are 
called and presented.

- The overall code-quality process is more traceable. Users don't have to remember anything or make any notes. This whole 
  process is done for the developer. The developer only sees the results in the end.
- Automated code-quality has no problems with a larger amount of code and developers. Manual code-quality reaches its limits here.
- Peer reviews as a manual code-quality method should be very well implemented and functionally designed.
- Automation = consistency. No need to relearn, new people can be quickly introduced to the project.
- Use of a general measurement of the code-quality. This provides a complete view of the overall project code quality.
- Automated code-quality saves alot of time.  

## Manual source-code-quality-methods

Many manual code-quality methods exist. In the following, a few of the best known are presented in more detail.
- **Over-the-shoulder-code-review** is exactly what the name implies. A developer acts as a reviewer to examine a written 
  code over the shoulder of the author. If the reviewer finds a problem, he or she can comment on it directly. A solution 
  is then developed immediately (pair programming).  
- **Pair programming** is often found in agile approaches and is an important component of extreme programming (XP). 
  Here, two developers sit at one workstation. While one developer writes the source code, another checks it and continues 
  to think about the general problem. Problems are addressed directly.
- **Peer reviews** are used to validate scientific work by a neutral person from the same specialist field. The aim is to 
  check the suitability of a scientific paper for publication. The entire process can also be generally applied to the 
  principle of source-code development.

## Automatic static source-code-quality-tools and rulessets
In the following, various automatic static-source-code-quality-tools are presented. A distinction is made between the actual 
tools and the associated rulessets. Both variants are explained in more detail in the following.

Static code quality tools describe the code evaluation without having to execute it explicitly.

The following picture shows a deliberately poorly developed example source-code, which is needed for the following 
quality-tools. The generated results shall be decisive for the final [decision](https://github.com/EVATool/fae-architecture-log/blob/main/_decisions/sig-devops-source-code-quality.md) 
of the code-quality. Already marked sections were recognized by Intellij itself, here no quality-tool was applied yet.

![Code example](assets/code_without_any_code_quality_tool.png)

### Tool - FindBugs (QA-plugin by Intellij)
FindBugs can be downloaded and installed as an IDE plugin (part of the **QA** plugin by Intellij). After installation the 
tool searches for known patterns to find bugs in the source code in time. FindBugs specializes here mainly on the search 
of bugs in the code. "Styleistic" errors are not considered here.

The following picture shows a sample run of the FindBugs plugin. Surprisingly, FindBugs does not detect any bugs in the 
sample code provided for it.

![FindBugs results](assets/FindBugs_no_results.png)

Even the most obvious section of code is not considered as a bug:

```
Object aObject = new Object();

  if (aObject == null) {
    System.out.println("Test");
}
```
Even after increasing the deflection accuracy, FindBugs does not detect a bug.

### Tool - CheckStyle
Checkstyle can be downloaded and installed as an IDE plugin. It is important to use the correct CheckStyle configuration 
file within the plugin.

![CheckStyle Sunchecks](assets/Checkstyle_sunchecks.PNG)

"Sunchecks" provides an average for this. For a more detailed analysis, the "Google Checks" configuration file should be used.

After installation, the tool searches for conspicuous "styleistic" elements, which have not been optimally aligned. The 
results are marked within the source code itself:

![Code with CheckStyle](assets/code_with_checkstyle.PNG)

A more detailed variant can be found via:
**Analysis -> Inspect Code... -> YourClass -> Project Default.** The following picture shows the corresponding output of 
the plugin.

![CheckStyle details](assets/checkstyle_details.PNG)

### Cloud-based-tool - SonarQube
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
  
#### Measures
- Reliability measures - how many bugs are in the code and what is the severity of the bugs (how complex?).
- Maintainability - how much technical debt exists within the code?
- Security - the number of vulnerabilities existing in the code.
- Complexity - how difficult is the code to understand? (Is it possible to simplify the code?)
- Documentation - meaningful comments or commented code.
- Duplications - number of duplicated lines of code.
- Coverage - line coverage, condition coverage to determine if the code is being executed.

### Cloud-based-tool - SonarCloud
While SonarQube can mainly be implemented and configured on an own server (few advantages but very complex!), SonarCloud 
is based on the SaaS principle (Software as a Service). Here you have the possibility to publish your own project publicly 
on an open source platform to use the functions of SonarQube there. You don't have to worry about specific services or 
infrastructure problems, because this work is done for you.

However, the free version of SonarCloud has the disadvantage that the user's own project is publicly visible. For a private 
project, a monthly fee must be paid. This fee depends on the number of lines of code. The following picture shows the SonarCloud
Dashboard, where you can find an overall view of the project code-quality.

![SonarCloud Dashboard](assets/sonar_cloud_dashboard.PNG)

### Tool - SonarLint
SonarLint is a local IDE plugin based on SonarQube, which measures the actual code-quality and sends it to the central 
database. The database can be SonarQube (own server) or SonarCloud (public database). Like the previous tools, SonarLint 
can be easily downloaded and installed as a plugin from any common IDE. A manual execution is not necessary, because the 
tool automatically searches for errors of any kind and displays them in the corresponding SonarLint Console.

![SonarLint](assets/Code_with_sonarLint.PNG)

The automatic issue generation can be viewed in the SonarLint Console. What is striking here is the significantly more 
detailed execution of SonarLint:

![SonarLint console](assets/code_with_sonarLint_details.PNG)

### Rulessets - How they are used
The previously mentioned tools are all based on so-called Rulessets. These describe profiles that analyze a certain sequence 
of error sources. In most cases, these tools offer the additional function that the user can edit these profiles according 
to his wishes. The user can add, edit and remove rules.

At this point, another advantage of the tools SonarQube and SonarCloud, based on SonarLint, becomes apparent. These tools 
have an internal communication. For example, a project created on SonarCloud can set a specific rulesset (profile) and 
send it to all developers using SonarLint with a specific repository ID.

This ensures that each developer in the team uses the same rulesset and thus always runs the same tests as the other 
developers.

## Cleaned code
A combination of the previously mentioned code-quality tools (SonarLint and CheckStyle) leads to a general reduction as 
well as to a better readability of the source code.

![Final Code](assets/finalCode.PNG)