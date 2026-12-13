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

Schema.org defines the vocabulary, and another standard carries it in the page: [JSON-LD](https://www.w3.org/TR/json-ld/), [Microdata](https://html.spec.whatwg.org/multipage/microdata.html) or [RDFa](https://www.w3.org/TR/rdfa-primer/). JSON-LD and RDFa are ways to write [RDF](../rdf/README.md).

## Data model

Schema.org describes the world as things connected by properties. Each thing has a type, such as `Event`. A property can hold a simple value, such as a date, or lead to another thing: an event has a `location`, which is a `Place`. The diagram shows 8 of the more than 800 types.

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

The arrows with hollow heads mean "is a kind of". All the types descend from `Thing`, but only three of these links are drawn. The diagram shows no cardinalities because Schema.org sets none: any property can be left out or repeated.

### Types from general to specific

Types form a hierarchy. A `MusicEvent` is a kind of `Event`, which is a kind of `Thing`. Each type has the properties of those above it, so a concert has the `startDate` of an event and the `name` of a thing. `MusicEvent` adds none of its own. It is there to say what kind of event it is.

A type can have more than one parent. A shop is a business that can sign contracts, and also somewhere that you can walk into, so `LocalBusiness` is both an `Organization` and a `Place`:

```mermaid
classDiagram
  class Thing {
    name
    url
  }
  class Organization {
    legalName
    founder
  }
  class Place {
    geo
    containedInPlace
  }
  class LocalBusiness {
    openingHours
    priceRange
  }
  class PerformingGroup
  class MusicGroup {
    album
    genre
  }
  class CivicStructure {
    openingHours
  }
  class MusicVenue

  Thing <|-- Organization
  Thing <|-- Place
  Organization <|-- PerformingGroup
  PerformingGroup <|-- MusicGroup
  Organization <|-- LocalBusiness
  Place <|-- LocalBusiness
  Place <|-- CivicStructure
  CivicStructure <|-- MusicVenue
```

Pick the most specific type that fits, and check its definition as well as its name. A `MusicGroup`, for example, can also be a solo musician.

Some types are only there to hold details. They sit under `Intangible`, the branch for things you can't touch, such as an `Offer`. A `PostalAddress` is there too, so that a street and a postcode can be separate fields.

### How properties work

Properties are defined on their own, and then associated with the types they suit. `address` is used by `Person`, `Organization` and `Place`, with the same meaning in each.

A property also has a list of expected types for its value. `location` accepts a `Place`, a `PostalAddress`, a `VirtualLocation` or plain text. A site with detailed data can give a full place, and a simpler one can write "Town hall".

These lists are guidelines. Schema.org expects some data not to follow them, and says that a description isn't wrong because it uses a property from another type. Missing data doesn't mean "no" either. If the description of an event doesn't say that it is free, you can't tell whether people have to pay.

### Fixed lists of values

Some properties take their value from a fixed list, called an enumeration. The members have their own addresses on the site, such as `https://schema.org/SoldOut`. This avoids having to interpret "sold out", "no tickets left" and the same phrase in other languages.

For example, `eventStatus` says whether an event will go ahead:

- `EventScheduled`: it will happen on the date given. This is assumed if there is no status.
- `EventRescheduled`: it has a new date.
- `EventPostponed`: it is delayed, and the new date isn't known.
- `EventMovedOnline`: people can now take part online.
- `EventCancelled`: it won't happen.

### Events, places and offers

For a concert, the `Event` is the occasion itself, at a certain time. Its `performer` is a person or a group, and its `organizer` may be someone else. The hall is a `Place` that exists before and after the concert, with its own address and coordinates. A festival can be the `superEvent` of many concerts.

The ticket price isn't a property of the event. It belongs to an `Offer`, which is a proposal to sell something on certain terms. The two are separate because one concert can have many offers: cheap and expensive seats, or the same seat from two sellers. Each has a `price`, a `priceCurrency` and an `availability`, such as `InStock`, `PreOrder` or `SoldOut`. Products and services use offers in the same way.

`doorTime` is when people can enter and `startDate` is when the event begins. If the event is moved to another day, `startDate` gets the new date and `previousStartDate` keeps the old one.

### Example

This is a fictional concert in JSON-LD, the JSON format that a page can carry inside a `script` element:

```json
{
  "@context": "https://schema.org",
  "@type": "MusicEvent",
  "name": "Example Quartet: spring concert",
  "eventStatus": "https://schema.org/EventRescheduled",
  "previousStartDate": "2027-04-16T20:00:00+02:00",
  "startDate": "2027-05-14T20:00:00+02:00",
  "performer": { "@type": "MusicGroup", "name": "Example Quartet" },
  "location": {
    "@type": "MusicVenue",
    "name": "Example Hall",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "1 Example Street",
      "addressLocality": "Exampleville",
      "addressCountry": "FR"
    }
  },
  "offers": {
    "@type": "Offer",
    "url": "https://tickets.example.org/spring-concert",
    "price": "18.00",
    "priceCurrency": "EUR",
    "availability": "https://schema.org/LimitedAvailability"
  }
}
```

`@context` says that the names come from Schema.org, and each `@type` starts a new thing. The concert was moved from April to 14 May, so it has both dates. It leads to three other things: the group that plays, the hall and an offer. The hall leads to a fourth, its address. The offer says that a ticket costs 18 euros and that few are left.

### What is left out

This page follows one typical use. The [full list of types](https://schema.org/docs/full.html) shows everything, and each type has a page with its properties. These are the main areas:

- **Creative works:** [`CreativeWork`](https://schema.org/CreativeWork) covers articles, books, films, recipes, software, datasets and web pages. `Review` is here too.
- **Organisations and businesses:** [`Organization`](https://schema.org/Organization) covers companies, schools and sports teams. [`LocalBusiness`](https://schema.org/LocalBusiness) has more than 100 kinds of shop and service.
- **Places:** [`Place`](https://schema.org/Place) includes public buildings, landforms, regions and accommodation. There are [notes on hotels](https://schema.org/docs/hotels.html).
- **Products and trade:** [`Product`](https://schema.org/Product), with orders, deliveries, return policies and [vehicles](https://schema.org/docs/automotive.html).
- **Actions:** [`Action`](https://schema.org/docs/actions.html) describes what someone did, or what a user could do, such as buying or listening.
- **Health:** [`MedicalEntity`](https://schema.org/docs/meddocs.html) covers conditions, treatments and anatomy, for content on the web and not for clinical records.
- **Finance:** there are types for [banks and their products](https://schema.org/docs/financial.html), such as accounts and loans.
- **Work and education:** [`JobPosting`](https://schema.org/JobPosting), [`Occupation`](https://schema.org/Occupation) and [`Course`](https://schema.org/Course).

Some terms are marked as [pending](https://schema.org/docs/howwework.html). They are proposals that may still change. The [data model page](https://schema.org/docs/datamodel.html) explains the rules behind types and properties in more detail.
