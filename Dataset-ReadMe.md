# Motivation For Project

Climate change is driving rapid changes in our biosphere on local and global scales. Our capacity to understand these shifts relies entirely upon two critical things: long-term biological and environmental observations, and an ability to discover and access them. Species Occurrence records are foundational to understanding biodiversity in ecosystems and help researchers track adaptation and the effects of climate change. Knowledge bases that gather observations from around the world including species, location and time of the event provide a more complete picture of historical and geographic changes in biodiversity. Not surprisingly, observations from the past recorded on paper are often missing from these knowledge bases because they are hard to come by. Libraries up and down the Pacific coast hold collections of undergraduate student papers with observations of marine plants and animals “hidden” in the text. Reading and extracting those observations by hand is an effort libraries cannot afford to undertake.

The goal of this project is to employ natural language processing, machine learning, and data visualization to amplify the work of librarians in identifying and verifying these observations.

There are four key steps to the effort:
1. Extract scientifically relevant entities from the corpus
* Species occurrences (taxon/species + location (lat/lon) + date)
* Keywords: most distinctive words, most frequent words, perhaps other entity sets TBD
* Location(s) (named; “Hopkins Beach”, “Fisherman’s Cove”)
* Habitat type(s) (e.g., “subtidal”)
2. Link these entities to authorities and draw information into the app from those sources to provide context for validation.
3. Visualize the data spatially and temporally as part of validation. Where are observations located? What year?
4. Serve the metadata to relevant aggregators, e.g., the Global Biodiversity Information Facility | GBIF.

# Data Sources 

The data sources for this project include library collections, and entity sets from the literature and the United States Geological Survey (USGS), and a marine species database from the World Register of Marine Species. We provide more information on these data sources in the sections below. The undergraduate student research papers used in this project were assembled from several marine field research stations, with the potential for thousands more papers once the collections have been fully digitized (see Table 1). These papers were created annually, over several decades, as the capstone project for students taking an applied research course at their respective research station. 

| Institution| Approx. papers | Date Range| 
| --- |:---:| :---:|
| Bamfield Marine Sciences Centre (consortium)* | 5,300 papers | 1973 - present |
| Friday Harbor Labs/ Univ. of Washington*	| 5,000 papers | 1946 - present |
| Hatfield Marine Science Center / Oregon State Univ.*| 400 papers | 1967 - present |
| Bodega Marine Laboratory / UC Davis*| 3,800 papers | 1928 - present |
| Moss Landing Marine Labs / CSU (consortium)*| 630 theses | 1999 - present |
| UC Berkeley (research conducted at Hopkins) | 239 papers | 1947 - 1952 |
| **Hopkins Marine Station / Stanford University* | 746 papers | 1963 - 2011** |
| Wrigley Marine Science Center / USC, UCLA | 300 papers | 1970s - 2000 |

_Table 1. A list of project partners in the Data Over Decades project, with an approximate number of papers at each site. Partners who provided papers for the Species Occurrence project sprint are denoted by an (*)._

