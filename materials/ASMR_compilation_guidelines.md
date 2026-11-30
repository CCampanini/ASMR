# ASMR COMPILATION GUIDELINES



## OVERVIEW



ASMR metadata template contains 185 fields. Each field corresponds to a term in ASMR schema where its definition, requirement level, and comments for its compilation are provided.

Users can access the original schema coded in LinkML here: https://github.com/CCampanini/ASMR/blob/main/Schema/asmr\_adaptable\_standardized\_methods\_reporting.yaml. 

The schema was also converted readability into a table format with a tsv file for each category so that each TSV file in the schema correspond to a TSV file in the metadata template: https://github.com/CCampanini/ASMR/tree/main/materials. 



N.B. ASMR template was designed to annotate marine fieldwork, especially visual-based marine surveys. The list is not exhaustive and can be enriched according to the necessity of the metadata provider. If modification to the original template are applied, users are invited to indicate them explicitly.



## METADATA COMPILATION



The metadata template consists of separated TSV files that reflect schema categories to ease interpretation and fasten compilation, with the exception of the category “Scope” which has been split into 3 files: spatialScope.tsv, taxonomicScope.tsv, and organismalScope.tsv. Of the 183 terms defined in ASMR schema and reported in the template, only 27 are required.



##### Sampling design and hierarchies



For the compilation of the event table (event.tsv), the creation of eventID and representation of hierarchical sampling design, the approach based on DwC-A and implemented by OBIS is recommended. Users can find detailed instructions in OBIS Manual for the compilation of the Event table (https://manual.obis.org/format\_event.html) and the following tutorials:

* How to construct eventIDs - OBIS tutorial https://www.youtube.com/watch?v=Upt6LPJ0Bn8\&list=PLlgUwSvpCFS4TS7ZN0fhByj\_3EBZ5lXbF\&index=1
* How to create and format the Event table for Darwin Core - OBIS tutorial https://www.youtube.com/watch?v=jyy6QO\_p7v8\&list=PLlgUwSvpCFS4TS7ZN0fhByj\_3EBZ5lXbF\&index=4



Very often in marine fieldwork research more than one protocol with different targets may be conducted at the same time or during the same expedition.  When compiling ASMR metadata table, in the Methods table, each protocol can be associated with one or more events by compiling the column eventID. For the Materials, Material sample, and Digital sample files, metadata providers should fill one row per protocol specifying the protocol by compiling the column protocolID. This recommendation accounts for the fact that field values may differ among protocols. In case the same dwc:protocol was adopted during more than one dwc:event, the association of each row to a single dwc:protocol rather than a single dwc:event reduces the redundancy in compilation, while retaining the information as each dwc:protocol is associated to one or more dwc:event in the Method table. Users can access an example of compilation of a multi-protocol field expedition, presented as a use case in the section Field testing, in the materials in the repository (https://github.com/CCampanini/ASMR/tree/main/Use\_cases/field\_testing).



##### Controlled vocabularies and classification schemes

As a best practice to favor harmonization in the compilation of ASMR, the use of controlled vocabularies or classification schemes is recommended and suggestions for some terms are provided in the linkml:comments property of each term of the schema. When adopting a hierarchical classification scheme, the best practice would be to pick the higher resolution level possible as it would be always possible to retrieve coarser levels for a posteriori data aggregation.

For fields that specify the unit of measure (e.g. eco:totalAreaSampledUnit or asmr: excludedSamplingEffortUnit), the recommended semantic source is the QUDT ontology for its wide coverage of the units adopted in the biological and environmental field.

For ASMR terms related to the geological context (i.e. asmr:geomorphologicalContext, asmr:physiographicalContext), for which the use of the controlled vocabularies derived from the classification scheme by the International Seabed Geomorphology Mapping Working Group (ISGM) are recommended (Nanson et al., 2026). 

In the compilation of the location context, with respect to the geological and biological description (habitat/biotope, association), it is recommended to adopt a standardized classification scheme depending on the resolution level / aim of the study and/or the location of the study considering that currently available classification schemes are mostly regional. 



##### Missing value reporting

Users should avoid leaving blank fields users use the terms specified in Table 4 to report missing values to avoid ambiguities and misinterpretation. Thanks to the division of the template in multiple files, if all values are missing for a whole category, e.g. if fieldwork did not imply the collection of digital sample, the dedicated TSV file can be easily compiled by filling each field with “Not collected”.



## METADATA STORAGE 



Metadata should be stored in non-proprietary formats, e.g. TSV or CSV to ensure accessibility and machine-readability. Additionally, we recommend following a common file naming pattern for consistency across datasets with metadata structured following ASMR. Each metadata file should be named by adding the projectID at the beginning of original file name of the template, e.g. the compiled version ASMR\_methods.tsv of a project whose projectID is ChAIMar should be ChAlMar ChAlMar\_ASMR\_methods.tsv (see use cases as an example).



Scientists who have filled in the ASMR template to create their own ASMR metadata should ensure that these metadata are made available as part of the data they publish, not only as part of their scientific publication. How this can be done will depend on the repository chosen to publish the data. For those that allow the upload of multiple data files, the metadata tables (in TSV format) can simply be included as part of the data package. For those that require specific data formats and do not accommodate adding extra (TSV) files, we suggest (1) where those data formats can accommodate (some of) the entries in the checklists, those metadata should be added into the data before submitting them; for example, the DarwinCore Archive standard used by OBIS and GBIF can accommodate many of the ASMR fields in their occurrence and event cores, and the EMOF and DNA extensions. (2) the ASMR metadata tables, as well as any other related data or metadata, can be published in another repository and that link (DOI or URL) can be added to the metadata record of the published, standardised  data (e.g. as “related data or documentation”).

