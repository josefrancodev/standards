# CIDOC CRM

The CIDOC Conceptual Reference Model is an ontology for cultural heritage: a set of defined concepts and relations for describing objects, people, places and events of the past. It is used to connect information that different institutions record in different ways.

- **Documentation:** [Last official release](https://cidoc-crm.org/get-last-official-release), with a [browsable version](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html)
- **Publisher:** [CIDOC CRM Special Interest Group](https://cidoc-crm.org/), a working group of CIDOC, the documentation committee of the International Council of Museums
- **Version:** 7.1.3, February 2024. [Later versions](https://cidoc-crm.org/versions-of-the-cidoc-crm) are drafts
- **License:** CC BY 4.0, as stated in the [document itself](https://cidoc-crm.org/Version/version-7.1.3). No patent terms were found

ISO publishes its own edition as ISO 21127:2023. Version 7.1.3 is the free edition that corresponds to the ISO standard.

## Purpose

One museum may record a painter in a field called "artist", while another describes a commission, a workshop and a date. CIDOC CRM provides a common meaning behind both, so the records can be combined without losing detail. It does this by describing events: a painting isn't simply linked to a painter, but to the production that created it, which someone carried out at a place and time.

## When to use it

Use it to bring together collections data from several sources, or to record in detail how something is known to have been made, owned or moved.

It is a conceptual model, so it doesn't tell you which fields to fill in or which software to use. For a simple catalogue it is usually too much. [Linked Art](https://linked.art/model/) uses a smaller selection of CIDOC CRM.

## Context

The group's [use cases](https://cidoc-crm.org/useCasesPage) include Arches, ResearchSpace and the German Digital Library. Its site also lists [compatible ontologies](https://cidoc-crm.org/crm-compatible-ontologies).

## Data model

A museum label may say "silver bowl, made in Harbour Town in the 1650s". The place and the date are facts about an event, the making of the bowl. CIDOC CRM describes that event explicitly, and connects people, places, dates and things through it.

The model has 81 classes, numbered with an E, and 160 properties that link them, numbered with a P. The diagram shows how the making of an object is described.

```mermaid
classDiagram
  class E22["E22 Human-Made Object"]
  class E41["E41 Appellation"]
  class E55["E55 Type"]
  class E57["E57 Material"]
  class E12["E12 Production"]
  class E39["E39 Actor"]
  class E53["E53 Place"]
  class E52["E52 Time-Span"]

  E41 <-- E22 : P1 is identified by
  E55 <-- E22 : P2 has type
  E57 <-- E22 : P45 consists of
  E22 <-- E12 : P108 has produced
  E12 --> E39 : P14 carried out by
  E12 --> E53 : P7 took place at
  E12 --> E52 : P4 has time-span
```

The boxes have no fields, because even a name or a type is a link to another class. Most of the properties are defined on more general classes and inherited by the ones drawn here. `P108 has produced` leads to `E24 Physical Human-Made Thing`, and `E22` is one kind of that. The diagram shows no cardinalities, because the standard gives them only to clarify meaning and advises treating every property as optional and repeatable.

### Things that last and things that happen

Nearly everything in the model falls into one of two groups. A persistent item keeps its identity over time, such as a bowl, a person or a poem. A temporal entity happens over a stretch of time, such as a battle, a sale or the Bronze Age. The two meet when persistent items are present at events.

```mermaid
classDiagram
  class E1["E1 CRM Entity"]
  class E2["E2 Temporal Entity"]
  class E77["E77 Persistent Item"]
  class E4["E4 Period"]
  class E5["E5 Event"]
  class E7["E7 Activity"]
  class E39["E39 Actor"]
  class E70["E70 Thing"]
  class E18["E18 Physical Thing"]
  class E28["E28 Conceptual Object"]

  E1 <|-- E2
  E1 <|-- E77
  E2 <|-- E4
  E4 <|-- E5
  E5 <|-- E7
  E77 <|-- E39
  E77 <|-- E70
  E70 <|-- E18
  E70 <|-- E28
```

An arrow with a hollow head leads from a specific class to a more general one. The classes between `E70` and its two kinds are left out.

A period is the broadest kind of happening, and an event is a period with clear limits. An activity is an event that someone carries out on purpose. An earthquake is an event, while a sale is an activity.

Among the things, the model separates the physical from the conceptual. A book on a shelf is a physical thing, and the poem printed in it is a conceptual object. The poem can be in many books and survives the loss of one, so the book `P128 carries` the poem. For the same reason, making a physical object is an `E12 Production`, while writing a poem is an `E65 Creation`.

Places, time-spans and dimensions stand outside both groups. They say where, when and how big.

### Reading classes and properties

A specific class inherits the properties of the general ones above it. `E12 Production` is a kind of `E7 Activity`, through `E11 Modification`, so it can use `P14 carried out by`. This lets one search for activities find productions, sales and moves together.

Each property has a direction, and most have a second name for reading it the other way. The production `P108 has produced` the bowl, and the bowl `P108i was produced by` the production.

There is no class for bowls or paintings. Finer distinctions are made with `P2 has type`, which links to an `E55 Type`, a term that can come from a museum's own list or a shared thesaurus. This keeps the model small, and each field can use its own words. Materials (`E57`) are also a kind of type: `silver` is an idea, not a particular lump of metal.

### The making of an object

The production is the centre of the description. `P14 carried out by` links to an actor, which is a person (`E21`) or a group (`E74`), such as a workshop. `P32 used general technique` names a method, such as hammering, and `P126 employed` a raw material.

An unknown maker or place is simply left out. If two people worked at different times or places, the production can be split into parts with `P9 consists of`.

Dates are rarely exact, so `E52 Time-Span` can hold limits. `P82 at some time within` gives the outer limits: the making started no earlier and ended no later. `P81 ongoing throughout` gives the inner ones, a time when it was certainly under way.

### The later life of an object

The history of an object continues as more events:

- `E11 Modification`: it is repaired or altered
- `E8 Acquisition`: its legal owner changes
- `E10 Transfer of Custody`: someone else now keeps it
- `E9 Move`: it goes to another place
- `E6 Destruction`: it is destroyed

Owning, keeping and holding in a place are separate on purpose. A painting on loan changes keeper and place, but not owner.

Often a catalogue only knows the result. The model has shortcuts for this, such as `P52 has current owner`, which links the object straight to an actor. The full path goes through the acquisition, and can say when it happened and who the previous owner was.

### Who says so

Experts can disagree about who made a bowl. `E13 Attribute Assignment` treats a statement as an activity of its own, with a person and a date. Measuring an object (`E16`), assessing its condition (`E14`) and giving it an inventory number (`E15`) are special cases. They show where a piece of information came from.

### Example

This describes a fictional bowl in [RDF](../../meta/rdf/README.md), written as Turtle, with the names from the official RDF Schema version of the model:

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix ex:  <https://example.org/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:bowl a crm:E22_Human-Made_Object ;
  crm:P2_has_type ex:bowls ;
  crm:P45_consists_of ex:silver ;
  crm:P108i_was_produced_by ex:making .

ex:making a crm:E12_Production ;
  crm:P14_carried_out_by ex:workshop ;
  crm:P7_took_place_at ex:harbour-town ;
  crm:P4_has_time-span ex:making-time .

ex:making-time a crm:E52_Time-Span ;
  crm:P82a_begin_of_the_begin "1650-01-01T00:00:00Z"^^xsd:dateTime ;
  crm:P82b_end_of_the_end "1659-12-31T23:59:59Z"^^xsd:dateTime .

ex:bowls a crm:E55_Type .
ex:silver a crm:E57_Material .
ex:workshop a crm:E74_Group .
ex:harbour-town a crm:E53_Place .
```

The bowl has a type and a material of its own. Its maker, place and date belong to `ex:making`, the production. The label only says "1650s", so the time-span has outer limits: the work began no earlier than the start of 1650 and ended no later than the end of 1659. `P82a` and `P82b` exist only in the RDF version, which splits `P82` into a start and an end. A later sale would be added as an `E8 Acquisition`, without changing any of these lines.

### What is left out

This section covers one typical use. The [full list of classes and properties](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html) also has these areas:

- **People and groups:** [birth](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E67), [death](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E69), and [joining](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E85) or [leaving](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E86) a group
- **Names and identifiers:** [appellations](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E41), including [titles](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E35) and [inventory numbers](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E42)
- **Texts and images:** [information objects](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E73), [visual items](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E36) and what they [refer to](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#P67)
- **Collections:** [curated holdings](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E78) and the [activity of looking after them](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E87)
- **Sites and features:** [sites](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E27) and [features attached to something larger](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E26), such as a doorway
- **Measurements and condition:** [dimensions](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E54) and [condition states](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E3)
- **Rights:** [legal rights](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E30) over things
- **Space and time together:** [spacetime volumes](https://cidoc-crm.org/html/cidoc_crm_v7.1.3.html#E92), for the extent of something like an empire as it grows and shrinks

Specialised subjects, such as archaeological excavation, are covered by separate [compatible models](https://cidoc-crm.org/crm-compatible-ontologies).
