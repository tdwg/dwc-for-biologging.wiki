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

### [basisOfRecord](http://rs.tdwg.org/dwc/terms/#basisOfRecord)
A single record in the Occurrence Core will designate basisOfRecord:HumanObservation to delineate the point in time that the animal was in hand. Future detections of the animal by stations will be designated basisOfRecord:MachineObservation. This is one of the primary ways (combined with organismID) a user would know that the multiple observations are actually multiple detections of the same animal.

### [occurrenceID](http://rs.tdwg.org/dwc/terms/#occurrenceID)
### [organismID](http://rs.tdwg.org/dwc/terms/#organismID)
### [eventDate](http://rs.tdwg.org/dwc/terms/#eventDate)
EventDate: Must be ISO-8601 compliant, without omitting any known values, with precision preferably up to the second or millisecond. Timezone is required. Time ranges should be represented by full datetimes with time zone in both halves of the range.
### [decimalLatitude & decimalLongitude](http://rs.tdwg.org/dwc/terms/#decimalLatitude)
### [geodeticDatum](http://rs.tdwg.org/dwc/terms/#geodeticDatum)
GeodeticDatum: EPSG:4326 recommended 
### [scientificName](http://rs.tdwg.org/dwc/terms/#scientificName)
### [eventID](http://rs.tdwg.org/dwc/terms/#eventID)
`eventID` = `urn:<institutionCode>:<project shortcode>:<datacenter-specific-ID>`
`datacenter-specific-ID=station-instrument-serial-deployment#` is OTN’s method

### [samplingProtocol](http://rs.tdwg.org/dwc/terms/#samplingProtocol)
samplingProtocol must contain a doi or url to published protocol - no free text- or could link to sensorML with a single record that designates the tagging of the animal as basisOfRecord:HumanObservation to delineate the point in time that the animal was in hand. Future detections of the animal by stations will be designated basisOfRecord:MachineObservation.

### [kingdom](http://rs.tdwg.org/dwc/terms/#kingdom)
### [taxonRank](http://rs.tdwg.org/dwc/terms/#taxonRank)
### [coordinateUncertaintyInMeters](http://rs.tdwg.org/dwc/terms/#coordinateUncertaintyInMeters)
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
Recommendation is to have a reduced (minimum number required) number of events- not necessarily creating one to one relationships between occurrences and events

### eventDate
eventDate would be a range in the case of acoustic telemetry

### decimalLatitude & decimalLongitude
### geodeticDatum
### [locationID](http://rs.tdwg.org/dwc/terms/#locationID)
### [maximumDepthInMeters & minimumDepthInMeters](http://rs.tdwg.org/dwc/terms/#minimumDepthInMeters)
### [footprintWKT](http://rs.tdwg.org/dwc/terms/#footprintWKT)
### [modified](http://rs.tdwg.org/dwc/terms/#dcterms:modified)

# MeasurementOrFact
Term | Status
--- | :---
[occurrenceID](#occurrenceid) | Required
[measurementType](#measurementtype) | Required
[measurementValue](#measurementvalue) | Required
[eventID](#eventid) | Strongly Recommended
[measurementUnit](#measurementunit) | Strongly Recommended
[measurementMethod](#measurementmethod) | Strongly Recommended
[measurementTypeID](#measurementtypeid) | Strongly Recommended
[measurementMethodID](#measurementmethodid) | Strongly Recommended
[measurementUnitID](#measurementunitid) | Strongly Recommended
[measurementAccuracy](#measurementaccuracy) | Share if available
[measurementDeterminedDate](#measurementdetermineddate) | Share if available
[measurementDeterminedBy](#measurementdeterminedby) | Share if available
[measurementRemarks](#measurementremarks) | Share if available
[measurementValueID](#measurementvalueid) | Share if available

### occurrenceID
When the basisOfRecord = HumanObservation occurrence IDs would include measurements like: length, weight, sex, alternative organism ids (color ring codes, wing tag codes, floy tag IDs).

When the basisOfRecord = MachineObservation occurrence IDs would include measurements like: temperature, depth, etc.

### eventIDs
For event IDs associated with attached equipment, measurements might include: release id, hardware ids, sensor slope, sensor intercept, sensor type, sensor unit, transmitter id, tag id.

### [measurementType](http://rs.tdwg.org/dwc/terms/#measurementType)
### [measurementValue](http://rs.tdwg.org/dwc/terms/#measurementValue)
### [measurementUnit](http://rs.tdwg.org/dwc/terms/#measurementUnit)
### [measurementMethod](http://rs.tdwg.org/dwc/terms/#measurementMethod)
### measurementTypeID
### measurementMethodID
### measurementUnitID
### [measurementAccuracy](http://rs.tdwg.org/dwc/terms/#measurementAccuracy)
### [measurementDeterminedDate](http://rs.tdwg.org/dwc/terms/#measurementDeterminedDate)
### [measurementDeterminedBy](http://rs.tdwg.org/dwc/terms/#measurementDeterminedBy)
### [measurementRemarks](http://rs.tdwg.org/dwc/terms/#measurementRemarks)
### measurementValueID

MOF Units and measurement types should be referenced in NERC if possible.

transmitter_id Combination of code map and ping ID (e.g. A69-9002-12345)

tag_id Unique tag ID.  Dual sensor tags have different transmitter IDs but the same tag ID

release_id Unique tag release ID. A given tag ID may be associated with several release IDs if it has been re-deployed.

How do you differentiate tracking data from sampling data- use MachineObservation and OrganismID

Decision: Release is an event with an associated occurrence(BOR:HumanObservation) and that will have the mof release_id and any other hardware ids. 

If its a sensor tag and you have the tag spec sheet then you would have sensor slope, intercept, type, and unit in mof.

