## Find the branch on GitHub 

## Make sure your local repository is clean and up to date
```
git checkout vt_5_x_dev
git status
git pull

```
## Create a new branch for the changes

```
git checkout -b add_5_4_changes

```

## Add an upstream repository to the DSpace project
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
