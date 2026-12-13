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

FHIR cuts health data into records called resources, each small enough to be exchanged alone: a patient, a visit, a measurement, a prescription. Resources point to each other, and together they describe a person's care. R5 has 157 types of resource. The diagram shows the 7 behind an ordinary visit to a doctor.

```mermaid
classDiagram
  class Patient {
    identifier
    name
    gender
    birthDate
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
    effective[x]
  }
  class Condition {
    clinicalStatus
    verificationStatus
    code
    onset[x]
  }
  class MedicationRequest {
    status
    intent
    medication
    authoredOn
    dosageInstruction
  }

  Observation --> "0..1" Encounter : encounter
  Condition --> "0..1" Encounter : encounter
  MedicationRequest --> "0..1" Encounter : encounter
  MedicationRequest --> "0..*" Condition : reason
  MedicationRequest --> "0..1" Practitioner : requester
  Encounter --> "0..*" Practitioner : participant.actor
  Encounter --> "0..1" Patient : subject
  Encounter --> "0..1" Organization : serviceProvider
```

The arrows are fields that hold a reference, and the numbers say how many the field can have. `Observation`, `Condition` and `MedicationRequest` also have their own `subject`, left out to keep the diagram readable. The `[x]` in a name means that the field accepts several types of value, and the type becomes part of the name in real data, as in `valueQuantity`.

### Resources and references

Each resource has an `id` on the server that holds it. The server's address, the type of resource and the `id` together make its web address, such as `https://example.org/fhir/Patient/ana`. A reference is usually that address, or just `Patient/ana` within the same server.

The `id` is easy to confuse with `identifier`. An `identifier` is a number from the real world, such as a hospital record number or a national health number. A patient keeps it when their record is copied to another server, while the `id` may change.

References go one way. An observation names its visit, but the visit has no list of observations. To find them, an app searches for the observations that point to that visit. New results can then be added without editing the visit.

### People and organisations

A `Patient` is whoever receives care, and it can also be an animal. It holds administrative details, such as names, birth date and contacts. Allergies, illnesses and test results are separate resources that point to it.

A `Practitioner` is a person involved in providing care as part of their job, such as a doctor, nurse or pharmacist. An `Organization` can be a hospital, one of its departments or an insurer. Because a doctor may work in two hospitals, the link between the two is a resource of its own, `PractitionerRole`, which says what the person does and where.

### The visit

An `Encounter` is a contact between a patient and those who care for them. A ten-minute consultation, a video call and a two-week hospital stay are all encounters, and `class` tells them apart. Its `status` follows the visit: `planned`, `in-progress` and `completed` are the usual path, and `cancelled` means that it ended before it began.

An encounter isn't a booking. The slot in the diary is an `Appointment`. The encounter records the contact itself, and gives the observations, diagnoses and prescriptions made during it something in common to point to.

### Findings and diagnoses

An `Observation` is one thing that was measured or noted, such as a temperature, a laboratory result or whether someone smokes. Its `code` says what was measured, and its value says what was found. A blood pressure reading is a single observation with two `component` parts, because the upper and lower figures belong together. The `status` matters when reading results: `preliminary` values may still change, `final` ones are complete, and `amended` ones were changed afterwards.

A `Condition` is a diagnosis or another problem that needs attention. A temperature of 38.6 °C is an observation, while influenza, the doctor's conclusion, is a condition. A condition has two separate statuses. `clinicalStatus` says how the illness stands (`active`, `remission`, `resolved`), and `verificationStatus` says how sure anyone is (`provisional`, `confirmed`, `refuted`).

Names for tests and illnesses vary between hospitals and languages. So a `code` is normally a `CodeableConcept`, which can carry codes from shared lists such as LOINC or SNOMED CT along with plain text for people to read.

### Prescriptions

A `MedicationRequest` is the instruction to give a medicine to a patient. `intent` separates a `proposal` or `plan` from an `order`, which is the actual authorisation. `reason` can point to the condition being treated, and `dosageInstruction` says how to take the medicine.

Prescribing a medicine doesn't mean that the patient took it, so FHIR records each step separately. `MedicationDispense` is the pharmacy handing it over, `MedicationAdministration` is someone taking or being given a dose, and `MedicationStatement` is a report that the patient takes it.

### Example

This is a visit with a temperature, a diagnosis and a prescription, in FHIR's JSON format. A `Bundle` is a container for sending several resources together.

