# Merge-Workflow for Git

### Notes
- All commands can be performed using Git Bash or a similar tools.
- It is also implied that all commands will complete successfully.
  This workflow is there precisely to uncover the errors that occur when executing these commands.
  It is not explained here how to fix these errors.
  You have to handle this yourself in concrete situations.
- You only need these instructions for the first 2-3 times
  and then you will already have it in your fingers.

---

### Kontext: developer branch

- develop your new features in your own branch
- you can use only local branch at this stage
- your feature is ready to be merged to your domain branch (at least) if:
  - The project can be build: `mvn clean install`
  - All tests are 'green' (The tests are carried out during `mvn install`.)
  - The main application can be executed
    - use you IDEA
    - or `mvn spirng-boot:run`
- bevor merging your feature branch into domain branch it is useful to `pull` at the domain branch
  - `git checkout <domain>`
  - `git pull`
- merge the domain branch into your feature branch first
  - `git checkout <feature_branch>`
  - `git merge <domain>`
- With this you would know whether there are merge conflicts,
  and you can already solve them in your feature branch. 
- (For super security: the building and application start steps can be repeated) 

### Kontext: domain branch
- merge you feature branch into domain branch:
  - `git checkout <domain>`
  - `git pull` (To make sure that the team members haven't pushed anything new in the meantime.)
  - `git merge <feature_branch>`
    (You can add the `--no-ff` option if you want to have a separate commit and don't want to fast-forward your changes)
- bevor merging your domain branch into `dev` branch it is useful to `pull` at the `dev` branch:
  - `git checkout dev`
  - `git pull`
- merge `dev` branch into your domain branch first:
  - `git checkout <domain>`
  - `git pull` (To make sure that the team members haven't pushed anything new in the meantime.)
  - `git merge dev`
- If there are merge conflicts, you need to resolve them first
- commit all changes during the merge and conflict solving  
  - `git commit -a -m "<commit-message>"` (do not push yet!!!)
- the building and application start steps should be repeated
  - `mvn clean install`
  - `mvn spring-boot:run`
- If everything went well, you can push now
  - `git push`
- At this point you can be very sure that it should continue to work after the merge into `dev`

### Kontext: dev branch
- merge domain branch into `dev` branch:
  - `git checkout dev`
  - `git pull` (To make sure that other teams haven't pushed anything new in the meantime.)
  - `git merge <domain>`
  (You can add the `--no-ff` option if you want to have a separate commit and don't want to fast-forward your changes)
- There should be no more merge conflicts because you have already resolved them in your domain branch
- commit the merge (do not push yet!!!)
- the building and application start steps should be repeated
  - `mvn clean install`
  - `mvn spring-boot:run`
- At this point you can be very sure that the GitHub action will not report anything "bad" even after the push
  - `git push`
- Open GitHub web page, select the `dev` branch and wait until the GitHub-Action gives a 'green light'.
- It will be very surprising if something went wrong at that point.
- However, if it does, then you have to find the output of GitHub-Action and try to solve the issue.
  - It is desirable to keep teams informed of the problem and the progress of the solution

### Kontext: main branch
- same procedure as with the `dev` branch
- verify that your feature was successfully deployed on the remote server
