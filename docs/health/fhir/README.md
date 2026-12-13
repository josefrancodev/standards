# FHIR

Fast Healthcare Interoperability Resources is a standard for exchanging health data between systems. It defines the records, such as patients, visits and test results, and a web API for reading and writing them.

- **Documentation:** [FHIR specification](https://hl7.org/fhir/), with the [full list of resources](https://hl7.org/fhir/resourcelist.html)
- **Publisher:** HL7 International
- **Version:** R5 (5.0.0), 26 March 2023 ([all versions](https://hl7.org/fhir/directory.html))
- **License:** [FHIR licence](https://hl7.org/fhir/license.html): the specification is dedicated to the public domain under CC0. No patent terms for implementers were found, and [CC0 doesn't cover patents](https://creativecommons.org/publicdomain/zero/1.0/legalcode)

## Purpose

A person's health data is usually spread across hospitals, clinics, laboratories and apps, each with its own way of storing it. FHIR gives them common building blocks, called resources, so that one system can request a record from another and understand the answer.

## When to use it

Use it to exchange clinical or administrative health data between systems, or to build an app that reads from a health record system.

The base standard is deliberately general, and most fields are optional. Countries and projects narrow it down in implementation guides, so find out which guide and which FHIR version apply to you. It is designed for exchange, so it isn't a ready-made database design.

## Context

In the United States, the government's certification programme for health software includes an [API requirement based on FHIR](https://onc-healthit.github.io/api-resource-guide/g10-criterion). It uses the earlier [R4](https://hl7.org/fhir/R4/) version (4.0.1), not R5. R6 is being prepared and is still a draft.

FHIR carries codes from other systems, such as SNOMED CT for clinical terms and LOINC for laboratory tests. Those code systems have their own licences, which the FHIR licence doesn't cover.

## Data model

The diagram shows 7 of the resources in R5. Most of them point to a `Patient` through `subject`. An `Encounter` is a contact with a healthcare provider, such as a hospital stay, and an `Observation` is a measurement or finding, such as a blood pressure reading.

```mermaid
classDiagram
  class Patient {
    identifier
    name
    gender
    birthDate
    managingOrganization
  }
  class Practitioner {
    identifier
    name
    qualification
  }
  class Organization {
    identifier
    name
    type
  }
  class Encounter {
    status
    class
    actualPeriod
  }
  class Observation {
    status
    code
    value[x]
  }
  class Condition {
    clinicalStatus
    code
    onset[x]
  }
  class MedicationRequest {
    status
    intent
    medication
    authoredOn
  }

  Observation --> "0..1" Encounter : encounter
  Condition --> "0..1" Encounter : encounter
  Encounter --> "0..1" Organization : serviceProvider
  Encounter --> "0..1" Patient : subject
  MedicationRequest --> "1" Patient : subject
  MedicationRequest --> "0..1" Practitioner : requester
```

The `[x]` in a name means that the field accepts several kinds of value. To keep the diagram readable, it leaves out some links, including those from `Observation` and `Condition` to their `subject`. Many links also accept other resources: a `subject` can be a `Group`, for example. R4 uses some different names, such as `period` instead of `actualPeriod`.
