# Occurrence Core/Extension 

Term | Status
--- | :---
[basisOfRecord](#basisofrecord) | Required
[occurrenceID](#occurrenceid) | Required
[organismID](#organismid) | Required
[eventDate](#eventdate) | Required
[decimalLatitude & decimalLongitude](#decimallatitude--decimallongitude) | Required
[geodeticDatum](#geodeticdatum) | Required
[scientificName](#scientificname) | Required
[eventID](#eventid) | Strongly recommended
[samplingProtocol](#samplingprotocol) | Strongly recommended
[kingdom](#kingdom) | Strongly recommended
[taxonRank](#taxonrank) | Strongly recommended
[coordinateUncertaintyInMeters](#coordinateuncertaintyinmeters) | Share if available

### basisOfRecord
### occurrenceID
### organismID
### eventDate
EventDate: Must be ISO-8601 compliant, without omitting any known values, with precision preferably up to the second or millisecond. Timezone is required. Time ranges should be represented by full datetimes with time zone in both halves of the range.
### decimalLatitude & decimalLongitude
### geodeticDatum
GeodeticDatum: EPSG:4326 recommended 
### scientificName
### eventID
### samplingProtocol
samplingProtocol must contain a doi or url to published protocol - no free text- or could link to sensorML with a single record that designates the tagging of the animal as basisOfRecord:HumanObservation to delineate the point in time that the animal was in hand. Future detections of the animal by stations will be designated basisOfRecord:MachineObservation.

### kingdom
### taxonRank
### coordinateUncertaintyInMeters
coordinateUncertaintyInMeters important to include - yes but never have that information, no way to make an educated guess about the upper limit because of the environmental variables affecting the range. Measurements are done on individual studies but it’s pretty much impossible to do for multiple studies.





# Event Core 
Term | Status
--- | :---
[eventID](#eventid)| Required
[eventDate](#eventdate) | Required
[decimalLatitude & decimalLongitude](#decimallatitude--decimallongitude) | Required
[geodeticDatum](#geodeticdatum) | Required
[locationID](#locationid) | Strongly Recommended
[maximumDepthInMeters & minimumDepthInMeters](#maximumdepthinmeters--minimumdepthinmeters) | Strongly Recommended
[footprintWKT](#footprinkWKT) | Share if available
[modified](#modified) | Share if available

### eventID
### eventDate
### decimalLatitude & decimalLongitude
### geodeticDatum
### locationID
### maximumDepthInMeters & minimumDepthInMeters
### footprintWKT
### modified

eventDate would be a range in the case of acoustic telemetry

Recommendation is to have a reduced (minimum number required) number of events- not necessarily creating one to one relationships between occurrences and events

coordinateUncertaintyInMeters important to include - yes but never have that information, no way to make an educated guess about the upper limit because of the environmental variables affecting the range. Measurements are done on individual studies but it’s pretty much impossible to do for multiple studies.


`eventID` = `urn:<institutionCode>:<project shortcode>:<datacenter-specific-ID>`

`datacenter-specific-ID=station-instrument-serial-deployment#` is OTN’s method

# MeasurementOrFact
Term | Status
--- | :---
measurementType | Required
measurementValue | Required
measurementUnit | Strongly Recommended
measurementMethod | Strongly Recommended
measurementTypeID | Strongly Recommended
measurementMethodID | Strongly Recommended
measurementUnitID | Strongly Recommended
measurementAccuracy | Share if available
measurementDeterminedDate | Share if available
measurementDeterminedBy | Share if available
measurementRemarks | Share if available
measurementValueID | Share if available


For HumanObservation occurrence IDs: length, weight, sex, alternative organism ids (color ring codes, wing tag codes, floy tag IDs)

For MachineObservation occurrenceIDs: temperature, depth, etc.

For event IDs associated w/ attached equipment: release id, hardware ids, sensor slope, sensor intercept, sensor type, sensor unit, transmitter id, tag id

MOF Units and measurement types should be referenced in NERC if possible.

transmitter_id Combination of code map and ping ID (e.g. A69-9002-12345)

tag_id Unique tag ID.  Dual sensor tags have different transmitter IDs but the same tag ID

release_id Unique tag release ID. A given tag ID may be associated with several release IDs if it has been re-deployed.

How do you differentiate tracking data from sampling data- use MachineObservation and OrganismID

Decision: Release is an event with an associated occurrence(BOR:HumanObservation) and that will have the mof release_id and any other hardware ids. 

If its a sensor tag and you have the tag spec sheet then you would have sensor slope, intercept, type, and unit in mof.

