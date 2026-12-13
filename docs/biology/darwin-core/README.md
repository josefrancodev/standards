# Darwin Core

A shared vocabulary for biodiversity data: which organism was found, where, when and by whom, and how it was identified. It covers observations in the wild as well as specimens in collections.

- **Documentation:** [Quick reference guide](https://dwc.tdwg.org/terms/), with the [full list of terms](https://dwc.tdwg.org/list/)
- **Publisher:** [Biodiversity Information Standards (TDWG)](https://www.tdwg.org/standards/dwc/)
- **Version:** list of terms issued on 13 October 2026. The standard was first ratified in 2009
- **License:** [CC BY 4.0](https://www.tdwg.org/about/terms-of-use/). No patent terms were found

## Purpose

Museums, researchers and volunteers all record sightings and specimens, but each may name the same column differently. Darwin Core gives these details common names and definitions, so records from many sources can be combined and searched together.

## When to use it

Use it to publish or combine records of organisms, such as survey results and specimen catalogues.

It defines terms and gives guidance on using them, and it doesn't require one file format or database design. Few fields are tied to a fixed list of values, so agree on the values as well as the names when you combine data.

## Context

Most data shared with the Global Biodiversity Information Facility (GBIF) arrives in a [Darwin Core archive](https://training.gbif.org/en/intro-to-gbif/gbif-mediated-data), a package of [text files](https://dwc.tdwg.org/text/) that use these terms.

The vocabulary also borrows terms from [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/). [ABCD](https://abcd.tdwg.org/) is a more detailed, highly structured standard for the same kind of data.

## Data model

An `Occurrence` is an organism in a particular state at a place and time. A `MaterialEntity`, such as a preserved specimen, can be evidence for it. An `Identification` is someone's opinion on which `Taxon` the organism belongs to, so one organism can have several.

```mermaid
classDiagram
  class Event {
    eventID
    parentEventID
    eventDate
    samplingProtocol
  }
  class Location {
    locationID
    countryCode
    decimalLatitude
    decimalLongitude
  }
  class Occurrence {
    occurrenceID
    recordedBy
    lifeStage
    occurrenceStatus
  }
  class Organism {
    organismID
    organismName
    organismScope
  }
  class MaterialEntity {
    materialEntityID
    catalogNumber
    preparations
  }
  class Identification {
    identificationID
    identifiedBy
    dateIdentified
  }
  class Taxon {
    taxonID
    scientificName
    taxonRank
    family
  }

  MaterialEntity --> Occurrence : evidence for
  Occurrence --> Event : has context event
  Event --> Location : happens at
  Occurrence --> Organism : of an organism
  Identification --> Organism : of an organism
  Identification --> Taxon : assigns
```

The classes and fields are part of the vocabulary, but the relations are only guidance. They follow the [conceptual model](https://dwc.tdwg.org/cm/), which isn't binding, and their labels are plain descriptions. The diagram shows no cardinalities because that model lets each system loosen them. It also simplifies: the model treats an `Occurrence` as a kind of `Event`, and an identification can be based on other evidence, such as a specimen or a DNA sequence. Media, surveys, measurements and geological context are left out.
