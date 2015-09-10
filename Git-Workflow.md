## Current Configuration
VTUL/vtechworks is a copy of the main DSpace repository.  
We are using the [gitflow model](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).    
We will develop on branch vt_5_x_dev.  
We will issue releases on branch dspace_5_x.   
You may push a single commit for a small change, such as a simple change to a config file, to vt_5_x_dev.  
Create a branch off vt_5_x_dev for a larger or riskier change. When you have tested the change and are ready to contribute it to VTUL/vtechworks, issue a pull request for the branch.   
Updates from the main DSpace repository to this project must be manually loaded. See [Project Maintainer Instructions](https://github.com/VTUL/vtechworks/wiki/Project-Maintainer-Instructions) in Wiki.    
Pull requests to the main DSpace project must be manually submitted. See [Project Maintainer Instructions](https://github.com/VTUL/vtechworks/wiki/Project-Maintainer-Instructions) in Wiki. 

## To Do

* send message about new branch
* document maintainer instructions

## Resources

["A successful Git Branching Model - Gitflow"](http://nvie.com/posts/a-successful-git-branching-model/)

["Comparing Workflows - Gitflow Workflow"](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

["DSpace Development with Git"](https://wiki.duraspace.org/display/DSPACE/Development+with+Git)

["Syncing a forked repository with an upstream"] (https://help.github.com/articles/syncing-a-fork/)

["5.2 Distributed Git - Contributing to a Project." _Pro Git_](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)

***

## Goals

* Make it easy to get updates from the main DSpace repository
* Limit pull requests to our own repository, by default
* Have the option to issue a pull request to the main DSpace repository
* Branch off when it’s time for a release… but release tagging in GitHub might work just as well
* Any new repository should be current with all Virginia Tech updates/configuration changes
* Allow multiple people to act as maintainer of the project 

## Other Options Considered
### Possible fork configuration
VTUL/vtechworks is a fork of the main DSpace repository.  
Each user can fetch updates from main DSpace repository to VTUL/vtechworks.  
Disadvantage: Pull requests will, by default, be sent to the main DSpace repository. We will research if there is a way to change this default behavior.

### Possible multi-fork configuration
We considered another possible configuration, the [Forking Workflow][Atlassian Git Workflow Explanations], but it is more complicated and would need testing:  
VTUL/vtechworks is a fork of the main DSpace repository.   
Each developer has a fork of VTUL/vtechworks and submits a pull request to it. 
