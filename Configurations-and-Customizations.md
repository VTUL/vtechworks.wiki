### This page lists all configuration settings and theme customizations for VTechWorks versions 3 & 4  
We will evaluate these to see if we can recreate them. We will also probably split this page up into at least two separate pages later, one for system configurations (such as the added filters to the Advanced search) and one for theme customizations (such as new links on the home page). 

* Email text in /config/email 
* Remove Authors facets from front page
* Added extra filters for Advanced Search 
* Add direct link to Advanced Search on home page
* Add link to off-campus sign-in on front page 
* Embed instruction video on front page
* Two versions of SWORD - v1.3 to support BioMed Central deposits, v2 because it's newer (Tomcat configuration)

Also see documentation of customizations in VTechWorks_DSpace 3 and 4 in the Redmine wiki, https://redmine.lib.vt.edu/projects/vtechworks-projects/wiki.

Partial list of VTechWorks customizations


* Present May 20, 2015
* Customization to force smaller thumbnail width in Mirage theme
* Allow all users to see statistics
* IP Authentication configuration for campus users, including the VPN address range
* Configuration - send locked item request to Gail McMillan
* Theme customization - Nathan’s contact information
* Theme customization - header/footer/logo/links
* Video playback
* Configuration - customized discovery search
*     remove author from homepage, add content-type facet browser after search,etc.
* Subtitle/caption support (only in use by 1 video at present)
* Theme - force Advanced Search link to appear even when Discovery search is enabled
* Configuration - creative commons licenses
* theme - left justify text in full item 
* theme - customized favicon
* configuration - change most appearances of “DSpace” to “VTechWorks”
* theme - minor customizations to Mirage theme
* PDF Thumbnail filter (a better filter is included with DSpace 5; may require ITS support to install)
* theme/configuration - display collection counts in theme
* configuration - enable item level versioning
* Emails - customized email text
* Customized item importer to allow embargo date to be set on etds upon import (not sure if this feature is in use)
* Some customizations/configurations for LOCKSS/MetaArchive operation
* OAI configuration
* LOCKSS manifest file
* Configuration - allow more simultaneous database connections
* Configuration - metadata registry changes (should stay in place with upgrade)
* Configuration - filetype registry changes (should stay in place with upgrade)
 
Implemented previously but not present May 20, 2015
* Theme like old Virginia Tech website
* Expandable communities/collections list
* Video from Rebecca embedded in theme: https://www.youtube.com/watch?v=0I3bklg8wz4
* Display HTML articles inline for VT news collection
* Display images inline for 4/16 collection
* Various customizations for computer science technical reports collection

### Configuration differences between vtlibans_dspace_4.x and vtlibans_dspace_5.x
* xmlui - new functionality in dspace_5.x
1. Batch import (dspace-xmlui/.../aspects/Administrative)
2. Item request and response (dspace-xmlui/.../aspects/ViewArtifacts/sitemap.xmap)
3. Added conditions when to show Author-Lookup button in the form (dspace-xmlui/.../webapp/thems/dri2xhtml-alt/core/)


