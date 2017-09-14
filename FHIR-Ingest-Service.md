This page is to document some of the thoughts about how we can support ingesting data in FHIR into a Streams application.

We will provide the microservices to support the most important FHIR resources for Streams applications:

**IngestFhirObservationService**

This service ingests Observation data from a FHIR server.  The service will:
* Subscribe to the streams.monitor.patients topic.  The topic provides list of patients that the service should monitor.
* Given a list of patients from the incoming stream, the service will construct the following query:
    * For each patient on the list
    * Get a list of observations updated since the last time we query the server for that patient
    * For each observation, construct the Streams Observation obect
    * Publish observation data for downstream applications to consume  
    * The service queries for observation records on each tuple it receives


*Observation Value Type*

| value | Data Type in Streams |
|-------|----------------------|
|valueQuantity|Numeric|
|valueCodeableConcept| Text|
|valueString | Text |
|valueRange | Text? |
|valueRatio | Text? |
|valueSampledData | Numeric - this is time series data, how to interpret? |
|valueTime | Text ? |
|valuePeriod | Text?

