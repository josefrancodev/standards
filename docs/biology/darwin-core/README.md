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

Most data shared with the Global Biodiversity Information Facility (GBIF) arrives in a [Darwin Core archive](https://training.gbif.org/en/intro-to-gbif/gbif-mediated-data), a package of [text files](https://dwc.tdwg.org/text/) that use these terms. In 2026, TDWG added the [Darwin Core Data Package](https://dwc.tdwg.org/dp/), a newer format with separate, linked tables for events, specimens, identifications and so on.

The vocabulary also borrows terms from [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/). [ABCD](https://abcd.tdwg.org/) is a more detailed, highly structured standard for the same kind of data.

## Data model

A record such as "red fox, Tuesday, North Wood" packs several facts into one line: that someone was there, that an animal was there, and that somebody decided which species it was. Darwin Core gives each fact a class of its own, because each can change or be wrong independently.

```mermaid
classDiagram
  class Location {
    countryCode
    locality
    decimalLatitude
    decimalLongitude
  }
  class Event {
    eventID
    parentEventID
    eventDate
    samplingProtocol
  }
  class Occurrence {
    occurrenceID
    occurrenceStatus
    recordedBy
    lifeStage
  }
  class Organism {
    organismID
    organismScope
    organismName
  }
  class MaterialEntity {
    materialEntityID
    catalogNumber
    preparations
    disposition
  }
  class Identification {
    identificationID
    identifiedBy
    dateIdentified
    identificationQualifier
  }
  class Taxon {
    taxonID
    scientificName
    taxonRank
    family
  }

  Location <-- Event : happened at
  Event <-- Occurrence : has context
  Event <-- MaterialEntity : collected during
  Occurrence <-- MaterialEntity : evidence for
  Occurrence --> Organism : of an
  Organism <-- Identification : of an
  Identification --> Taxon : to
```

The classes and fields are part of the vocabulary, but the relations are only guidance. They come from the [conceptual model](https://dwc.tdwg.org/cm/), which isn't binding. The diagram shows no cardinalities because that model lets each system loosen them.

### Events and places

An `Event` is something that happened at a place during some time: a field trip, a night with a moth trap, a photo taken by a camera in a forest. `eventDate` can be a single date or a period, and `samplingProtocol` names the method, such as a mist net. The method matters, because a net and a pair of binoculars don't find the same birds.

Events can be nested through `parentEventID`. A project can contain site visits, and each visit can contain several traps. An event has only one parent.

A `Location` is the place. Besides coordinates, it can have a description in `locality`, which may be all that an old museum label gives. `coordinateUncertaintyInMeters` says how far off the point could be. Without it, a precise GPS reading looks the same as a guess made from the name of a village.

### Organisms and occurrences

An `Organism` is the living thing itself: one wolf, or a group treated as one, such as a pack or a colony. An `Occurrence` is that organism in a given state, at one place and time. A ringed bird seen in three winters is one organism with three occurrences, perhaps as a juvenile in the first and an adult in the others. Details that change, such as `lifeStage` and `behavior`, belong to the occurrence.

If nobody can tell which individual was seen, a dataset can describe only the occurrence.

`occurrenceStatus` can say that something was looked for and not found. The recommended values are `detected` and `notDetected`. That doesn't prove it was absent, but it is useful if the search was thorough. The optional `Survey` class describes what was searched for and how thoroughly, so that readers can judge what a species missing from the results means.

### Evidence and specimens

A `MaterialEntity` is physical matter, such as a pressed plant, a fish in a jar, a feather or a DNA extract. It can be evidence for an occurrence, but isn't the same thing. The occurrence is the plant growing on the hill in June, and the specimen is the sheet in the museum.

`catalogNumber` identifies it within a collection, `preparations` says how it was preserved, and `disposition` says what became of it, such as `in collection`, `on loan` or `missing`. One entity can come from another, such as a tissue sample taken from a bird skin.

Many occurrences have no specimen. The field `basisOfRecord` tells the reader what kind of record they have. The recommended values are class names, such as `PreservedSpecimen`, `FossilSpecimen`, `HumanObservation` and `MachineObservation`, which covers camera traps and sound recorders.

### Names and opinions

A `Taxon` is a group in the classification of life, such as a species, a genus or a family, and `taxonRank` says which. `scientificName` is its full name, with its author if known.

An `Identification` is someone's opinion that an organism belongs to a taxon. It is a separate class because opinions change. A specimen collected in 1920 may be re-examined in 2020 and given another name, and both identifications can be kept, each with its own `identifiedBy` and `dateIdentified`. Doubts go in `identificationQualifier`, for example `cf.`, which means "compare with".

A name can also change without anyone looking at the specimen again, if specialists decide that two names refer to the same species. That change belongs to the taxon. `acceptedNameUsage` gives the name now considered correct.

### Example

Darwin Core can be used in several formats. These are parts of four tables in the [Darwin Core Data Package](https://dwc.tdwg.org/dp/) format, which follows the classes closely. The specimen, places and people are fictional, but the two orchid species are real:

```csv
# event.csv
event_pk,eventCategory,eventDate,countryCode,locality,decimalLatitude,decimalLongitude,coordinateUncertaintyInMeters
E1,MaterialGathering,1987-06-14,GB,Damp meadow north of Sampleford,54.1,-2.3,1000

# occurrence.csv
occurrence_pk,event_fk,occurrenceStatus,organismQuantity,organismQuantityType,lifeStage
O1,E1,detected,1,individuals,flowering

# material.csv
materialEntity_pk,collectionEvent_fk,evidenceForOccurrence_fk,catalogNumber,preparations,disposition
M1,E1,O1,4471,herbarium sheet,in collection

# identification.csv
identification_pk,materialEntity_fk,isAcceptedIdentification,identifiedBy,dateIdentified,scientificName,taxonRank
I1,M1,false,A. Placeholder,1987-07-02,Dactylorhiza maculata (L.) Soó,species
I2,M1,true,B. Placeholder,2024-03-18,Dactylorhiza fuchsii (Druce) Soó,species
```

The lines that start with `#` only mark where each file begins. The package format adds the columns that end in `_pk` and `_fk`, which identify a row and refer to one in another table.

On a visit in 1987 (`E1`), someone found a flowering orchid (`O1`) and pressed it for a collection (`M1`). It was identified that summer. In 2024 somebody else examined the sheet and reached a different conclusion, which is now the accepted one. The place and date didn't have to change, and the first opinion is still there.

The tables also show how a format can simplify the model. The location is part of the event, and the taxon is part of the identification. There is no row for the organism, because nothing more is known about that plant.

### What is left out

The diagram has seven classes. The [quick reference guide](https://dwc.tdwg.org/terms/) lists all of them with their terms, including:

- **Surveys:** [`Survey`](https://dwc.tdwg.org/terms/#survey) and `SurveyTarget` describe planned searches and their scope.
- **Interactions:** [`OrganismInteraction`](https://dwc.tdwg.org/terms/#organisminteraction) records what one organism did to another, such as a fox catching a rabbit.
- **Measurements:** [`MeasurementOrFact`](https://dwc.tdwg.org/terms/#measurementorfact) and `Assertion` hold values with no term of their own, such as the length of a wing.
- **Fossils and dating:** [`GeologicalContext`](https://dwc.tdwg.org/terms/#geologicalcontext) and `ChronometricAge`.
- **DNA:** [`NucleotideAnalysis`](https://dwc.tdwg.org/terms/#nucleotideanalysis) and `NucleotideSequence`.
- **People and media:** [`Agent`](https://dwc.tdwg.org/terms/#agent) describes people, groups and devices, and [`Media`](https://dwc.tdwg.org/terms/#media) covers photos and recordings.

The diagram also simplifies one point. In the [conceptual model](https://dwc.tdwg.org/cm/), an `Occurrence` is a kind of `Event`, and an identification can be based on a specimen, a photo or a DNA sequence.

There are guides for each way of sharing the data: one table in [Simple Darwin Core](https://dwc.tdwg.org/simple/), [text files](https://dwc.tdwg.org/text/) with a main table and extensions, and the [data package](https://dwc.tdwg.org/dp/).
