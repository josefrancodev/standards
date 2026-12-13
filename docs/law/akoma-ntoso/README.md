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

The text of a law changes over time. It is debated, passed, published, amended and perhaps repealed, and people need to know what it said on a given day. Akoma Ntoso therefore keeps two things in one document: the text, divided into named parts, and metadata that says which law and which version it is. The diagram shows an act.

```mermaid
classDiagram
  class act {
    name
    contains
  }
  class meta
  class identification {
    source
  }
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
  class lifecycle {
    source
  }
  class eventRef {
    date
    type
    source
  }
  class body
  class article {
    eId
    num
    heading
  }
  class paragraph {
    eId
    num
    content
  }

  act --> "1" body
  act --> "1" meta
  body --> "0..*" article : contains
  article --> "0..*" paragraph : contains
  meta --> "1" identification
  meta --> "0..*" lifecycle
  lifecycle --> "1..*" eventRef
  identification --> "1" FRBRWork
  identification --> "1" FRBRExpression
  identification --> "1" FRBRManifestation
```

The boxes are XML elements. Their fields are attributes and child elements. `article` and `paragraph` stand in for all the levels that a text can have.

### The law, its versions and its files

"The Harbour Act" can mean three different things, and the standard separates them with terms from library science:

- `FRBRWork` is the law itself, whatever its wording at any time.
- `FRBRExpression` is one version of it, with a particular wording in a particular language.
- `FRBRManifestation` is that version in one file format, such as XML or PDF.

There is an optional fourth level, `FRBRItem`, for one copy of a file.

Each level has an author, a date and an address, `FRBRuri`. Under the standard's naming convention, each address builds on the one above. `/akn/xx/act/2024-03-12/7` is act number 7 of 12 March 2024 in country `xx`. Adding `/eng@2025-01-01` gives the English version of 1 January 2025. With `/eng@` and no date, it is the original version.

One law usually refers to another as a work, because the reference should still hold after the other law is amended. A court that applies the rules of a past date needs the expression.

### The parts of the text

Bills and acts have the same structure. The `preface` identifies the document, for example by its title and number, and the `preamble` gives its reasons and legal basis. The `body` holds the rules themselves, and the `conclusions` hold the closing formulas, date and signatures. Only the `body` is required.

Inside the `body`, parts nest in each other. Countries name and order these levels differently, so the standard has many names, including `part`, `chapter`, `section`, `article`, `paragraph` and `point`. It doesn't fix their order. A level has a number (`num`), a `heading` if it needs one, and either more levels or a `content` element with the words. If no name fits, `hcontainer` is a general level that the publisher names.

Each part can have an `eId`, an identifier that repeats its position. `art_3__para_1` is paragraph 1 of article 3. It lets other documents cite that exact place. If the parts are renumbered later, `wId` keeps the earlier identifier.

### How a law changes

A law is changed by another document, which says for example that article 3 is replaced. That order is marked up in the amending act with `mod`, and the new wording is quoted inside it. The amended law then gets a new expression.

The `lifecycle` of a document lists what happened to it. Each `eventRef` has a date, a source and a type, which can be `generation`, `amendment` or `repeal`. The `contains` attribute on the act says what the file holds:

- `originalVersion`: the text as it was approved
- `singleVersion`: the text as it stood after certain amendments
- `multipleVersions`: passages from several versions side by side, each linked to the period when it applied

The date when a law was passed, the date when it enters into force and the dates when it has effect can all differ. `temporalData` groups them into intervals, and a part of the text can point to its interval with `period`.

### People, roles and other documents

The text of a debate may say "the minister" or just give a surname. The `references` in the metadata list who and what is meant, with elements such as `TLCPerson`, `TLCRole`, `TLCOrganization` and `TLCConcept`. TLC stands for top level class. The text then points to these entries. In a debate, `speech` has `by` for the person and `as` for the role they spoke in, since the same person may be a minister one year and a member of the opposition the next.

References to other laws are marked with `ref`, with the address in `href`.

### Judgments, debates and other documents

Other documents have the same kind of `meta`, but a different main part:

- `judgment` has sections for the `background` of the case, the `motivation` (the court's reasoning) and the `decision`, among others.
- `debate` is a record of a sitting, divided into sections with speeches, questions and answers.
- `amendment` is a proposal to change a bill.
- `officialGazette` and `documentCollection` hold several documents, each with its own metadata.
- `doc` is for anything without a type of its own.

### Example

This fragment has the identification and one article of a fictional act. `xx` is a code that no country uses.

```xml
<identification source="#editor">
  <FRBRWork>
    <FRBRthis value="/akn/xx/act/2024-03-12/7/!main"/>
    <FRBRuri value="/akn/xx/act/2024-03-12/7"/>
    <FRBRdate date="2024-03-12" name="approval"/>
    <FRBRauthor href="#parliament"/>
    <FRBRcountry value="xx"/>
  </FRBRWork>
  <FRBRExpression>
    <FRBRthis value="/akn/xx/act/2024-03-12/7/eng@2025-01-01/!main"/>
    <FRBRuri value="/akn/xx/act/2024-03-12/7/eng@2025-01-01"/>
    <FRBRdate date="2025-01-01" name="amendment"/>
    <FRBRauthor href="#parliament"/>
    <FRBRlanguage language="eng"/>
  </FRBRExpression>
  <!-- FRBRManifestation goes here -->
</identification>

<article eId="art_3">
  <num>Article 3</num><heading>Opening hours</heading>
  <paragraph eId="art_3__para_1">
    <num>1.</num>
    <content><p>The harbour is open from 06:00 to 22:00.</p></content>
  </paragraph>
</article>
```

The work is act 7, approved on 12 March 2024. The expression is its English text after an amendment of 1 January 2025. `FRBRthis` is the address of the main document, without any annexes. `#editor` and `#parliament` point to entries in `references`, which the fragment leaves out. To cite the rule on opening hours, another document can combine the address of the act with `art_3__para_1`.

### What is left out

The diagram leaves out the optional parts of an act and most of the metadata. The fragment also needs the `akomaNtoso`, `act`, `meta` and `body` elements around it to be a full document. The documentation covers:

- **All document types:** see the [sections for each structure](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html#_Toc409027928).
- **Addresses and identifiers:** they have their own specification, the [naming convention](https://docs.oasis-open.org/legaldocml/akn-nc/v1.0/akn-nc-v1.0.html).
- **Versions over time:** see [modifications and versioning](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html#_Toc523925050) and the [metadata about changes](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html#_Toc523925062).
- **Publication and procedure:** the [other metadata](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html#_Toc523925055) includes the official gazette where a law appeared and the steps it went through.
- **Annexes and tables:** a document can have attachments, which may be whole documents themselves.
- **Every element:** the [schema reference](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part2-specs.html) lists them.
