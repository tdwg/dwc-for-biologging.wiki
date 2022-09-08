_By [Peter Desmet](https://github.com/peterdesmet) (INBO)_

## Use case

Camera trap data formatted as a [Camtrap DP](https://tdwg.github.io/camtrap-dp/).

## Darwin Core recommendation

Deployments (of camera traps) are parent events, with observations (machine observations) as child events. No information about the parent event is provided other than its ID, meaning that data can be expressed in an Occurrence Core with one row per observation and `parentEventID` shared by all occurrences in a deployment. Sequence-based observations share an `eventID` per sequence, image-based observations share an `eventID` per image. The image(s) an observation is based on are provided in the [Audubon Media Description extension](https://rs.gbif.org/extension/ac/audubon_2020_10_06.xml), with a foreign key to the observation. Excluded are records that document blank or unclassified media, vehicles and observations of humans.

## Implementation

We recommend using the "camtraptor" R package, which was developed in collaboration with John Wieczorek and GBIF. Its [`write_dwc()`](https://inbo.github.io/camtraptor/reference/write_dwc.html) function automatically transforms a Camtrap DP to Darwin Core. A [`write_eml()`](https://inbo.github.io/camtraptor/reference/write_eml.html) function is also available.

For transformations outside of R, use and adapt the [SQL](https://github.com/inbo/camtraptor/tree/main/inst/sql) used by the function.

## Example

_MICA - Muskrat and coypu camera trap observations in Belgium, the Netherlands and Germany_ is a camera trap dataset published by the Research Institute for Nature and Forest (INBO). The original dataset contains over 1k deployments, 2.5M media and 129k observations (many not of animals).

- [Derived Darwin Core dataset](https://ipt.inbo.be/resource?r=mica-agouti-occurrences), created with the camtraptor R package `write_dwc()` and `write_eml()` function.
- [Dataset on GBIF](https://www.gbif.org/dataset/8a5cbaec-2839-4471-9e1d-98df301095dd)