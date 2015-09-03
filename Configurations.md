### This page lists all configuration settings 

Also see documentation of customizations in VTechWorks_DSpace 3 and 4 in the Redmine wiki, https://redmine.lib.vt.edu/projects/vtechworks-projects/wiki.

#### Files in the /dspace/config folder that changed from 4.x to 5.x 

##### All files in /config/email/ -- configures texts of emails to users  
1. [Diff] 1) /bte_batch_import_error; 2) /bte_batch_import_success (_test differences. 5.x version used "VTechWorks", while 4.x version used "DSpace"_)
2. [Diff]

##### Files in /config/crosswalks/
1. [New] /oai/metadataFormats/junii2.xsl (_New added file, specifies values for metadata field_)
2. [Diff] /oai/metadataFormats/mets.xsl (_Slight changes in values of metadata fields "dc.contributor" and "dc.date.available"_)
3. [Del] /oai/metadataFormats/oai_lockss.xsl (_5.x version: lacked oai lockss_)
4. [Diff] /oai/xoai.xml (_5.x version: lacked Driver filters, OpenAIRE filter, oai LOCKSS format. Added junii2 format_)
5. [New] /oai/XOAIConfiguration.xsd (_5.x version: new added_)
6. [New] /DIM2EZID.xsl (_5.x version: new added, converts metadata from DSpace Intermediat Format (DIM) into
metadata following the DataCite Schema for the Publication and Citation of Research Data_)
7. [Diff] /google-metadata.properties (_5.x version: modified "google.citation_authors" to "google.citation_author"_)
8. [Diff] /xhtml-head-item.properties (_5.x version: schema declaration modification, corrected the declaration of "dc.rights" to "DC.rights", while 4.x version is "DC.relation"_)



#### Files in the /dspace/dspace-xmlui/ folder that changed from 4.x to 5.x 

1. Batch import  (/aspects/Administrative)
2. Item request and response  (/aspects/ViewArtifacts/sitemap.xmap)
3. Added conditions when to show Author-Lookup button in the form  (/dri2xhtml-alt/core/) 