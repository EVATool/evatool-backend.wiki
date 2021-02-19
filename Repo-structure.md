# Repo-structure

The structure of the repo is oriented by the "Modulith" architecture.

There will be a main project with a pom and root src-folder. 
Every subdomain have a folder into the src-folder. In the image at the position "src-folder for every domain". The folder contains all classes which the subdomain owns and have change rigths.

The structure looks like these:

evatool-backend
> src

> > main

> > > java

> > > > com.evatool

> > > > > src-folder for every domain

> > > > > Main-Class

> > > resources

> > test

> > > java

> > > > test-folder for every domain

pom.xml

.gitignore

LICENSE

README.md
