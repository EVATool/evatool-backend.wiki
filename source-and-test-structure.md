# Source and Test Structure

This tutorial is made for IntelliJ. Convenience functions like this are IDE-specific.

## How to Start the application

A file in the .run folder enabled the option shown in the image. The application is started if this option is picked and started (be pressing the play button).

![Run application](assets/source-and-test-start-application.png)

## How to run unit tests

Another file in the .run folder is configured to run all tests (of all modules).

![Run tests IntelliJ](assets/source-and-test-all-tests.png)

The maven lifecycle is available by either the command line (separate or in IntelliJ) or by using the UI on the right panel of IntelliJ (might be collapsed)

![Run tests Maven](assets/source-and-test-maven.png)

## POM Files

Dependencies that are used in all sub-modules should be moved to the parent pom-file which is located in the root directory.
This is done to not clutter the individual pom files.

![POM files](assets/source-and-test-pom.png)
