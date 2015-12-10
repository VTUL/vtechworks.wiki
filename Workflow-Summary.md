## Workflow

New VTechWorks changes will be decided at sprint planning meetings. These changes will be committed to the source control system using a modified Git Flow workflow, pictured and described below.
 
<a href="https://raw.githubusercontent.com/wiki/VTUL/vtechworks/images/gitflow-model-vt-specific.001.png"><img src="images/gitflow-model-vt-specific.001.png" alt="VTechWorks Git Flow" /></a>

The main branch for development will be vt_5_x_dev. Use

- feature branches based on vt_5_x_dev to implement new features and changes that require feedback.
- [commits directly to vt_5_x_dev](3a.-Pushing-local-changes-to-GitHub) for simple configuration changes

Daily standup meetings will be held to discuss progress and issues. Every month during the third week of the month-long sprint, changes to the vt_5_x_dev branch will be deployed to the development server for testing in the third and fourth weeks. 

When it is nearly time for a release based on feature completeness and quality, a new release branch will be created based on the vt_5_x_dev called vt_5_x_pprd and the branch can be deployed to pre-production. Development for major features that are not part of the release can continue on feature branches, but the new release branch is only for fixing bugs related to the imminent release.

When the release is ready, it will be merged into the dspace-5_x branch, tagged with a release name, and deployed to production. This release will then be merged back into the vt_5_x_dev branch.

Occasionally, there may be a need to deploy hot fixes to production in between releases. A branch will be created based on the dspace-5_x branch (because the last commit holds the latest production version) and then merged into the dspace-5_x branch for deployment, and then merged into the pending release branch, or the vt_5_x_dev branch if there is no current release branch.




