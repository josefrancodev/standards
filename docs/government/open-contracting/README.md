# Open Contracting Data Standard

A JSON format for publishing data about public contracts, from the first plans to the finished work. It is usually called OCDS.

- **Documentation:** [OCDS documentation](https://standard.open-contracting.org/latest/en/), with the [schema reference](https://standard.open-contracting.org/latest/en/schema/)
- **Publisher:** [Open Contracting Partnership](https://www.open-contracting.org/)
- **Version:** 1.1.5, 20 August 2020 ([changelog](https://standard.open-contracting.org/latest/en/history/changelog/))
- **License:** [Apache License 2.0](https://github.com/open-contracting/standard/blob/1.1/LICENSE), which includes a royalty-free patent licence from its contributors

## Purpose

Information about a public purchase is often spread across different systems: the call for bids in one, the winner in another, the signed contract in a third. OCDS gives the whole process a single identifier and a common structure, so anyone can follow it from start to finish and compare one buyer with another.

## When to use it

Use it to publish a government's procurement data, or to analyse data that governments have already published in this format.

It is a format for publishing, not a system for running tenders. It also covers only the contracting process, so for exchanging invoices and orders use something like [UBL](../../commerce/ubl/README.md). If you need details that it doesn't cover, look for an [extension](https://standard.open-contracting.org/latest/en/guidance/map/) before inventing your own fields.

## Context

Governments publish it, and anyone can reuse the data. The Open Contracting Partnership says that [over 50 governments](https://www.open-contracting.org/data-standard/) have implemented it, and its [Data Registry](https://data.open-contracting.org/) gathers data from over 100 publishers.

## Data model

Each time something changes, the publisher issues a new `Release`, which is never edited afterwards. All releases about the same process share an `ocid`. A release can describe each stage of the process: planning, tender, awards and contracts.

```mermaid
classDiagram
  class Release {
    ocid
    id
    date
    tag
    buyer
  }
  class Planning {
    rationale
    budget
  }
  class Tender {
    id
    title
    status
    procurementMethod
    value
  }
  class Award {
    id
    status
    date
    value
    suppliers
  }
  class Contract {
    id
    awardID
    period
    value
    dateSigned
  }
  class Organization {
    id
    name
    identifier
    address
    roles
  }
  class Item {
    id
    description
    quantity
    unit
  }

  Release --> "0..*" Organization : parties
  Release --> "0..1" Planning : planning
  Release --> "0..1" Tender : tender
  Release --> "0..*" Award : awards
  Release --> "0..*" Contract : contracts
  Award "1" <-- Contract : awardID
  Tender --> "0..*" Item : items
```

Organisations are described in `parties`, and fields such as `buyer` and `suppliers` refer to them. Awards and contracts can list items too, but those links aren't drawn. The diagram also leaves out documents, milestones, amendments, payments, and the record that brings together all the releases of one process.
