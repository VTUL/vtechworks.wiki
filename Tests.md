### This page lists tests to run on new release candidates of VTechWorks
See also the DSpace "Testathon" pages for tests to run on particular versions of DSpace: https://wiki.duraspace.org/display/DSPACE/Testathon 

# Definitions 
See also DSpace Item State Definitions at https://wiki.duraspace.org/display/DSDOC5x/DSpace+Item+State+Definitions 

* Embargoed item - an item whose metadata is public, but which has one or more files that will not be released for public view until a particular time.  

Note that this differs from the definition of embargoed ETDs used by the Graduate School and ETD-db. Neither the metadata or files of embargoed ETDs are viewable. Most embargoed ETDs have not been loaded to VTechWorks. The few embargoed ETDs in VTechWorks are in withdrawn status. (see below).

* Restricted item - an item whose metadata is public, but which has one or more files that can only be viewed on the Virginia Tech campus

* Withdrawn item - a deleted item, in theory restorable, not visible to anyone but administrators

* Private item - an item that is not discoverable by users but is available through backend services such as OAI-PMH and the REST API. 

# Tests

* Check email addresses in all config/emails
* Fix DSpace messages to say VTechWorks
* Submission license is dspace default, and not VTechWorks custom
* View collection counts
* Check that text on home page is correct
* Check that VT favicon appears
* Check display of Unicode characters
* Use Advanced Search from home page
* Filter by multiple fields from Advanced Search filters
* Check that listed facets are as desired
* Remove "Select a community to browse its collections" from home page
* Check that Google Analytics is enabled
* Check on whether statistics are available on home page
* Make sure that search results are highlighted
* Register a new account
* Retrieve lost password
* Creating a community/collection
* Adding a user to a community/collection
* Display of long Item file name
* Check full item record page to ensure that long abstracts don't cause disordered layout.
* Upload a batch through the web interface
* Claim task in workflow
* Submit with submission approval workflow
* Test OAI-PMH harvesting
* Check that home page links to university and libraries home pages
* Check to see that thumbnails are showing
* Submit an item through web interface
* Do batch upload through command line
* Check that all CC-license options are available in item submission through interface
* Upload a new version to an existing item
* Add metadata-only item without file
* Log in as Admin and create a group
* Log in as Admin and create an e-person
* Log in as Admin and add an e-person to a group
* Log in as Admin and edit an item
* Log in as Admin ad  remove file from existing item
* Check that theme passes accessibility standards - run through http://wave.webaim.org/ 
* Test basic search
* Test advanced search with filter(s), sort search results, limited to a collection
* Test browse
* Test browse by facets



