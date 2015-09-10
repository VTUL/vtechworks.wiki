## Goals

* Make it easy to get updates from the main DSpace repository
* Limit pull requests to our own repository, by default
* Have the option to issue a pull request to the main DSpace repository
* Branch off when it’s time for a release… but release tagging in GitHub might work just as well
* In development, allow branching for larger and/or riskier changes. Also allow committing directly to a mainline branch for smaller changes, such as a simple change to a config file.
* Any new repository should be current with all Virginia Tech updates/configuration changes 

## To Do

* send message about new branch
* document maintainer instructions
* Jing will evaluate the [GitHub Desktop](https://desktop.github.com) tool 

### Current configuration
VTUL/vtechworks is a copy of the main DSpace repository. 
We are using the gitflow model.
We will develop on branch vt_5_x_dev. This branch will be used for releases on the branch dspace_5_x. 
Updates from the main DSpace repository to this project must be manually loaded. See maintainer instructions in Wiki.  
Pull requests to the main DSpace project must be manually submitted. See maintainer instructions in Wiki. 

## Options not taken
### Possible fork configuration
VTUL/vtechworks is a fork of the main DSpace repository.  
Each user can fetch updates from main DSpace repository to VTUL/vtechworks.  
Disadvantage: Pull requests will, by default, be sent to the main DSpace repository. We will research if there is a way to change this default behavior.

### Possible multi-fork configuration
We considered another possible configuration, the [Forking Workflow][Atlassian Git Workflow Explanations], but it is more complicated and would need testing:  
VTUL/vtechworks is a fork of the main DSpace repository.   
Each developer has a fork of VTUL/vtechworks and submits a pull request to it. 

## Resources

[DSpace Development with Git](https://wiki.duraspace.org/display/DSPACE/Development+with+Git)

[Atlassian Git Workflow Explanations](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow/)

[A successful Git Branching Model, (Gitflow description)](http://nvie.com/posts/a-successful-git-branching-model/)

[Syncing a forked repository with an upstream] (https://help.github.com/articles/syncing-a-fork/)

[5.2 Distributed Git - Contributing to a Project, Pro Git](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)

[Atlassian Git Workflow Explanations]: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow/ "Atlassian Git Workflow Explanations"