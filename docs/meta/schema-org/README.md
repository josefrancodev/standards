# Schema.org

A shared vocabulary for describing things such as people, organisations, events, products and creative works, so that software can understand them. It is mostly used to add structured data to web pages.

- **Documentation:** [Schema.org](https://schema.org/docs/documents.html), with the [full list of types](https://schema.org/docs/full.html)
- **Publisher:** Schema.org, founded by Google, Microsoft, Yahoo and Yandex, and developed through a [W3C community group](https://www.w3.org/community/schemaorg/)
- **Version:** 30.1, 16 September 2026 ([releases](https://schema.org/docs/releases.html))
- **License:** [Schema.org terms](https://schema.org/docs/terms.html): CC BY-SA 3.0, with patent commitments under W3C royalty-free terms

## Purpose

People can tell from a web page that "Friday, 8 pm" is when a concert starts. Software often can't. Schema.org provides common names for things and their details, so any site can state these facts in a way that search engines and other tools understand.

## When to use it

Use it to describe the content of public web pages, or as a source of familiar names when exchanging general data between systems.

It favours breadth over precision. Almost nothing is mandatory and many properties accept several kinds of value, so it is a poor fit as a strict validation schema or a database design. Where a field has its own detailed standard, use that for the specialist data.

## Context

Website owners publish it and search engines read it. Each consumer supports only part of the vocabulary and sets its own required fields, so check its guide too, such as [Google's](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).

Schema.org defines the vocabulary, and another standard carries it in the page: [JSON-LD](https://www.w3.org/TR/json-ld/), [Microdata](https://html.spec.whatwg.org/multipage/microdata.html) or [RDFa](https://www.w3.org/TR/rdfa-primer/).

## Data model

The diagram shows 8 of the more than 800 types. All of them descend from `Thing` and inherit its properties. A property can hold a simple value, such as a date, or link to another type: an `Event` has a `location`, which is a `Place`. A type can also have more than one parent: `LocalBusiness` is both an `Organization` and a `Place`.

```mermaid
classDiagram
  class Thing {
    name
    description
    url
    identifier
    image
  }
  class CreativeWork {
    datePublished
    inLanguage
    license
  }
  class Person {
    givenName
    familyName
    birthDate
    jobTitle
  }
  class Organization {
    legalName
    address
    logo
  }
  class Event {
    startDate
    endDate
  }
  class Place {
    address
    geo
  }
  class Product {
    sku
    gtin
    brand
  }
  class Offer {
    price
    priceCurrency
    availability
  }

  Thing <|-- CreativeWork
  Thing <|-- Event
  Thing <|-- Product

  CreativeWork --> Person : author
  Event --> Person : performer
  Event --> Place : location
  Product --> Offer : offers
  Person --> Organization : worksFor
  Offer --> Organization : seller
```

To keep the diagram readable, only three of the links to `Thing` are drawn, and it leaves out the other kinds of value that each property accepts. It shows no cardinalities because Schema.org sets none: properties can be left out or repeated.
