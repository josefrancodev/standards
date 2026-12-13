# Akoma Ntoso

An XML format for legal and parliamentary documents, such as acts, bills, judgments and debates. It marks up the text, its structure and the facts about it, such as who issued it and when.

- **Documentation:** [XML vocabulary](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html), with the [schema reference](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part2-specs.html)
- **Publisher:** OASIS, through its [LegalDocumentML committee](https://www.oasis-open.org/committees/legaldocml/ipr.php)
- **Version:** 1.0, 29 August 2018
- **License:** free to copy and use, but not to modify. Under the [OASIS IPR policy](https://www.oasis-open.org/policies-guidelines/ipr/), in "RF on Limited Terms" mode, committee participants license their essential patents without charge

## Purpose

A law published as a PDF or a plain web page looks clear to a reader, but software can't tell an article from a heading, or one version from the next. Akoma Ntoso names each part of the document and gives each version its own identifier, so legal texts can be searched, linked and compared.

## When to use it

Use it to publish, exchange or archive legislation, court decisions and parliamentary records, especially when you need to keep several versions or languages of the same text.

It describes documents, not the meaning of the rules inside them, so marking up a law doesn't make it something a computer can apply. It is also general by design. A publisher may add its own extensions, so check for local guidance before you read or produce files for a particular country.

## Context

The UK's legislation.gov.uk offers its content in Akoma Ntoso, [with some extensions](https://legislation.github.io/data-documentation/formats/xml.html), alongside its own XML format. Here is [one section of an act](https://www.legislation.gov.uk/ukpga/2018/12/section/1/data.akn) as an example.

The way it identifies documents comes from FRBR, a model that libraries use to tell a work apart from its versions and copies.

## Data model

The diagram shows an act. The `meta` part holds facts about the document, and the `body` holds its text. `FRBRWork` is the law itself, `FRBRExpression` is one version of it in a given language, and `FRBRManifestation` is that version in one file format.

```mermaid
classDiagram
  class act {
    meta
    preface
    preamble
    body
    conclusions
  }
  class meta {
    identification
    publication
    lifecycle
    references
  }
  class body
  class article {
    num
    heading
    content
  }
  class identification
  class FRBRWork {
    FRBRuri
    FRBRdate
    FRBRauthor
    FRBRcountry
  }
  class FRBRExpression {
    FRBRuri
    FRBRdate
    FRBRauthor
    FRBRlanguage
  }
  class FRBRManifestation {
    FRBRuri
    FRBRdate
    FRBRauthor
    FRBRformat
  }

  act --> "1" meta
  act --> "1" body
  body --> "0..*" article : contains
  meta --> "1" identification
  identification --> "1" FRBRWork
  identification --> "1" FRBRExpression
  identification --> "1" FRBRManifestation
```

`article` stands in for all the levels a text can have, such as `part`, `chapter`, `section` and `paragraph`, which can sit inside one another. Bills have the same structure as acts. Judgments, debates and the other document types are left out, as are attachments and most of the metadata.
