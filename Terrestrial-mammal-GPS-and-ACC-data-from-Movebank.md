To be completed by @sarahcd.

# Introduction

This dataset is a subset of GPS and acceleration data from collared mammals described in [Mahoney and Young (2016)](http://dx.doi.org/10.1111/2041-210X.12658) Uncovering behavioural states from animal activity and site fidelity patterns. Methods in Ecology and Evolution 8(2): 174–183. The data are stored on Movebank in the study ["Site fidelity in cougars and coyotes, Utah/Idaho USA (data from Mahoney et al. 2016)"](https://www.movebank.org/panel_embedded_movebank_webapp?gwt_fragment=page=studies,path=study193545363) and have been published in the Movebank Data Repository with DOI [10.5441/001/1.7d8301h2](http://dx.doi.org/10.5441/001/1.7d8301h2).

# Why this use case?

[Movebank](https://www.movebank.org) stores a large range of tracking and other bio-logging data that in a shared format, offering good test cases for bio-logging data in Darwin Core (DwC). The datasets in the [Movebank Data Repository](https://www.movebank.org/node/15294) have been reviewed for quality and completeness and are published with CC0 licenses, making them appropriate for testing proposed DwC archive formats and sharing publicly. Further, we have the goal to make these published datasets discoverable in GBIF, so we can make use of the format once it is defined. 

I selected the Mahoney et al. (2016) dataset because it includes a variety of common features of bio-logging datasets that should be supported by the DwC and will require discussion:
- measurements from location sensors (GPS) and other bio-logging sensors (acc, temp)
- measurements taken at the same (temp) and different (acc) times as the location fixes
- redeployments (here 2 collars on one animal at different times)
- deployment-, tag- and animal-specific information

# Status
The current version of the dataset in OBIS-ENV-DATA DwC archive format, and referred to in outstanding issues, is at 
[https://www.dropbox.com/sh/yme2zwhi5bhu17c/AADGftOLPapfjj_TaEA3_EC5a?dl=0](https://www.dropbox.com/sh/yme2zwhi5bhu17c/AADGftOLPapfjj_TaEA3_EC5a?dl=0)

The original data can be downloaded from the repository (DOI [10.5441/001/1.7d8301h2](http://dx.doi.org/10.5441/001/1.7d8301h2)) (3 data files as csv and 1 readme text file). The DwC example includes a subset of 3 deployments from this dataset.

Current issues in this GitHub repository describe several improvements yet to be made to the example, so I've posted the links here to illustrate in the meantime.