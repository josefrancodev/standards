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

A public purchase goes through several stages, and what is known about it changes along the way. OCDS treats the whole purchase as one contracting process, with one identifier, the `ocid`. Each time something happens, the publisher issues a `Release`, which is a dated report on the process. A `Record` gathers all the releases of one process.

```mermaid
classDiagram
  class Record {
    ocid
    releases
    compiledRelease
  }
  class Release {
    ocid
    id
    date
    tag
    buyer
  }
  class Organization {
    id
    name
    identifier
    roles
  }
  class Planning {
    rationale
    budget
  }
  class Tender {
    id
    status
    procurementMethod
    value
    tenderPeriod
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
    status
    period
    value
  }
  class Item {
    id
    description
    classification
    quantity
  }
  class Implementation {
    transactions
    milestones
  }

  Record --> "*" Release : releases
  Release --> "*" Organization : parties
  Release --> "0..1" Planning : planning
  Release --> "0..1" Tender : tender
  Release --> "*" Award : awards
  Release --> "*" Contract : contracts
  Tender --> "*" Item : items
  Award "1" <-- "*" Contract : awardID
  Contract --> "0..1" Implementation : implementation
```

Awards and contracts can list items too, but those links aren't drawn.

### Releases and records

A release is never edited after it is published. If the closing date moves, the publisher issues a new release with the new date. Together, the releases show what was known and when, so a reader can see that a price rose after the winner was chosen.

The `tag` says what kind of news a release brings, such as `tender`, `tenderAmendment`, `award`, `contract` or `contractTermination`. A release can describe several stages at once.

To save readers from going through every release, a record can include a `compiledRelease`, which merges them and keeps the latest value of each field. Unlike a release, a record is updated every time something new is published.

The `ocid` joins a prefix, which the publisher registers with the Open Contracting Partnership, to the publisher's own reference number. Two towns can both have a project number 5 without their data getting mixed up.

### Who takes part

Every organisation involved is described once, in `parties`. Its `roles` say what it does in this process, and it can have several. Other fields, such as `buyer` and `suppliers`, only hold its `id` and `name`.

Two roles are easy to confuse. The `buyer` is the body whose budget pays, and the `procuringEntity` is the one that runs the purchase. They are often the same, but a central purchasing office could run a tender for a hospital that pays. On the other side, a `tenderer` submits a bid and a `supplier` wins.

The `identifier` points to an entry in an official register, such as a company register. Names are spelled in many ways, so this is what lets someone find every contract won by the same company.

### Planning and tender

`Planning` explains why the purchase is needed (`rationale`) and where the money comes from (`budget`).

The `Tender` is the call for bids: what is wanted, what it may cost and how to apply. Its `tenderPeriod` gives the dates for sending bids. The `procurementMethod` shows how open the competition was:

- `open`: any interested supplier can bid
- `selective`: only qualified suppliers are invited
- `limited`: the buyer's side contacts suppliers of its choice
- `direct`: one supplier gets the contract without competition

The goods, works or services are broken down into items. An item's `classification` is a code from a shared scheme, such as the European CPV, so that "laptops" and "portable computers" can be found together.

### Awards and contracts

An `Award` is the decision to choose a supplier, and a `Contract` is the signed agreement that follows. They are separate because time passes between them, and because an award can fall through. An award stays `pending` while it isn't in force yet, for example during a cooling-off period.

One process can have several awards, if the work is split between suppliers. Each contract refers to one award through `awardID`. An award can lead to several contracts, as in a framework agreement, where orders are placed over time under agreed terms. A contract has no field for its supplier, so you have to look in the award.

The tender, the award and the contract each have a `value`, so the estimate can be compared with what was agreed.

### What happened afterwards

`Implementation` follows a signed contract. Its `transactions` are the payments made, each with a `payer`, a `payee` and a `value`. Its `milestones` are events to expect, such as a delivery, with a due date and a status like `scheduled` or `met`.

The contract status `terminated` sounds like a failure, but it covers any contract that has ended, including one completed as agreed.

### Example

This is one release, for a fictional town that has chosen who will build its bicycle shelters:

```json
{
  "ocid": "ocds-000000-BIKE-7",
  "id": "BIKE-7-award",
  "date": "2026-05-12T09:00:00Z",
  "tag": ["award"],
  "initiationType": "tender",
  "parties": [
    { "id": "ORG-1", "name": "Exampletown Council", "roles": ["buyer", "procuringEntity"] },
    { "id": "ORG-2", "name": "Sample Shelters Ltd", "roles": ["tenderer", "supplier"] }
  ],
  "buyer": { "id": "ORG-1", "name": "Exampletown Council" },
  "tender": {
    "id": "BIKE-7", "title": "Bicycle shelters for three schools",
    "status": "complete", "procurementMethod": "open",
    "value": { "amount": 60000, "currency": "EUR" },
    "items": [{ "id": "1", "description": "Bicycle shelter", "quantity": 3 }]
  },
  "awards": [{
    "id": "BIKE-7-A1", "status": "active", "date": "2026-05-11T00:00:00Z",
    "value": { "amount": 54000, "currency": "EUR" },
    "suppliers": [{ "id": "ORG-2", "name": "Sample Shelters Ltd" }]
  }]
}
```

The tag says that the news is an award. The council both pays and runs the purchase, so it has two roles. The tender was open to everyone, with an estimate of 60,000 euros for three shelters. Award `BIKE-7-A1` went to `ORG-2` for 54,000. Nothing has been signed yet, so there is no contract. Once it is signed, a new release with the same `ocid` and the tag `contract` would add one, with `"awardID": "BIKE-7-A1"`.

The `ocid` prefix is invented. To publish this release, you would put it in a [release package](https://standard.open-contracting.org/latest/en/schema/release_package/), which adds the name of the publisher and the date.

### What is left out

The tour covers the main path from plan to payment. The [schema reference](https://standard.open-contracting.org/latest/en/schema/reference/) also describes:

- **Documents and amendments:** most stages can have [documents](https://standard.open-contracting.org/latest/en/schema/reference/#document), such as notices and signed contracts. [Amendments](https://standard.open-contracting.org/latest/en/schema/reference/#amendment) explain formal changes.
- **Related processes:** a contracting process can [point to another](https://standard.open-contracting.org/latest/en/schema/reference/#relatedprocess), such as the framework agreement it belongs to.
- **History of each field:** a record can also have a [versioned release](https://standard.open-contracting.org/latest/en/schema/records_reference/), which keeps every past value. The [merging rules](https://standard.open-contracting.org/latest/en/schema/merging/) explain how this and the compiled release are made.
- **Code lists:** the [full lists](https://standard.open-contracting.org/latest/en/schema/codelists/) of tags, roles and statuses.
- **Extensions:** details of each [bid](https://extensions.open-contracting.org/en/extensions/bids/), and [lots](https://extensions.open-contracting.org/en/extensions/lots/), which split a tender into parts that are awarded separately, aren't in the core.
