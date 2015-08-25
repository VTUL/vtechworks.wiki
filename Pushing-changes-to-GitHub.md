## Push changes you've made on your local development environment to GitHub and the development server

Keep in mind that it makes sense to group related changes into separate commits. For example, if you've made a few changes to ORCID-related text in the interface and a few changes to the underlying code of the ORCID module, the interface changes should be staged in at least one separate commit from the code changes.

If tests on your local development environment were successful, go to the directory vtlibans_dspace/dspace on your local host and issue the following commands:
```
git status [Shows information about changes to your local repository]
git add --all [Adds all changes you've made to a staging queue; you can also add only selected changes by adding the name of the changed file, e.g., 'git add selected_filename']
git status [This will let you see what is about to be committed] 
git commit -m "Write your commit message here" [Records all your staged changes locally and adds an explanatory message about what your changes are for]
```

To add your commits to the dspace_5-x branch, you can push to the GitHub repo with one command: 

```
git push

```

As of now, code committed to the GitHub repository will be manually deployed to the development server at http://vtechworks.dev.lib.vt.edu by Francis, occasionally or when we ask.

See [Pro Git](https://git-scm.com/book/en/v2) for more help with git. 

* [git status](https://git-scm.com/docs/git-status) 
* [git add](https://git-scm.com/docs/git-add)
* [git commit](https://git-scm.com/docs/git-commit)
* [git push](https://git-scm.com/docs/git-push)

See also the simpler git explanations at Atlassian's git tutorials: 

* [Git - Branches](https://www.atlassian.com/git/tutorials/using-branches)
