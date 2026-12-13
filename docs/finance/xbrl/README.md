# XBRL

eXtensible Business Reporting Language is a standard for business reports that software can read, such as annual accounts. Each figure is tagged with what it means, who it is about, and the period and currency it refers to.

- **Documentation:** [XBRL specifications](https://specifications.xbrl.org/specifications.html), with a [developer overview](https://specifications.xbrl.org/)
- **Publisher:** [XBRL International](https://www.xbrl.org/), a non-profit consortium
- **Version:** XBRL 2.1, with corrections to 20 February 2013, and Open Information Model 1.0, with corrections to 19 April 2023
- **License:** free to [use and copy for any purpose](https://www.xbrl.org/the-consortium/about/legal/copyright-information/), but not to modify. Under the [IP policy](http://xbrl.org/Legal2/XBRL-IP-Policy-2009-08-01.pdf), working group members license their essential patents without charge

## Purpose

A printed or PDF report has to be read by a person, or copied into a spreadsheet, before anyone can compare its figures. XBRL attaches a precise definition to every figure, so software can check, extract and compare them across companies, languages and years.

## When to use it

Use it to file reports with a regulator that requires it, or to analyse the reports that companies have filed. It also suits other structured reporting, such as sustainability, tax and banking supervision.

XBRL doesn't say what to report. That comes from a taxonomy, a dictionary of concepts usually published by a regulator or standards body, so find out which one applies to you. It isn't a format for sending payments, which is what [ISO 20022](../iso-20022/README.md) is for.

## Context

Regulators, companies, auditors and analysts use it, in [65 countries](https://www.xbrl.org/the-standard/what/what-is-xbrl/) according to XBRL International.

Many filings use [Inline XBRL](https://www.xbrl.org/the-standard/what/ixbrl/), which puts the tags inside an ordinary web page, so one document serves both people and software. The SEC requires it in the United States, as does the EU for listed companies that report under IFRS.

## Data model

A report is a set of facts. On its own, a fact is only a value, such as `5000000`. Its dimensions give it meaning: the concept (say, revenue), the entity, the period and the unit. The diagram follows the [Open Information Model](https://specifications.xbrl.org/work-product-index-open-information-model-open-information-model.html), which describes a report in the same way whether it is stored as XML, JSON or CSV.

```mermaid
classDiagram
  class Report {
    taxonomy
    base-url
  }
  class Fact {
    id
    value
    decimals
  }
  class Concept {
    value
  }
  class Entity {
    scheme
    identifier
  }
  class Period {
    interval
  }
  class Unit {
    numerators
    denominators
  }
  class TaxonomyDimension["Taxonomy-defined dimension"] {
    name
    value
  }

  Report --> "0..*" Fact : facts
  Fact --> "1" Concept
  Fact --> "0..1" Entity
  Fact --> "0..1" Period
  Fact --> "0..1" Unit
  Fact --> "0..*" TaxonomyDimension
```

`Unit` applies only to numbers. A taxonomy-defined dimension adds a further breakdown, such as by region or product line. The diagram leaves out the dimensions for language and notes, and the links between facts and footnotes. It also doesn't show what is inside a taxonomy, which the Open Information Model doesn't cover.
