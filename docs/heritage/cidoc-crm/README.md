# CIDOC CRM

The CIDOC Conceptual Reference Model is an ontology for cultural heritage: a set of defined concepts and relations for describing objects, people, places and events of the past. It is used to connect information that different institutions record in different ways.

- **Documentation:** [Last official release](https://cidoc-crm.org/get-last-official-release), with a [browsable version](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html)
- **Publisher:** [CIDOC CRM Special Interest Group](https://cidoc-crm.org/), a working group of CIDOC, the documentation committee of the International Council of Museums
- **Version:** 7.1.3, February 2024. [Later versions](https://cidoc-crm.org/versions-of-the-cidoc-crm) are drafts
- **License:** CC BY 4.0, as stated in the [document itself](https://cidoc-crm.org/Version/version-7.1.3). No patent terms were found

ISO publishes its own edition as ISO 21127:2023. Version 7.1.3 is the free edition that corresponds to the ISO standard.

## Purpose

One museum may record a painter in a field called "artist", while another describes a commission, a workshop and a date. CIDOC CRM provides a common meaning behind both, so the records can be combined without losing detail. It does this by describing events: a painting isn't simply linked to a painter, but to the production that created it, which someone carried out at a place and time.

## When to use it

Use it to bring together collections data from several sources, or to record in detail how something is known to have been made, owned or moved.

It is a conceptual model, so it doesn't tell you which fields to fill in or which software to use. For a simple catalogue it is usually too much. [Linked Art](https://linked.art/model/) uses a smaller selection of CIDOC CRM.

## Context

The group's [use cases](https://cidoc-crm.org/useCasesPage) include Arches, ResearchSpace and the German Digital Library. Its site also lists [compatible ontologies](https://cidoc-crm.org/crm-compatible-ontologies).

## Data model

The model consists of classes, numbered with an E, and properties that link them, numbered with a P. The boxes have no fields because even a name or a type is a link to another class. The diagram shows how the making of an object is described.

```mermaid
classDiagram
  class E7["E7 Activity"]
  class E12["E12 Production"]
  class E24["E24 Physical Human-Made Thing"]
  class E39["E39 Actor"]
  class E52["E52 Time-Span"]
  class E53["E53 Place"]
  class E41["E41 Appellation"]
  class E55["E55 Type"]

  E7 <|-- E12
  E7 --> E39 : P14 carried out by
  E7 --> E52 : P4 has time-span
  E7 --> E53 : P7 took place at
  E12 --> E24 : P108 has produced
  E24 --> E41 : P1 is identified by
  E24 --> E55 : P2 has type
```

This is a small part of the model. `E12 Production` is a kind of `E7 Activity` through an intermediate class, `E11 Modification`, which isn't shown. P1, P2, P4 and P7 are defined on more general classes and inherited by the ones drawn here. The diagram shows no cardinalities, because the standard gives them only to clarify meaning and advises treating every property as optional and repeatable.
