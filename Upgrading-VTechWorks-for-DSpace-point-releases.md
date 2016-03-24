This page lists the commands necessary to upgrade VTechWorks to a new DSpace point release. In this document, the commands listed were to upgrade from DSpace 5.3 to DSpace 5.4.

## Make sure your local repository is clean and up to date

First, make sure that the development branch in your local repository is up to date with the latest changes on GitHub. In this example, the development branch is called "vt_5_x_dev". This is specific to Virginia Tech, and is the branch used for DSpace 5 development.

Commit or stash any pending changes. Then type these commands:

```
git checkout vt_5_x_dev
git status
git pull

```
You should now have an up-to-date copy of the VTechWorks development source tree.

## Create a new branch for the changes

Next, you will create a new branch on your local repository to perform the updates. In this example, the new branch is called "add_5_4_changes". This can be named anything; in this case it refers to the 5.4 version number.
```
git checkout -b add_5_4_changes

```
This new branch has been created based on the vt_5_x_dev branch.

## Add the main DSpace repository as a remote named "upstream"
In order to merge the changes from the main DSpace project where the upgrade
was released, you will add a reference to the main DSpace repository in 
your local repository, and refer to it as "upstream".
```
git remote add upstream https://github.com/DSpace/DSpace.git
```
Now, from your local repository, the VTechWorks repository on GitHub is referred to 
as _origin_ (as it was previously) and the central DSpace repository on GitHub is referred to as _upstream_.

## Fetch and merge changes from upstream to your new local branch
Now, it's time to get the changes from the DSpace "upstream" repository and
merge them into your local branch of the VTechWorks source tree.
```
git pull upstream dspace-5_x
```

### Resolve any merge conflicts
Occasionally, changes that were made to the central DSpace repository will conflict with changes that have already been made to the VTechWorks repository. These conflicts will need to be resolved before continuing.

The git book has a [section about resolving merge conflicts](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging#Basic-Merge-Conflicts).

After the conflicts have been resolved, perform:
```
git commit
```
## Questions about Maven WAR Overlays

According to https://wiki.duraspace.org/display/DSDOC5x/Advanced+Customisation,
 
"Maven WAR Overlays

Much of the customisation described in the JSPUI and XMLUI customisation sections is based on Maven WAR Overlays. In short, any classes or files placed in [dspace-source]/dspace/modules/* will be overlayed onto the selected WAR. This includes both new and amended files."

Does this mean that one needs to do a comparison of all the new files to see which ones are overlayed in our modules folder? Then it would seem, we would need to copy those changes to our version of the file in modules and change it from there.

For example, in the DSpace 5.5 update, a file was changed in https://jira.duraspace.org/browse/DS-2893. That files, `dspace-xmlui-mirage2/src/main/webapp/styles/classic_mirage_color_scheme/_general.scss` is overlayed in our repository at `dspace/modules/xmlui-mirage2/src/main/webapp/themes/vtmirage2/styles/classic_mirage_color_scheme`. Do I need to copy that change to the file there?

"The DSpace project doesn't have a theme called vtmirage2 - that's our own making. So we're using an overlay, but the overlay actually adds to the project instead of replacing. Though, the files in vtmirage2 may, through another mechanism, replace and override the files in the mirage2 directory that you've identified.

The mirage2 based themes are structured a bit differently than other xmlui themes used to be, so I can't speak definitively without trying it or examining it. If you test after merging and our vtmirage2 theme doesn't have the behavior or style from the DSpace mirage2 change, and you want it to be there, then the file you've identified seems like the correct place to make the change. It might be worth testing, first, though, before you do that."

### Check for files that have changed in latest point release
Get old_commit #
```
git checkout vt_5_x_dev
git log
```
Get new_commit #

```
git checkout add_5_5
git log
```
Get list of files that have changed
```
git diff --name-only old_commit new_commit
```
In BBEdit, copy and past the list of files to remove pom.xml files from the list
```  
find: ^.*/pom\.xml\r  
replace:   
settings: selection only, grep
```  
Get list of files in modules/
```
cd dspace/modules
find ./*/src -type f ! -name ".gitignore"
```
Compare this list of files in modules/ to the first list of changes. Copy changes from the changed point release files into the respective files in modules/.

## Package and test

Follow the instructions in the [Making Changes on the Local Development Environment](https://github.com/VTUL/vtechworks/wiki/3.-Making-changes-on-the-local-development-environment) document for building DSpace and deploying it to your Local Development Environment.

For ideas about what to test, you can look on [this page](https://github.com/VTUL/vtechworks/wiki/9.-Testing). Also pay attention to new features.


## Push the branch to GitHub
Now that the changes have been merged into your new branch and you have started testing on your local system, you can also push the new branch up to GitHub to make it easier for others to test.

```
git push --set-upstream origin add_5_4_changes
```

## Create a WIP pull request for the branch on GitHub
When testing is successful and the updates can be merged back into VTechWorks , create a pull request into the development branch per the standard procedure on GitHub.

The pull request can be marked with WIP in the title to indicate that it is a work in progress, and to request that it not be merged just yet.