[Google Map of library partners in the Data Over Decades project.](https://www.google.com/maps/d/u/0/edit?mid=1GAiOpYgy7YF0PdFR8m-wl1mOtJOhWdUx&usp=sharing)

Student papers, locations, habitat, species: [SPOC Drive](https://drive.google.com/drive/u/0/folders/1IeQODHCthjsqEbTyGEK0VbRmmutGwVe5)

# Data Inputs 
## Student Papers - Collection Description
The Stanford Species Occurrences project is part of a larger effort with librarian partners up and down the western coast of North America. We each hold large collections of student research reports that contain observations of environmental conditions, species, and populations recorded over a span of at least nine decades. As we seek funding to support the digitization and preservation of collections from partner institutions, the SPOC project explores the potential of computational methods to amplify the work of librarians in identifying and verifying species observations in student papers.

## Student Papers - From Paper to Digital
We partnered with the Stanford Libraries [Digital Production Group (DPG)](https://library.stanford.edu/research/digitization-services/labs/digital-production-group) to scan all of the Hopkins Marine Station student papers. The DPG is staffed by highly skilled professional imaging specialists and student assistants, and they have well-established workflows for capturing and processing digital content, and accessioning it into the Stanford Digital Repository (SDR). Their scanning process generated, for each page, a high-resolution JPEG 2000, a text-searchable PDF, and a TEI XML file. They also generated a PDF of each full paper. These are all stored in SDR for preservation purposes. We are in the process of acquiring permission from the student authors to make their work available openly, but for now, the papers are available at the [citation-only](https://searchworks.stanford.edu/catalog?q=%22Hopkins+Marine+Station+student+papers+collection.%22&search_field=subject_terms) level. 

The following DPG staff contributed to the digitization and accessioning of the Hopkins Marine Station student papers: 
* Katharine Dimitruk
* Alexander Nguyen
* Laura Nguyen
* Linda Lam (supervisor)

## Student Papers - Processing from PDF to text
We used [GROBID](https://grobid.readthedocs.io/en/latest/) to process the text-searchable PDFs into TEI XML text files. "GROBID is a machine learning library for extracting, parsing and re-structuring raw documents such as PDF into structured XML/TEI encoded documents with a particular focus on technical and scientific publications." ([source](https://grobid.readthedocs.io/en/latest/Introduction/)). We did not do any training within GROBID to refine or improve the results, and based on some exploration of the parsing results, the project would benefit from some further work in this area. You can see some of the GROBID conversion results from student papers [here.](https://docs.google.com/spreadsheets/d/1gZNwFBXR-sf_D4_oAI1eqzY8QLFKKUlkdaLHSXs8lGs/edit?usp=sharing)

## Entities - Locations
We expect to find both named places ("Pacific Grove, CA") and local names ("Bird Rock") to come up in the student papers. To create an entity set of named places, we used lists from the U.S. Board on Geographic Names [Domestic Names Information System](https://www.usgs.gov/core-science-systems/ngp/board-on-geographic-names/download-gnis-data). We downloaded the files for California, Oregon and Washington, and then filtered the data to reduce the size of the entity set. We kept data for coastal counties only, and removed feature classes that were not likely to be coastal places. 

## Entities - Genus and species names
We used the full taxonomy from the [World Register of Marine Species](http://www.marinespecies.org/). 

**Citation**: [WoRMS Editorial Board](https://www.marinespecies.org/aphia.php?p=popup&name=citation) (2021). _World Register of Marine Species_. Available from [https://www.marinespecies.org](https://www.marinespecies.org/) at VLIZ. Accessed 2021-1-11. doi:10.14284/170

## Entities - Habitats
The COPIOUS project provides us with a corpus of habitats derived from 668 documents in the Biodiversity Heritage Library. 

**Citation**: Nguyen N, Gabud R, Ananiadou S (2019) COPIOUS: A gold standard corpus of named entities towards extracting species occurrence from biodiversity literature. Biodiversity Data Journal 7: e29626. [https://doi.org/10.3897/BDJ.7.e29626](https://doi.org/10.3897/BDJ.7.e29626)

## Entities - Time
GROBID can identify numbers formatted as dates in the text. If a date was found, it was recorded. If no specific date was mentioned in the text, the year of the course was used.  YYYY-MM-DD format.

## Has the dataset been used already? If so, where are the results so others can compare (e.g., links to published papers)?

Prior to this work, the only papers that had been openly available online were the papers from the [Friday Harbor Laboratories](https://digital.lib.washington.edu/researchworks/handle/1773/16338). Some of the papers were discoverable via online library catalogs at their respective institution, and some were not available at all. We are not aware of similar efforts to text-mine species occurrences from student research papers using AI (but maybe link to work on text mining theses?). There is a [project](https://doi.org/10.15468/cocfqh) with Aninta S G, Sudarma P (2019). Biodiverskripsi: Biodiversity Theses Database. Version 1.4. Tambora Muda Indonesia. Sampling event dataset https://doi.org/10.15468/cocfqh accessed via GBIF.org on 2021-03-24} with the same idea - using undergraduate student papers as sources of biodiversity data - but the work of extracting the observations was done by hand.

\subsection{\textbf{Who funded the creation of the dataset?}}

Digitization of the Hopkins Marine Station student papers was supported through a combination of internal project-based funding and unrestricted Miller Library gift funds. Development work was supported internally by allocating staff hours from the Digital Library Systems and Services and Access Services units in Stanford University Libraries.

\subsection{\textbf{Knowledge bases}}
In order to leverage existing (established? authoritative?) biodiversity data sources an initial review of data types and structures in several knowledge bases (databases for species occurrence, ontologies, taxonomies, and controlled vocabularies) was completed. A species occurrence, \textit{Batallaria attramentaria}, in the Hopkins Marine Station student papers was used as an example for comparing data (both taxonomic checklists and occurrences) about one species from various data sources (see Table 2, or have as appendix?). Knowledge bases that provide access to their data via a public application programming interface (API) were prioritized to address the need to query, retrieve, and share data.

The Global Biodiversity Information Facility (GBIF), an international network and data infrastructure, is a robust knowledge base that aggregates species data from multiple sources including the Catalogue of Life (COL), Integrated Taxonomic Information System (ITIS), World Register of Marine Species (WoRMS), World Register of Introduced Marine Species (WRiMS), and includes a list of shared global taxon identifiers for each species (sourced from Wikidata). In contrast to the structured and standardized data in the authoritative knowledge bases listed above, English Wikipedia species pages often employ different and more vernacular terminology in describing species and their habitats in the article text (which could be useful?). While each species page does display some structured data in an "infobox" (populated from Wikidata) representing the hierarchical taxonomic ranks the species belongs to, it is not yet determined to what extent the Wikipedia and Wikidata communities can be responsible for managing biodiversity-related data.

Further analysis is underway to inform potential data use for:
\begin{enumerate}
  \item Training data
  \item Verification
  \item Enriching occurrence data/visualization
  \item Linked data and the biodiversity "knowledge graph"
\end{enumerate}




### notes
Note here what is stripped out of the XML.
Tables are where a lot of the S.O. occurs. 

For each XML file (via GROBID) the divs are enumerated. Only divs that include at least one species occurrence are kept. 

# What knowledge bases might we use for 1. Training data, 2. Verification, 3. Enriching occurrence data/visualization?

[Overview of data types](https://docs.google.com/spreadsheets/d/1FwuCOm0Sq0HaauaQazn2bcgb1_xV0bGb2IJ10yqw2jk/edit?usp=sharing)
(based on example S.O. _Batillaria attramentaria_ from the Hopkins student papers)

*  [GBIF Backbone Taxonomy](https://www.gbif.org/)
   * [GBIF API](https://www.gbif.org/developer/summary)
   * Wikidata identifier: [GBIF Taxon ID](https://www.wikidata.org/wiki/Property:P846)
*  [Catalogue of Life](https://www.catalogueoflife.org/)
   * [COL API](https://www.catalogueoflife.org/about/colusage#col-api)
*  [World Register of Marine Species](http://www.marinespecies.org/)
   * [Web services API](http://www.marinespecies.org/aphia.php?p=webservice)
   * [WoRMS Taxon match tool](http://www.marinespecies.org/aphia.php?p=match)
   * [LifeWatch match tool](https://www.lifewatch.be/data-services/)
   * Wikidata identifier: [WoRMS-ID for taxa](https://www.wikidata.org/wiki/Property:P850)
*  [Integrated Taxonomic Information System (ITIS)](https://www.itis.gov/)
   * [ITIS Web services](https://www.itis.gov/ws_description.html)
   * Wikidata identifier: [ITIS TSN](https://www.wikidata.org/wiki/Property:P815)
*  [International Barcode of Life project (iBOL)](https://ibol.org/) Barcode Index Numbers (BINs)
   * [Public Data API](http://www.boldsystems.org/index.php/resources/api?type=webservices)
   * Wikidata identifier: [BOLD Systems taxon ID](https://www.wikidata.org/wiki/Property:P3606)
*  [English Wikipedia - Species Pages](https://www.gbif.org/dataset/cbb6498e-8927-405a-916b-576d00a6289b)(GBIF dataset: Species pages extracted from the $LANG Wikipedia article XML dump from $DATE)
   * [API:query](https://www.mediawiki.org/wiki/API:Query) (module allows you to fetch information about a wiki and the data stored in it, such as the wikitext of a particular page, the links and categories of a set of pages, or the token you need to change wiki content)
   * [API:Main page](https://www.mediawiki.org/wiki/API:Main_page)
*  [World Register of Introduced Marine Species (WRiMS)](http://www.marinespecies.org/introduced/index.php)
   * No public API? Looks like only manual search and editing.
*  [Global Register of Introduced and Invasive Species - United States of America (Contiguous)](http://www.griis.org/about.php)
   * GRIIS checklists can be downloaded; they link out to the GBIF API.
*  [Global Invasive Species Database](http://www.iucngisd.org/gisd/)
   * GISD is reliant on GRIIS database; web services are being developed.
*  [Marine Invaders of the NE Pacific](http://marineinvaders.myspecies.info/)
   * No public API; potential export of data via Scratchpads?







