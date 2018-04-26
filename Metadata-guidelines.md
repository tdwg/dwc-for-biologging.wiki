# EML Minimum Requirements

| term | [OBIS](http://www.iobis.org/manual/eml/)  | [GBIF](https://www.gbif.org/data-quality-requirements-occurrences) |
| ------------- | ------------- | ------------- |
| title  | required | required | 
| citation  | required  | strongly recommended |
| contact (Creator, Metadata Provider, Contact) | required | required
| abstract| required |
| description | | required
| publishing organization ||	required
| type || required
| licence || required
| basis of record || required

# Strongly Recommended for Biologging
* keywordSet
* coverage (geographic / taxonomic / general)
* project (title, identifier, funding, studyAreaDescription, designDescription)
* methods 

## Keywords
It's intended that keywords will be associated with each of the use cases outlined in this wiki.
Recommendation to use Tracking Tags NERC code category: 
http://vocab.nerc.ac.uk/collection/L05/current/TRTG/  

## Sampling Description
To describe the methods of the study, the Darwin Core field samplingProtocol should be populated with a single link to a published description. This link should also be added to the samplingDescription field in **method**.
If no such publication exists, use the free text fields in method (methodStep, sampling, studyExtent, samplingDescription) to describe the study.