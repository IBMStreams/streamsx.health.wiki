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

**Mapping FHIR Observation to Streams Type**

[FHIR Observation Specification](https://www.hl7.org/fhir/observation.html)

*Streams Observation Data Type*
````
type Observation = Device device, rstring patientId, 
    ReadingSource readingSource, Reading reading;

type Reading = int64 ts, rstring readingType, float64 value, rstring uom;

type Device = rstring id, rstring locationId;	

type ReadingSource = rstring id, rstring sourceType, rstring deviceId;

type Patient = rstring id, rstring name, rstring gender, rstring DOB, 
    rstring status ;	

type Location = rstring id, rstring name, rstring locationType;	
````

*Mapping*

|Streams Observation Type Attributes|FHIR Observation Type Attributes|Comments|
|-----------------------------------|--------------------------------|--------|
|Observation.reading.ts             |Observation.EffectiveDateTime   |        |
|Observation.reading.readingType    |Observation.code                |ReadingType should rename to code?  Missing system information|
|Observation.reading.value          |Observation.valueQuantity.value |The value field supports data type other than numeric values.  It can be string, datetime, or attachments.  Current Streams framework cannot support other data types|
|Observation.reading.uom            |Observation.valueQuantity.code  |UOM also has a system associated with it.  Current Streams framework does not support passing on that information|
|Observation.readingSource.id       |?                                ||
|Observation.readingSource.sourceType|?                               ||
|Observation.readingSource.deviceId |Observation.device.id            ||
|Observation.device.id              |Observation.device.id            |Why do we need this twice?|
|Observation.device.locationId      |Observation.device.location.id   ||
|Observation.patientId              |Observation.subject.id           ||



