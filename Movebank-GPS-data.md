_By [Peter Desmet](https://github.com/peterdesmet) (INBO) and [Sarah Davidson](https://github.com/sarahcd) (Movebank)_

## Use case

Animal GPS tracking data formatted in the [Movebank Attribute Dictionary](https://www.movebank.org/cms/movebank-content/movebank-attribute-dictionary).

## Darwin Core recommendation

Deployments (animal+tag associations) are parent events, with tag attachment (a human observation) and GPS positions (machine observations) as child events. The parent event itself does not contain any information other than an ID, meaning that data can be expressed in an Occurrence Core with one row per observation and `parentEventID` shared by all occurrences in a deployment.

## Implementation

We recommend using the "movepub" R package, which was developed in collaboration with Movebank and GBIF. Its [`write_dwc()`](https://inbo.github.io/movepub/reference/write_dwc.html) function automatically transforms (Frictionless) Movebank data to Darwin Core and EML (see also [tutorial](https://inbo.github.io/movepub/articles/movepub.html)).

For transformations outside of R, use and adapt the [SQL](https://github.com/inbo/movepub/blob/main/inst/sql/dwc_occurrence.sql) used by the function.

## Example

_O_ASSEN - Eurasian oystercatchers (Haematopus ostralegus, Haematopodidae) breeding in Assen (the Netherlands)_ is a bird tracking dataset published by the Research Institute for Nature and Forest (INBO). The original dataset contains reference, GPS and acceleration data for 6 individuals.

- [Original dataset](https://doi.org/10.5281/zenodo.5653310), published as a Frictionless Data Package
- [Derived Darwin Core dataset](https://ipt.inbo.be/resource?r=o_assen), created with the movepub R package `write_dwc()` function
- [Dataset on GBIF](https://www.gbif.org/dataset/226421f2-1d29-4950-901c-aba9d0e8f2bc)
- [Dataset on OBIS](https://obis.org/dataset/550b4cc1-c40d-4070-a0cb-26e010eca9d4)