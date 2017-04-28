# Observation Type Resolver Methods/Functions

  * [Java Methods](#java-methods)
  * [Java/SPL Methods](#javaspl-methods)

## Java Methods
The following lists the public static methods in the `ObservationTypeResolver` class.   
   
   
##### `public static boolean isECGLeadI(Observation observation)`
Returns `true` if the given Observation object represents an ECG Lead I waveform.

***


##### `public static boolean isECGLeadII(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead II waveform.

*** 


##### `public static boolean isECGLeadIII(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead III waveform.

***


##### `public static boolean isECGLeadV1(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V1 waveform.

***


##### `public static boolean isECGLeadV2(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V2 waveform.

***


##### `public static boolean isECGLeadV3(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V3 waveform.

***


##### `public static boolean isECGLeadV4(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V4 waveform.

***

##### `public static boolean isECGLeadV5(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V5 waveform.

***

##### `public static boolean isECGLeadV6(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V6 waveform.

***

##### `public static boolean isECGLeadV7(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V7 waveform.

***

##### `public static boolean isECGLeadV8(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V8 waveform.

***

##### `public static boolean isECGLeadV9(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead V9 waveform.

***

##### `public static boolean isECGLeadAVF(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead AVF waveform.

***

##### `public static boolean isECGLeadAVL(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead AVL waveform.

***

##### `public static boolean isECGLeadAVR(Observation observation)`

Returns `true` if the given Observation object represents an ECG Lead AVR waveform.

***

##### `public static boolean isHeartRate(Observation observation)`

Returns `true` if the given Observation object represents a Heart Rate vital.

***

##### `public static boolean isRespiratoryRate(Observation observation)`

Returns `true` if the given Observation object represents a Respiratory Rate vital.

***

##### `public static boolean isResp(Observation observation)`

Returns `true` if the given Observation object represents an Impedance Respiratory wave form

***

##### `public static boolean isTemperature(Observation observation)`

Returns `true` if the given Observation object represents a Temperature vital.

***

##### `public static boolean isSpO2(Observation observation)`

Returns `true` if the given Observation object represents an SpO2 vital.

***

##### `public static boolean isBPSystolic(Observation observation)`

Returns `true` if the given Observation object represents a Systolic Blood Pressure vital.

***

##### `public static boolean isBPDiastolic(Observation observation)`

Returns `true` if the given Observation object represents a Diastolic Blood Pressure vital.

***

##### `public static boolean isPleth(Observation observation)`

Returns `true` if the given Observation object represents a Pleth waveform.

***

##### `public static boolean isPulse(Observation observation)`

Returns `true` if the given Observation object represents a Pulse vital.

***

##### `public static String getLabel(Observation observation)`

Returns the human-readable label of the reading type for the given Observation object

   
   
   
# Java/SPL Methods
The following methods are available as both Java methods and SPL functions. All methods contain the `@Function(namespace="com.ibm.streamsx.health.ingest.types.resolver")` annotation, so that they can be called in an SPL application. 

##### `public static boolean isECGLeadI(String code)`

Returns `true` if the given Observation object represents an ECG Lead I waveform.

***

##### `public static boolean isECGLeadII(String code)`

Returns `true` if the given Observation object represents an ECG Lead II waveform.

***


##### `public static boolean isECGLeadIII(String code)`

Returns `true` if the given Observation object represents an ECG Lead III waveform.

***


##### `public static boolean isECGLeadV1(String code)`

Returns `true` if the given Observation object represents an ECG Lead V1 waveform.

***


##### `public static boolean isECGLeadV2(String code)`

Returns `true` if the given Observation object represents an ECG Lead V2 waveform.

***


##### `public static boolean isECGLeadV3(String code)`

Returns `true` if the given Observation object represents an ECG Lead V3 waveform.

***


##### `public static boolean isECGLeadV4(String code)`

Returns `true` if the given Observation object represents an ECG Lead V4 waveform.

***


##### `public static boolean isECGLeadV5(String code)`

Returns `true` if the given Observation object represents an ECG Lead V5 waveform.

***


##### `public static boolean isECGLeadV6(String code)`

Returns `true` if the given Observation object represents an ECG Lead V6 waveform.

***


##### `public static boolean isECGLeadV7(String code)`

Returns `true` if the given Observation object represents an ECG Lead V7 waveform.

***


##### `public static boolean isECGLeadV8(String code)`

Returns `true` if the given Observation object represents an ECG Lead V8 waveform.

***


##### `public static boolean isECGLeadV9(String code)`

Returns `true` if the given Observation object represents an ECG Lead V9 waveform.

***


##### `public static boolean isECGLeadAVF(String code)`

Returns `true` if the given Observation object represents an ECG Lead AVF waveform.

***


##### `public static boolean isECGLeadAVL(String code)`

Returns `true` if the given Observation object represents an ECG Lead AVL waveform.

***


##### `public static boolean isECGLeadAVR(String code)`

Returns `true` if the given Observation object represents an ECG Lead AVR waveform.

***


##### `public static boolean isHeartRate(String code)`

Returns `true` if the given Observation object represents a Heart Rate vital.

***


##### `public static boolean isRespiratoryRate(String code)`

Returns `true` if the given Observation object represents a Respiratory Rate vital.

***


##### `public static boolean isResp(String code)`

Returns `true` if the given Observation object represents an Impedance Respiratory wave form.

***


##### `public static boolean isTemperature(String code)`

Returns `true` if the given Observation object represents a Temperature vital.

***


##### `public static boolean isSpO2(String code)`

Returns `true` if the given Observation object represents an SpO2 vital.

***


##### `public static boolean isBPSystolic(String code)`

Returns `true` if the given Observation object represents a Systolic Blood Pressure vital.

***


##### `public static boolean isBPDiastolic(String code)`

Returns `true` if the given Observation object represents a Diastolic Blood Pressure vital.

***


##### `public static boolean isPleth(String code)`

Returns `true` if the given Observation object represents a Pleth waveform.

***


##### `public static boolean isPulse(String code)`

Returns `true` if the given Observation object represents a Pulse vital.

***


##### `public static String getLabel(String code)`

Returns the human-readable label of the reading type for the given Observation object