```json
{
  "resourceType": "Bundle", "type": "collection",
  "entry": [
    { "fullUrl": "https://example.org/fhir/Encounter/visit1", "resource": {
      "resourceType": "Encounter", "id": "visit1", "status": "completed",
      "subject": { "reference": "Patient/ana" },
      "actualPeriod": { "start": "2026-11-03T09:10:00Z", "end": "2026-11-03T09:25:00Z" } } },
    { "fullUrl": "https://example.org/fhir/Observation/temp1", "resource": {
      "resourceType": "Observation", "id": "temp1", "status": "final",
      "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "vital-signs" }] }],
      "code": { "coding": [{ "system": "http://loinc.org", "code": "8310-5" }], "text": "Body temperature" },
      "subject": { "reference": "Patient/ana" }, "encounter": { "reference": "Encounter/visit1" },
      "effectiveDateTime": "2026-11-03T09:15:00Z",
      "valueQuantity": { "value": 38.6, "unit": "°C", "system": "http://unitsofmeasure.org", "code": "Cel" } } },
    { "fullUrl": "https://example.org/fhir/Condition/flu1", "resource": {
      "resourceType": "Condition", "id": "flu1",
      "clinicalStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }] },
      "code": { "text": "Influenza" },
      "subject": { "reference": "Patient/ana" }, "encounter": { "reference": "Encounter/visit1" } } },
    { "fullUrl": "https://example.org/fhir/MedicationRequest/rx1", "resource": {
      "resourceType": "MedicationRequest", "id": "rx1", "status": "active", "intent": "order",
      "medication": { "concept": { "text": "Paracetamol 500 mg tablets" } },
      "subject": { "reference": "Patient/ana" }, "encounter": { "reference": "Encounter/visit1" },
      "reason": [{ "reference": { "reference": "Condition/flu1" } }] } }
  ]
}
```

All four resources refer to the same patient, `Patient/ana`, whose own record isn't included. The other three also refer to `Encounter/visit1`, which is how an app knows that they belong to one visit. The temperature has a LOINC code and a unit code, so software can compare it with readings from elsewhere. The diagnosis and the medicine only have text, which is allowed but harder for software to use. The prescription gives the influenza as its `reason`.

### What is left out

Most references accept more types than the diagram shows. A `subject` can be a `Group`, for example, and a `requester` can be an `Organization`. R4, the version that the United States programme uses, has some different names, such as `period` instead of `actualPeriod`. The other areas are:

- **[Clinical summary](https://hl7.org/fhir/clinicalsummary-module.html):** allergies, procedures, care plans and family history.
- **[Diagnostics](https://hl7.org/fhir/diagnostics-module.html):** laboratory and imaging reports, samples and genetic data. A `DiagnosticReport` groups the observations of one set of tests. The images themselves are usually in [DICOM](../dicom/README.md).
- **[Medications](https://hl7.org/fhir/medications-module.html):** the steps after the prescription, and vaccinations.
- **[Administration](https://hl7.org/fhir/administration-module.html):** places, devices, services and longer periods of care.
- **[Workflow](https://hl7.org/fhir/workflow-module.html):** appointments, tasks and requests for tests or services.
- **[Financial](https://hl7.org/fhir/financial-module.html):** insurance cover, claims and bills.
- **[Terminology](https://hl7.org/fhir/terminology-module.html):** how codes and lists of codes are defined.
- **[Exchange](https://hl7.org/fhir/exchange-module.html):** messages, documents and subscriptions. The web API is described below.
- **[Extensions](https://hl7.org/fhir/extensibility.html) and [profiles](https://hl7.org/fhir/profiling.html):** how countries and projects add fields or make them stricter.

## Message flow

FHIR defines several ways to exchange resources. The most common is its web API, in which an app sends [HTTP](../../web/http/README.md) requests to a server. Here, a doctor's app reads the results of the visit, adds the prescription and later changes it.

```mermaid
sequenceDiagram
  participant A as App
  participant S as FHIR server
  A->>S: GET /metadata
  S-->>A: CapabilityStatement
  A->>S: GET /Observation?encounter=Encounter/visit1
  S-->>A: 200, Bundle of results
  A->>S: POST /MedicationRequest
  S-->>A: 201, with the new address and version 1
  A->>S: PUT /MedicationRequest/rx1 (If-Match version 1)
  alt nobody else has changed it
    S-->>A: 200, now version 2
  else it has changed since
    S-->>A: 412, nothing is saved
  end
```

FHIR defines each request and its answer, but not the order of the whole conversation. This is a typical one.

### Finding out what the server can do

Few servers support all of FHIR. The `CapabilityStatement` lists the resource types, searches and actions that this one supports, so an app can check before it relies on them.

A search returns a `Bundle` with the matches. If there are many, the server can send them in pages, each with a link to the `next`. An app that ignores this link may miss results.

### Creating and changing records

With `POST`, the server chooses the `id` and returns the new address in the `Location` header. If the data breaks a rule, the answer is an error, such as `400` or `422`, and should include an `OperationOutcome` that explains the problem.

Two people may edit the same prescription at once. Without protection, the second to save would erase the first one's change. A server that tracks versions gives a version number with each record, and the app sends it back in `If-Match`. If the record has changed in the meantime, the server answers `412`. The app should then read the record again and let the doctor decide. Not every server supports this, so check the `CapabilityStatement`.

The flow leaves out signing in, deleting, and sending several changes as one transaction. The [web API page](https://hl7.org/fhir/http.html) describes all the requests, and the [exchange overview](https://hl7.org/fhir/exchange-module.html) compares the API with messages, documents and subscriptions.
