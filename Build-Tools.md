# Build-Tools
Build tools like ant, maven and gradle are used to help in build automation. Build automation will help to automate a 
variety of tasks like compiling source code, converting into binary code, managing dependencies, running automated tests 
and deploy to production systems. 

The [Build-Tool]()-decision mainly focus on the build-tools "maven" and "gradle", which leads to the following
documentation.

|                        | Maven                                                                                 | Gradle                                                                                                                                                                                                                                                                                                                     |
|------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Syntax                 | Mainly used for java projects, XML (pom.xml), XML is hard to read in large projects.  | Based on Groovy/Kotlin. Because of it's compactness, Groovy (build.gradle) is more easy to read than XML.                                                                                                                                                                                                                  |
| Complexity of building | Simple building of the build-file.                                                    | Simple building of the build-file + ./gradlew.build as a bonus command for building projects without gradle  installed.                                                                                                                                                                                                    |
| Configurability        | Hard to configure, perfect for projects that doesn't need that much  configurability. | More easy to configure (because of the graph-based-task-hierarchy) + more flexible custom builds.                                                                                                                                                                                                                          |
| Performance            | -                                                                                     | Incremental builds: Only changed sections of the project will be rebuilded. Unchanged sections will be  saved. Gradle is also using build-cache (which saves previous builds) and Gradle-Deamon (which saves additional background information). Based on [Gradle-docs](https://gradle.org/gradle-vs-maven-performance/), gradle is 7-85 times faster when using build-cache.  |
| Presentation           | -                                                                                     | Additional interactive Web-UI for optimizing builds.                                                                                                                                                                                                                                                                       |
| Understanding          | XML: Easy to learn.                                                                   | Groovy: Very complex and hard to learn and integrate into real-world-projects.                                                                                                                                                                                                                                             |
| Prominence             | Many Developer are already familiar with XML.                                         | Unfamiliar for many Developer, specific training possible.





The following example shows the difference between both build-files of a maven- and a gradle project. Both versions have 
their advantages and disadvantages.
![Maven vs. Gradle](assets/maven_vs_gradle.png)  
https://miro.medium.com/max/700/1*JFMnZ7hLx94LlZ6p-29PbA.png