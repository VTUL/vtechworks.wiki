### This page lists all configuration settings 
Configurations = DSpace assumes the code will be changed and provides support for the change

Customizations = DSpace does not assume the code will be changed

Also see documentation of customizations in VTechWorks_DSpace 3 and 4 in the Redmine wiki, https://redmine.lib.vt.edu/projects/vtechworks-projects/wiki.

#### Files in the /dspace/config folder that changed from 4.x to 5.x 
##### Files in /config/
######[Diff]
1. /dspace.cfg (_Configuration differences between 5.x and 4.x. Differences: assetstore, media filter and format filter, XSLTDisseminationCrosswalk, DSpaceAIPDisseminator, DSpaceMETSDisseminator, DSpaceAIPIngester, DSpaceMETSIngester, "event.dispatcher.default.consumers", doi, rdf, authority consumer, ORCID authority control, Mirage2 theme, "xmlui.bundle.upload", "xmlui.google.analytics.key", "request.item.helpdesk.override"_)
2. /input-forms.xml (_Hints for metadata fields input slightly different. Differences: "dc.contributor.author", "dc.title.alternative", "dc.date.issued", "dc.identifier", "dc.language.iso", "dc.subject", "dc.description.abstract", "dc.description.sponsorship"_)
3. /launcher.xml (_5.x version add new commands: "database", "index-authority", "rdfizer", "solr-export-statistics", "solr-import-statistics", "solr-reindex-statistics", "validate-date"; 5.x version removed commands: "test-database", "setup-database", "clean-database"_)
4. /news-xmlui.xml (_Content of DIV - "file.news.div.news" is different between 5.x and 4.x version_)
5. /xmlui.xconf (_5.x version used "Atmire Mirage2 Theme" theme_)

##### Files in /config/email/ -- configures texts of emails to users  
######[Diff]
#######(_Slight differences. 5.x version used "VTechWorks" while 4.x version used "DSpace"_)
1. /bte_batch_import_error
2. /bte_batch_import_success
3. /doi_maintenance_error
4. /internal_error

#######(_Content differences between 5.x and 4.x_)
5. /change_password
6. /export_error
7. /export_success
8. /register
9. /submit_archive
10. /submit_reject
11. /submit_task
12. /subscription
13. /suggest 

##### Files in /config/crosswalks/
######[New]
1. /oai/metadataFormats/junii2.xsl (_5.x version: new added file. Specifies values for metadata field_)
2. /oai/XOAIConfiguration.xsd (_5.x version: new added file_)
3. /DIM2EZID.xsl (_5.x version: new added file. Converts metadata from DSpace Intermediat Format (DIM) into
metadata following the DataCite Schema for the Publication and Citation of Research Data_)

######[Diff]
1. /oai/metadataFormats/mets.xsl (_Slight changes in values of metadata fields "dc.contributor" and "dc.date.available"_)
2. /oai/xoai.xml (_5.x version: lacked Driver filters, OpenAIRE filter, oai LOCKSS format. Added junii2 format_)
3. /google-metadata.properties (_5.x version: modified "google.citation_authors" to "google.citation_author"_)
4. /xhtml-head-item.properties (_5.x version: schema declaration modification, corrected the declaration of "dc.rights" to "DC.rights", while 4.x version is "DC.relation"_)

######[Del]
1. /oai/metadataFormats/oai_lockss.xsl (_5.x version: lacked oai lockss_)

##### Files in /config/modules/
######[New]
1. /rdf (_5.x version: new added folder. Metadata rdf mapping_)
2. /rdf.cfg (_5.x version: new added file. Config SPARQL endpoint, RDF conversion, etc._)
3. /altmetrics.cfg (_5.x version: new added file. Impact metrics display configurations_)
4. /authentication-cas.cfg (_5.x version: new added file. CAS anthentication configurations_)
5. /disseminate-citation.cfg (_5.x verion: new added file. Citation relevant configuration, but this configuration is not enabled yet_)
6. /google-analytics.cfg (_5.x version: new added file. Used to config google statistics_)
7. /solrauthority.cfg (_5.x version: new added file. Solr authority configuration, but this configuration is not enabled yet_)

######[Diff]
1. /authentication-ip.cfg (_5.x version add a bunch of IPs compared to 4.x version_)
2. /authentication-shibboleth.cfg (_5.x version corrected "sword.compatability" to "sword.compatibility"_)
3. /bulkedit.cfg (_Bulk metadata editor settings differences. "gui-item-limit" - a hard limit of the number of items allowed to be edited in one go in the UI is different, 5.x version is "1000" while 4.x version is "200"_)
4. /usage-statistics.cfg (_Configuration differences for "authorization.admin.usage": 5.x version is "true" while 4.x version is "false"_)

##### Files in /config/registries/
######[New]
1. /eperson-types.xml (_5.x version: new added file. Added eperson metadata_)

######[Diff]
1. /dublin-core-types.xml (_Initial contents for Dublin Core type registry configuration: 5.x version added "dc.provenance" and "dc.rights"_)

##### Files in /config/spiders/
######[Diff]
1. /agents/example (_5.x version: example spider filter changed_)

##### Files in /config/spring/
######[New]
1. /api/item-marking.xml (_5.x version: new added file. Configuration of how to marke items_)
2. /api/orcid-authority-services.xml (_5.x version: ORCID authority control configurations_)

######[Diff]
1. /api/discovery.xml (_Significant differences between 5.x version and 4.x version, configurations for discovery: 5.x versions lacked lots of search filters_)
2. /api/discovery-solr.xml (_5.x version added "MultiFormatDateParser" in this configuration file_)
3. /api/identifier-service.xml (_EZID properties are differerent between 5.x and 4.x version_)

#### Files in the /dspace/dspace-xmlui/ folder that changed from 4.x to 5.x 
######[Diff]
1. /aspects/Administrative (5.x version new added functionality: batch import)
2. /aspects/ViewArtifacts/sitemap.xmap (5.x version new added functionality: item request and response)
3. /dri2xhtml-alt/core/forms.xsl (5.x version: added conditions when to show Author-Lookup button in the form) 


#### General Configurations 

* Configuration - allow more simultaneous database connections
* Configuration - metadata registry changes (should stay in place with upgrade)
* Configuration - filetype registry changes (should stay in place with upgrade)
* Some customizations/configurations for LOCKSS/MetaArchive operation
* OAI configuration
* LOCKSS manifest file
* PDF Thumbnail filter (a better filter is included with DSpace 5; may require ITS support to install)
* theme/configuration - display collection counts in theme
* configuration - enable item level versioning
* Emails - customized email text
* configuration - change most appearances of “DSpace” to “VTechWorks”
* Configuration - creative commons licenses
* IP Authentication configuration for campus users, including the VPN address range
* Configuration - send locked item request to Gail McMillan
* Configuration - customized discovery search
* Edit email texts in /config/email 
* Remove Authors and Subjects facets from front page
* Add extra filters for Advanced Search 