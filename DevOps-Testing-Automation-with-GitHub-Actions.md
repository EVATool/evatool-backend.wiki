# Testing Automation with GitHub Actions

GitHub Actions (GAs) can be viewed by navigating into the .github/workflows folder. They are saved as .yml files.
The result of an action is displayed next to the pushed commit (depending on the event).

A good article about GAs is an [article](https://docs.github.com/en/actions/guides/building-and-testing-java-with-maven)
about testing Java with Maven and GA.

A GA can trigger on any number of events and execute any number of jobs. The action above 
The following GA shows how a GA is structured. It runs Java tests with Maven.

```
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2
    - name: Set up JDK 11
      uses: actions/setup-java@v1
      with:
        java-version: 11
    - name: Build with Maven
      run: mvn -B test --file pom.xml
```

Explanation of code blocks:

```
on:
  push:
    branches: [ main ]
```

This GA in triggered *on* the *push* event to the *main* branch.

```
jobs:
  test:

    runs-on: ubuntu-latest
```

The GA only has one job - to test the code. The worker runs on the newest version of ubuntu.

```
      ...
        java-version: 11
    - name: Build with Maven
      run: mvn -B test --file pom.xml
```

The most important thing in the job itself are the java version and the executed command.
the *run: * syntax allows execution on arbitrary code and is treated as a command line input.
The command *mvn -B test --file pom.xml* runs the pom.xml file in the root directory with Maven.






