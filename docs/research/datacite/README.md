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

A record describes one `resource`. The five details in its box are mandatory, and so is at least one `creator`. A `relatedIdentifier` links the resource to another one and says how they relate, for example that a dataset supplements an article.

```mermaid
classDiagram
  class resource {
    identifier
    title
    publisher
    publicationYear
    resourceType
  }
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
  class relatedIdentifier {
    relatedIdentifierType
    relationType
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

  resource --> "1..*" creator
  resource --> "0..*" contributor
  resource --> "0..*" relatedIdentifier
  resource --> "0..*" fundingReference
  resource --> "0..*" rights
```

The names are those of the XML schema. The diagram skips the elements that only group others, such as `creators`. A resource can have several titles but only one of each of the other fields shown in its box. Subjects, dates, descriptions, places, versions and file formats are left out, as is `relatedItem`, which describes a related resource in more detail.
