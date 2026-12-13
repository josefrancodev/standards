# DataCite Metadata Schema

A list of properties for describing datasets, software, preprints and other research outputs, so that they can be cited and found. It is the metadata that goes with a DOI, a permanent identifier, when the DOI is registered through DataCite.

- **Documentation:** [DataCite Metadata Schema](https://datacite-metadata-schema.readthedocs.io/en/latest/), with the [XML schema and earlier versions](https://schema.datacite.org/)
- **Publisher:** [DataCite](https://datacite.org/), a membership organisation
- **Version:** 4.7, 3 March 2026
- **License:** the documentation is under [CC BY 4.0](https://datacite-metadata-schema.readthedocs.io/en/latest/). No patent terms were found

## Purpose

A dataset or a piece of software often has no title page, so it can be unclear who made it, when, and which version someone used. This schema sets out the few details that every research output needs to be cited, and many optional ones that link it to papers, people and funders.

## When to use it

Use it when you register DOIs with DataCite, or as a model for basic, citable descriptions in a research repository.

It is general by design and doesn't replace the detailed metadata of a particular field. A biodiversity dataset, for example, can have a DataCite record for citation and use [Darwin Core](../../biology/darwin-core/README.md) for the data inside it.

## Context

Organisations that register DOIs with DataCite use it to describe what they register.

The documentation includes a mapping to [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/), and records can refer to people and organisations by outside identifiers, such as ORCID and ROR.

## Data model

A DataCite record answers the questions that a reader would ask before citing something: who made it, what is it, when was it published and where can it be found? Further properties say how it relates to other research and how it may be reused. One record describes one `resource`.

```mermaid
classDiagram
  class creator {
    creatorName
    nameIdentifier
    affiliation
  }
  class contributor {
    contributorName
    contributorType
    affiliation
  }
  class resource {
    identifier
    title
    publisher
    publicationYear
    resourceType
    version
  }
  class date {
    dateType
    dateInformation
  }
  class relatedIdentifier {
    relatedIdentifierType
    relationType
    resourceTypeGeneral
  }
  class relatedItem {
    relatedItemType
    relationType
    title
  }
  class fundingReference {
    funderName
    awardNumber
    awardTitle
  }
  class rights {
    rightsURI
    rightsIdentifier
  }

  creator "1..*" <-- resource
  contributor "0..*" <-- resource
  resource --> "0..*" date
  resource --> "0..*" relatedIdentifier
  resource --> "0..*" relatedItem
  resource --> "0..*" fundingReference
  resource --> "0..*" rights
```

The names are those of the XML schema. The diagram skips the elements that only group others, such as `creators`. A resource can have several titles but only one of each of the other fields in its box. All of those fields are mandatory except `version`, and so is at least one `creator`.

### The thing being cited

The `identifier` is a DOI, a permanent name that keeps working as a link when the resource moves to another website. The `publisher` is whoever makes the resource available. For a dataset this is often a repository or data centre.

Two fields say what kind of thing it is. `resourceTypeGeneral` is an attribute with a fixed list, such as `Dataset`, `Software`, `Image`, `Preprint` or `PhysicalObject`. The text of `resourceType` adds detail in free words, for example "Tide gauge readings".

These mandatory fields are the ones needed for a citation. DataCite's suggested form is: creator (year): title. Publisher. (general type). Identifier.

### The people and organisations behind it

A `creator` is one of the main people or organisations responsible, listed in order of priority, as on the first page of a paper. A `contributor` helped in another way, and must have a `contributorType`. Examples are `DataCollector`, `DataCurator`, `ProjectLeader`, `RightsHolder` and `ContactPerson`. Someone who gathered the samples but didn't design the study can be credited here.

Two researchers may share a name, and one researcher may publish under several. A `nameIdentifier`, such as an ORCID for a person or a ROR for an organisation, tells them apart. The `affiliation` is the organisation that a person belongs to.

Funders have their own place, `fundingReference`, with the grant number and title if known.

### Dates and versions

`publicationYear` is a single year, meant for the citation. Data usually has more history than that, so a record can have any number of `date` elements, each with a `dateType`:

- `Collected`: when the data was gathered
- `Coverage`: the period that the data is about
- `Submitted` or `Accepted`: can mark the start of an embargo, a time when the resource is held back
- `Available`: when it became public, including the end of an embargo
- `Updated` and `Withdrawn`: when it was last changed or taken down

`Collected` and `Coverage` are easy to confuse. If scientists drilled an ice core in 2025 to study the climate from 1600 to 1900, the first is 2025 and the second is those three centuries.

A dataset may be corrected after people have used it. `version` says which edition this is. DataCite suggests a new identifier for a major change, so that a citation keeps pointing to the data that was used.

### Links to other research

A `relatedIdentifier` points to another resource and says how the two relate. The `relationType` is read from the resource being described to the other one. If dataset A `IsSupplementTo` article B, the data supports the article. The record of B, if it is also described, can say `IsSupplementedBy` A. Most types come in pairs like this:

- `Cites` and `IsCitedBy`, for citations
- `IsPartOf` and `HasPart`, for a file in a collection
- `IsNewVersionOf` and `IsPreviousVersionOf`, for successive editions
- `IsVersionOf` and `HasVersion`, for one release and the work as a whole, such as release 2.1 of a program
- `IsDerivedFrom` and `IsSourceOf`, for data made from other data

Many older works have no identifier. A `relatedItem` describes such a work by its title, creators and year. It is also the place for the journal, volume and pages of an article.

### Example

This is a complete record in XML for a fictional dataset:

```xml
<resource xmlns="http://datacite.org/schema/kernel-4">
  <identifier identifierType="DOI">10.5072/harbour-tides-2</identifier>
  <creators>
    <creator>
      <creatorName nameType="Personal">Example, Ada</creatorName>
      <affiliation>Harbour Town Institute</affiliation>
    </creator>
  </creators>
  <titles>
    <title xml:lang="en">Hourly tide levels at Harbour Town</title>
  </titles>
  <publisher>Example Data Repository</publisher>
  <publicationYear>2026</publicationYear>
  <resourceType resourceTypeGeneral="Dataset">Tide gauge readings</resourceType>
  <dates>
    <date dateType="Collected">2024-01-01/2025-12-31</date>
  </dates>
  <version>2.0</version>
  <relatedIdentifiers>
    <relatedIdentifier relatedIdentifierType="DOI"
        relationType="IsNewVersionOf">10.5072/harbour-tides-1</relatedIdentifier>
  </relatedIdentifiers>
</resource>
```

The record describes version 2.0 of a dataset with one creator. The readings were taken over two years, and the data was published the year after. Version 1 has its own DOI, and the last element says that this dataset is a newer version of it. The prefix `10.5072` was used by DataCite for tests, so these DOIs don't lead anywhere.

### What is left out

The diagram and tour cover the parts used for citing and linking. The [list of properties](https://datacite-metadata-schema.readthedocs.io/en/latest/properties/overview/) also says which ones are recommended. It includes:

- **Subjects and descriptions:** [`subject`](https://datacite-metadata-schema.readthedocs.io/en/latest/properties/subject/) holds keywords, and [`description`](https://datacite-metadata-schema.readthedocs.io/en/latest/properties/description/) holds an abstract or the methods.
- **Places:** [`geoLocation`](https://datacite-metadata-schema.readthedocs.io/en/latest/properties/geolocation/) is a named place, point, box or polygon that the data is about.
- **Licences:** [`rights`](https://datacite-metadata-schema.readthedocs.io/en/latest/properties/rights/) links to the licence of the resource.
- **Technical details:** there are fields for the language, size, file format and other identifiers.
- **Fixed lists:** every type has a [definition](https://datacite-metadata-schema.readthedocs.io/en/latest/appendices/appendix-1/), including all the [relation types](https://datacite-metadata-schema.readthedocs.io/en/latest/appendices/appendix-1/relationType/).
- **Unknown values:** there are [standard codes](https://datacite-metadata-schema.readthedocs.io/en/latest/appendices/appendix-3/) for a mandatory detail that can't be found.
