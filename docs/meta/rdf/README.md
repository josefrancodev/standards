# RDF

The Resource Description Framework is a way to write down facts so that data from different places can be joined. Every fact is a short statement with three parts: a thing, a property and a value.

- **Documentation:** [RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/), with an easier [primer](https://www.w3.org/TR/rdf11-primer/)
- **Publisher:** [W3C](https://www.w3.org/groups/wg/rdf-star/)
- **Version:** 1.1, 25 February 2014. [Version 1.2](https://www.w3.org/TR/rdf12-concepts/) is a candidate and not yet final
- **License:** [W3C document licence](https://www.w3.org/Consortium/Legal/copyright-documents), with royalty-free commitments from working group members. The group that wrote it lists [no patent disclosures](https://www.w3.org/2004/01/pp-impl/46168/status)

## Purpose

Two databases rarely fit together. Their tables have different columns, and each has its own numbers for the same things. RDF avoids both problems. All data has the same simple shape, and things are named with web addresses, which mean the same everywhere. Two sets of facts can then be combined by putting them side by side.

## When to use it

Use it when data comes from many sources, when others should be able to link to yours, or when you can't know in advance which properties you will need.

It is more than you need for data that stays inside one application. A normal database is simpler and often faster there. For an API, plain JSON described with [JSON Schema](../json-schema/README.md) is easier for most developers.

## Context

RDF is the base of what is called linked data or the semantic web. [Wikidata](https://www.mediawiki.org/wiki/Wikibase/Indexing/RDF_Dump_Format) offers its content in RDF, and many libraries, museums and public bodies publish data this way.

RDF itself has almost no words for describing things. Those come from vocabularies, such as [Schema.org](../schema-org/README.md), [Dublin Core](../dublin-core/README.md) and [CIDOC CRM](../../heritage/cidoc-crm/README.md).

## Data model

The unit of RDF is the triple: a subject, a predicate and an object. "The Tide Book was written by Alice" is one triple. A set of triples is a graph, because the object of one can be the subject of the next, and together they form a network.

```mermaid
classDiagram
  class Dataset
  class Graph
  class Triple {
    subject
    predicate
    object
  }
  class IRI
  class Literal {
    lexical form
    datatype
    language tag
  }
  class BlankNode["Blank node"]

  Dataset "1" --> "1..*" Graph : contains
  Graph "1" --> "*" Triple : is a set of
  Triple --> IRI : subject, predicate, object
  Triple --> Literal : object
  Triple --> BlankNode : subject, object
```

The boxes and fields are the standard's own terms. The labels on the three lower arrows show which part of a triple each kind of value can be.

### Names that work everywhere

An IRI is a web address that may contain letters from any script. RDF uses it as a name for a thing, and the thing can be anything: a book, a person or an idea. The same IRI always means the same thing, wherever it appears. A plain number such as `4711` can't do that, because another database may use it for something else.

The predicate is always an IRI too. "Title" could mean many things, but `https://schema.org/name` has one definition that anyone can look up.

An IRI doesn't have to open a page. It is good practice, though, because people can then find out more.

### Values

A literal is a plain value, such as a text, a number or a date. It has a datatype, so that software knows that `2024-03-01` is a date. Text can have a language tag instead, such as `en`, so the same title can be given in several languages. A literal can only be the last part of a triple: you can say that a book has a title, but nothing more about the title itself.

### Things without a name

Sometimes a thing has no name of its own. For "the book has a publisher, which is based in Lisbon", you may not know or care who the publisher is. A blank node stands for such a thing. It only means something inside its own file, so nobody else can refer to it. Use an IRI whenever others might want to.

### Joining data

Suppose that a library publishes facts about a book and a festival publishes a list of its speakers. If both use the same IRI for Alice, a program that loads both files knows that the speaker wrote the book. Nobody had to agree on a common table first.

The hard part is using the same IRI. If each side made up its own, someone has to state that the two are the same person.

Missing facts need care as well. If a graph doesn't mention a second author, it doesn't say that there isn't one. Another source may know more.

### One model, many formats

People often think that RDF is a file format. It is a model, and there are several ways to write it down. [Turtle](https://www.w3.org/TR/turtle/) is compact and easy to read, and [JSON-LD](https://www.w3.org/TR/json-ld11/) looks like ordinary JSON. A program can change one into the other without losing any facts.

### Example

A fictional library describes a book, in Turtle:

```turtle
@prefix ex: <https://library.example/id/> .
@prefix schema: <https://schema.org/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:tide-book a schema:Book ;
  schema:name "The Tide Book"@en ;
  schema:datePublished "2024-03-01"^^xsd:date ;
  schema:author ex:alice .

ex:alice a schema:Person ;
  schema:name "Alice Example" .
```

The prefixes are only short forms, so `ex:alice` stands for `https://library.example/id/alice`. The letter `a` means "is a kind of". A semicolon means that the next line is about the same subject. There are six triples, which form this graph:

```mermaid
graph LR
  B(["ex:tide-book"]) -->|"a"| K(["schema:Book"])
  B -->|"schema:name"| N["The Tide Book, in English"]
  B -->|"schema:datePublished"| D["2024-03-01, a date"]
  B -->|"schema:author"| A(["ex:alice"])
  A -->|"a"| P(["schema:Person"])
  A -->|"schema:name"| M["Alice Example"]
```

Rounded boxes are IRIs and square ones are literals. Alice is the object of one triple and the subject of two others, which is what connects the two halves. The same six triples look like this in JSON-LD:

```json
{
  "@context": {
    "ex": "https://library.example/id/",
    "schema": "https://schema.org/",
    "xsd": "http://www.w3.org/2001/XMLSchema#"
  },
  "@id": "ex:tide-book",
  "@type": "schema:Book",
  "schema:name": { "@value": "The Tide Book", "@language": "en" },
  "schema:datePublished": { "@value": "2024-03-01", "@type": "xsd:date" },
  "schema:author": {
    "@id": "ex:alice",
    "@type": "schema:Person",
    "schema:name": "Alice Example"
  }
}
```

### What is left out

A dataset can hold several graphs, each with a name, which is useful for recording where facts came from. The [specification](https://www.w3.org/TR/rdf11-concepts/#section-dataset) has the details. Other W3C standards build on RDF:

- **[RDF Schema](https://www.w3.org/TR/rdf-schema/) and [OWL](https://www.w3.org/TR/owl2-overview/):** define your own classes and properties.
- **[SPARQL](https://www.w3.org/TR/sparql11-query/):** asks questions of RDF data.
- **[SHACL](https://www.w3.org/TR/shacl/):** checks that data has the shape you expect.
