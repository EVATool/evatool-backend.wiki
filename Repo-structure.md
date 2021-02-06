# Repo-structure

The structure of the repo is oriented by the "Modulith" architecture.

There will be a main project with a parent pom and root src-folder. This folder only allowed to cointains classes which are used in more than two subdomains and nobody of this subdomains are the owner of this class.

Every subdomain have a folder next to the src-folder. This folder are capsuled projects with there own pom. The folder contains all classes which the subdomain owns and have change rigths.

The structure looks like these (for domain requirements):

evatool-backend

> > impact

> > requirements

> > > src

> > > > main

> > > > > ...

> > > > test

> > > pom.xml

> > variants

> > analysis

> > src

> > HELP.md

> > mvnw

> > mvnw.cmd

> > pom.xml

pom.xml (root)

.gitignore

> LICENSE

> README.md