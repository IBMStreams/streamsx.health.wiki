# Standardized Glossary
The platform currently supports a number of ingest adapters for ingest data from different sources. Each of these adapters parses the data and outputs each sample as an **Observation** tuple. The **Observation** tuple contains an the attribute *Reading.type*, which is intended to specify the type of the observation (i.e. ECG Lead I, ABP Systolic, Temperature, etc). 

## Problem Statement
The current method for populating the *Reading.type* attribute is to use the naming convention provided by the original source that the data is being ingested from. This makes it very difficult for downstream applications to determine the specific vital sign or waveform signal that is being represented by the **Observation** type.

## Goals
The goals that this design achieves are as follows: 

  * Provide a standardized set of codes that should be used to populate the *Reading.type* attribute in the **Observation** tuple. 
  * Define an interface for a helper library so that developers building analytic applications can determine the type of data represented by an **Observation** tuple without needing to reference the standardized codes directly.
  * Propose a change to the *Reading.type* attribute in order to support this standardized coding system

## High-level Design

The following provides a high-level overview of this design:

  * A standardized set of codes will be produced and documented
  * The *Reading.type* attribute, which is currently a *string* attribute will be changed to an object that allows for specifying the coding system being used
  * Each ingest adapter will be responsible for determining how to map the vendor-specific codes to the standardized set of codes documented above
    * In the cases where there is no appropriate mapping, the vendor code should be used to populate the *Reading.type* attribute. With the proposed changes to the *Reading.type* attribute, there will be space provided to indicate that the vendor code has been used instead.
  * Downstream analytic applications that ingest the **Observation** tuple should use the helper library to determine the type of reading

## Architecture

