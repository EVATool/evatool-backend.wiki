# Sonarcloud Quality Gates

## Introduction
The following wiki post is intended to clarify how quality gates work.

## What are Quality Gates?
Quality gates answer the question "Can I release my project today?" after each analysis. Using various conditions (bools), 
this question is answered and displayed in various ways (github / sonarcloud dashboard). A failed quality gate therefore 
does not describe anything negative, it just makes you aware that the current project is not yet suitable for release. 
A quality gate is displayed as failed as soon as a condition is *true*.

Quality Gates are based on two different analysis variants, the analysis of *new code* and the analysis of *overall code*. 
*New code* describes the analysis of new code that has been published. *Overall code* describes the analysis of the whole 
project after a change.

## What is the recommended course of action by Sonarcloud?
After a quality gate has been set (by default **Sonarway**), Sonarcloud recommends the "clean as you code" approach during 
subsequent development. This means that clean code should be created during development (for example using **SonarLint**) 
and then published by SonarCloud.

### How to deal with unclean (old) code?
In this case, the "clean as you code" approach ensures that old code is (almost) automatically cleaned up by new features 
and improvements. A time-consuming manual cleanup of the old code is not (completely) necessary.

## Expanding the standard quality gate "Sonarway"
The standard Quality Gate "Sonarway" includes only *new code* conditions. These are:
- Coverage < **80%**
- Duplicated Lines (%) > **3%**
- Maintainability Rating *is worse than* **A**
- Reliability Rating *is worse than* **A**
- Security Hotspots Reviewed < **100%**
- Security Rating *is worse than* **A**

For a general project overview, the following ***overall*** conditions have been added to this Quality Gate:
- Maintainability Rating *is worse than* **A**
- Reliability Rating *is worse than* **A**
- Security Rating *is worse than* **A**

![New Quality Gates for Sonarcloud](assets/sonarcloud_new_quality_gates.PNG)