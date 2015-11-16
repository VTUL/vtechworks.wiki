This page lists the commands necessary to upgrade VTechWorks to a new DSpace point release. In this document, the commands listed were to upgrade DSpace from DSpace 5.3 to DSpace 5.4.

## Make sure your local repository is clean and up to date

First, make sure that the development branch in your local repository is up to date with the latest changes on GitHub. In this example, the development branch is called "vt_5_x_dev". This is specific to Virginia Tech, and is the branch used for DSpace 5 development.

```
git checkout vt_5_x_dev
git status
git pull

```
## Create a new branch for the changes

Next, you will create a new branch on your local repository to perform the updates. In this example, the new branch is called "add_5_4_changes". This can be named anything; in this case it refers to the 5.4 version number.
```
git checkout -b add_5_4_changes

```

## Add the main DSpace repository as a remote named "upstream"
In order to merge the changes from the main DSpace project where the upgrade
was released, you will add a reference to the main DSpace repository in 
your local repository, and refer to it as "upstream".
```
git remote add upstream https://github.com/DSpace/DSpace.git
```
## Fetch and merge changes from upstream to your new local branch
```
git pull upstream dspace-5_x
```

### Resolve any merge conflicts

## Package and test

## Push the branch to GitHub
```
gjt push --set-upstream origin add_5_4_changes
```
## Create a WIP pull request for the branch on GItHub