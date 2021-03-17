# What is our data output Phase 1?

A spreadsheet list of observations formatted appropriately to load into GBIF via [VertNet](http://portal.vertnet.org/publishers) with Hopkins Marine Station as publisher. 
This suggests that each institution that uses the tool would output to a template spreadsheet and each would upload to GBIF under their own name.

# Processing the Student Papers
Amanda has been checking the GROBID results of student papers and [shares observations here.](https://docs.google.com/spreadsheets/d/1gZNwFBXR-sf_D4_oAI1eqzY8QLFKKUlkdaLHSXs8lGs/edit?usp=sharing)

Jeremy reports that out of the 462 PDFs that were not converted by GROBID, 75 had corrupted PDFs while the other 387 look like (from doing a random check) to be PDFs with images for text. 
75 - All but one of the corrupted files are from FHL. They are not PDF but an HTML file that indicates the file is not available for download - an artifact of the web scraping process when papers are restricted.
387 - These need to be OCR'd - Amanda will run through FineReader

Note here what is stripped out of the XML.
Tables are where a lot of the S.O. occurs. 

For each XML file (via GROBID) the divs are enumerated. Only divs that include at least one species occurrence are kept. 


# What knowledge bases might we use for 1. Training data, 2. Verification, 3. Enriching occurrence data/visualization?

habitat - source vocabulary is COPIOUS
location - Filtered - US Board on Geographic Names. Oregon/
taxon/species - WoRMS - Pacific Ocean? Can't limit it. 
time - ? Year or full date. 

One of the S.O. from the Hopkins student papers was _Batillaria attramentaria_ 

*  GBIF Backbone Taxonomy
*  Catalogue of Life
*  World Register of Marine Species
*  Integrated Taxonomic Information System (ITIS)
*  International Barcode of Life project (iBOL) Barcode Index Numbers (BINs)
*  English Wikipedia - Species Pages
*  World Register of Introduced Marine Species (WRiMS)
*  Global Register of Introduced and Invasive Species - United States of America (Contiguous)
*  Global Invasive Species Database
*  Marine Invaders of the NE Pacific







