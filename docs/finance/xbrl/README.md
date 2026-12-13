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
  class Language {
    language
  }
  class TaxonomyDimension["Taxonomy-defined dimension"] {
    name
    value
  }
  class LinkGroup["Link group"] {
    link type
    group
    target facts
  }

  Report --> "0..*" Fact : facts
  Fact --> "1" Concept
  Fact --> "0..1" Entity
  Fact --> "0..1" Period
  Fact --> "0..1" Unit
  Fact --> "0..1" Language
  Fact --> "0..*" TaxonomyDimension
  Fact --> "0..*" LinkGroup : links
```

The boxes from `Concept` to `Taxonomy-defined dimension` are all dimensions. Together they say exactly what a value is about.

### Facts and concepts

A fact is one piece of information, such as a company's revenue for 2025. In a printed report, the meaning of a number comes from where it stands: the row label, the column heading and a note that says "in thousands". XBRL removes the table and attaches all of this to each number, so a fact can be read on its own.

The concept says what is being reported. It isn't free text. It refers to a definition in the taxonomy, so two companies that use the same concept mean the same thing, even if one prints it as "revenue" and the other as "turnover". Facts don't have to be numbers: a company's name, a date or a whole explanatory note can be a fact too.

A value can also be `nil`, meaning that the fact is reported without a value. That isn't the same as zero.

### Who and when

The entity is the company or person that the fact is about. An identifier such as `1001` could mean anything on its own, so it always comes with a scheme, which is an address that says whose numbering it is.

Some concepts are measured at one moment and others over a stretch of time. The goods in a warehouse are counted on a date, while sales build up over a year. The taxonomy says which kind each concept is: `instant` or `duration`. Accountants know this as the difference between the balance sheet and the income statement.

In the model, every period is an interval between two moments, and an instant is an interval with no length. The end of 31 December is the same moment as the start of 1 January, so a figure for the end of 2025 is usually written as `2026-01-01T00:00:00`.

### Units and precision

A number needs a unit, such as a currency, or a currency divided by shares for earnings per share. That is why `Unit` has numerators and denominators. A plain ratio, such as a growth rate, has no unit.

`decimals` says how precise the number is. With `0`, it is exact to the whole unit, and `-3` means that it has been rounded to thousands. The value itself is always written in full. Five million, rounded to thousands, is `5000000` with `decimals` at `-3`, and writing `5000` would be a mistake. If `decimals` is infinite, the value is exact.

This also helps when the same fact appears twice, for example rounded in a summary and in full in a table. Two facts with the same dimensions are duplicates. They are consistent if both could have been rounded from a single number.

### Breakdowns

A report often splits a figure, such as revenue by region or by product line. Taxonomies define further dimensions for this. A fact for revenue with the region "north" is a part of the total, and the fact without any region is normally the total itself.

This way, a taxonomy doesn't need a separate concept for revenue in every region. The same region dimension can also be used with costs, staff or any other concept.

### Taxonomies

A taxonomy is the dictionary behind the report. The report only points to it, through the list of addresses in `taxonomy`. The Open Information Model doesn't describe what is inside, but the XBRL 2.1 specification does. Each concept has a name, a data type and a period type, and an amount of money can be marked as a debit or a credit. Around the concepts, the taxonomy adds:

- labels, which are readable names, in several languages if needed
- references to the accounting rules or laws that define a concept
- a presentation order, so that software can show the concepts as an outline
- calculations, such as "assets are current assets plus non-current assets", which software can use to check the figures

### Example

This is a complete report in JSON, one of the formats that the model supports. A fictional shop reports its revenue, the part of it earned in the north, and its stock at the end of the year:

```json
{
  "documentInfo": {
    "documentType": "https://xbrl.org/2021/xbrl-json",
    "namespaces": {
      "ex": "https://example.org/taxonomy/shop",
      "id": "https://example.org/company-register",
      "iso4217": "http://www.xbrl.org/2003/iso4217"
    },
    "taxonomy": ["https://example.org/taxonomy/shop.xsd"]
  },
  "facts": {
    "f1": { "value": "5000000", "decimals": -3, "dimensions": {
      "concept": "ex:Revenue", "entity": "id:1001", "unit": "iso4217:EUR",
      "period": "2025-01-01T00:00:00/2026-01-01T00:00:00" } },
    "f2": { "value": "1800000", "decimals": -3, "dimensions": {
      "concept": "ex:Revenue", "entity": "id:1001", "unit": "iso4217:EUR",
      "period": "2025-01-01T00:00:00/2026-01-01T00:00:00",
      "ex:RegionDimension": "ex:North" } },
    "f3": { "value": "420000", "decimals": -3, "dimensions": {
      "concept": "ex:Inventory", "entity": "id:1001", "unit": "iso4217:EUR",
      "period": "2026-01-01T00:00:00" } }
  }
}
```

The short prefixes, such as `ex`, stand for the full addresses under `namespaces`. Facts `f1` and `f2` have the same concept, company, period and unit. Only the region differs, so 1.8 million of the 5 million euros came from the north. Fact `f3` has a single moment instead of a range, because stock is counted at one point in time. That moment is the end of 31 December 2025. All three are rounded to thousands.

### What is left out

The diagram leaves out the note ID, a technical dimension for footnotes. Footnotes are themselves facts, and a link group connects other facts to them. The tour doesn't explain how to read or write a taxonomy, or the formats in detail. To go further:

- **Taxonomies:** [XBRL 2.1](https://www.xbrl.org/Specification/XBRL-2.1/REC-2003-12-31/XBRL-2.1-REC-2003-12-31+corrected-errata-2013-02-20.html) defines concepts and the links between them, and [Dimensions](https://specifications.xbrl.org/spec-group-index-group-dimensions.html) defines the breakdowns.
- **Report formats:** there is one specification each for [JSON, CSV and XML](https://specifications.xbrl.org/spec-group-index-open-information-model.html), and one for [Inline XBRL](https://specifications.xbrl.org/spec-group-index-inline-xbrl.html).
- **Checking rules:** [Formula](https://specifications.xbrl.org/spec-group-index-formula.html) lets a taxonomy define its own checks, such as a figure that must not be negative.
- **Tables:** the [Table Linkbase](https://specifications.xbrl.org/spec-group-index-table-linkbase.html) describes how to lay out facts in rows and columns, for example as a form.
- **Bookkeeping entries:** [XBRL GL](https://specifications.xbrl.org/spec-group-index-xbrl-gl.html) covers the detailed records behind a report.
