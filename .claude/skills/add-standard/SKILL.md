---
name: add-standard
description: Add a published standard to this repository, from choosing its domain and checking that it is open, to writing its README and data model diagram. Use whenever the user wants to add, document, describe or include a standard, specification, schema, vocabulary, ontology, protocol or format in the docs, even if they only name one ("let's do MusicBrainz next", "what about vCard?").
---

# Add a standard

Each standard gets one file, `docs/<domain>/<standard>/README.md`. It says what the standard is, links to its documentation and, if the standard has a data model, explains that model well enough for a reader to learn the domain from it. If the standard also says who sends what and in which order, the page shows that too.

Work through the steps in order. Steps 1 and 2 can end the process, so create no files until both are settled.

## 1. Identify the domain

First look through `docs/`. If the standard is already there, stop and offer to update it instead.

A domain is one subject, written as one lowercase word: `people`, `iot`, `industry`, `music`, `film`, `tv`. Don't join subjects (`film-and-tv`). Reuse an existing domain when it fits, so that `film` and `movies` don't end up side by side.

`meta` is the only exception. It holds standards that are cross-domain by design, such as a date format or a general-purpose vocabulary. It is not a fallback for when the domain is unclear.

If more than one domain is plausible, or none clearly fits, ask the user and offer the candidates. For a standard that spans related domains, a broader word such as `broadcasting` can be one of them. The domain decides where people will look for the standard, and that is the user's call.

## 2. Verify that it is open

The standard must pass both tests:

- **Free to read:** the full specification is public at no cost, without a paid membership.
- **Free to implement:** anyone may implement it royalty-free, including commercially.

The specification doesn't need a licence that allows modified versions. W3C Recommendations and IETF RFCs pass, for example, while paywalled ISO and IEC standards don't.

Check the publisher's own licence, copyright and patent pages. Memory and third-party summaries aren't enough, because terms change and free summaries of paid standards are common. If the publisher's site blocks automated requests, use search results that quote its pages, and tell the user that you couldn't open them directly.

Publishers such as the IETF grant no explicit patent licence. No known royalty claims in their patent disclosures is enough to pass, but say that this is the basis.

- **It fails either test:** reject it. Tell the user which test failed, link to the evidence, and suggest an open alternative if there is one.
- **The terms are missing or unclear:** tell the user what you found and ask how to proceed.

## 3. Write the README

Name the folder after the standard's common short name, in kebab-case (`vcard`, `schema-org`).

Link to the standard and describe it in your own words. Never copy its text, tables, schemas or files, even if its licence allows it: copies go out of date, and the publisher's documentation is the source of truth. Using the names of its entities and fields is fine.

Use this template:

````markdown
# <Name>

<One or two sentences: what it is.>

- **Documentation:** <link>
- **Publisher:** <organisation>
- **Version:** <version, date>
- **License:** <name of the terms, linked>

## Purpose

<The problem it solves.>

## When to use it

<Where it fits, and where it doesn't.>

## Context

<Who uses it, in which systems, and which standards it relates to.>

## Data model

<A few sentences with the main idea.>

```mermaid
<The overview diagram from step 4.>
```

### <A domain idea, such as "Trips and stop times">

<The guided tour from step 4, with one subsection for each group of entities.>

### Example

<A short sample in the standard's own format, and what it shows.>

### What is left out

<What the section simplifies or leaves out, with links to the documentation.>

## Message flow

<Only if the standard defines an exchange. Who takes part, and what they are trying to do.>

```mermaid
<The sequence diagram from step 5.>
```

### <An idea about the exchange, such as "When a message is lost">

<Why the order matters, and what happens when something goes wrong. See step 5.>
````

Keep everything above "Data model" to about one screen. That part helps someone decide whether the standard is relevant. "Data model" and "Message flow" come last and can be longer, because they are for readers who want to learn how the domain works. Leave out either one if the standard doesn't have it.

Open every link to confirm that it works and shows what you say it does. Prefer the publisher's stable "latest version" address over a dated one. For an RFC, use its `rfc-editor.org/info/` page, which lists updates and replacements.

## 4. Explain the data model

Most standards have a data model, even when it is described as a format or vocabulary. If this one does, explain it in the README's "Data model" section. Write for someone who doesn't know the domain: after reading it, they should understand what the things in it are, how they relate and why. The [GTFS page](../../../docs/transport/gtfs/README.md) is a good one to follow.

How much to cover depends on the size of the model:

- **Small**, such as GeoJSON or RSS: nearly all of it.
- **Medium**, such as GTFS or iCalendar: every core entity, with the optional areas summarised.
- **Very large**, with a hundred or more entities, such as FHIR or UBL: the backbone and one typical use. Then list the other areas in a line each, with links to the documentation.

Check every entity, field, value and cardinality against the documentation for the version named on the page.

### Overview diagram

Draw the core of the model as a Mermaid class diagram. GitHub renders Mermaid directly, so there are no image or source files to maintain.

The diagram should let a newcomer grasp the standard in under a minute. It is a sketch of the main ideas, and the tour adds the detail:

- Show about 5 to 12 core entities, and fewer if the standard is small.
- Give each entity only its 3 to 6 most telling fields.
- Label relations with plain verbs, or with the standard's own names for them. Add cardinalities if the standard defines them.
- Keep the standard's own entity and field names, so readers can find them in the documentation. If it doesn't name something, use a plain label and say so below the diagram.

This example shows the right level of detail:

```mermaid
classDiagram
  class VCALENDAR {
    PRODID
    VERSION
  }
  class VEVENT {
    UID
    SUMMARY
    DTSTART
    DTEND
    RRULE
  }
  class VTODO {
    UID
    SUMMARY
    DUE
    STATUS
  }
  class VALARM {
    ACTION
    TRIGGER
  }

  VCALENDAR "1" --> "*" VEVENT : contains
  VCALENDAR "1" --> "*" VTODO : contains
  VEVENT "1" --> "*" VALARM : reminds with
  VTODO "1" --> "*" VALARM : reminds with
```

Render every diagram to a temporary folder outside the repository and look at the image. Fix crossing lines, overlapping labels and anything that takes effort to follow. Use a local `mmdc`, or Docker:

```bash
awk '/^```mermaid/{n++; p=(n==1); next} /^```$/{p=0} p' README.md \
  | docker run --rm -i minlag/mermaid-cli -i - -o - -e png > <temp-folder>/data-model.png
```

This renders the first diagram on the page. Change `n==1` to pick another one.

Don't send a diagram to a public rendering service without asking. If you can't render it, say so in the report.

### Guided tour

Follow the diagram with about 3 to 6 subsections, each on a group of related entities. Aim for 400 to 900 words in total, and fewer for a small standard. Name a subsection after the idea in the domain ("Trips and stop times"), not only after the entity.

For each group, cover what helps a newcomer:

- what the thing is in the real world, with a concrete case
- the fields that matter, and what they mean
- the common values, when a field has a fixed list that says something about the domain
- why it is modelled this way, and what people tend to confuse

Use prose, and keep lists for things that really are lists, such as statuses. Don't list every field, as that is the documentation's job. Add a second, smaller diagram only when a group matters and the overview can't show it clearly.

### Example

Show one small, realistic case in the standard's own format, in about 10 to 25 lines. Then trace it through the model in a few sentences. Make the data up yourself, and don't copy or adapt an example from the documentation. Use reserved names and numbers where they exist, such as `example.org`. Check that it parses and, if the publisher has a schema or validator that runs locally, that it is valid. If it is only a fragment, say so.

### What is left out

End by saying what the diagram and the tour simplify or leave out, and link to the documentation for the main areas that a reader may want next.

## 5. Explain the message flow

Some standards define a sequence of events as well as data: a handshake, a request and its answer, or a chain of business documents. Add a "Message flow" section if the publisher's own documentation says which messages or requests pass between the parties, and in what order. A format that other systems happen to send doesn't qualify, and neither does a standard that describes other systems' messages, such as OpenAPI. If another standard defines the exchange, link to that one instead. The [MQTT page](../../../docs/iot/mqtt/README.md#message-flow) is a good one to follow.

Say who takes part, then draw the usual case as a Mermaid sequence diagram:

- Show 2 to 4 participants and about 5 to 12 messages.
- Use the standard's own names for messages and requests.
- Use solid arrows (`->>`) for messages and requests, and dashed arrows (`-->>`) for replies.
- Use `alt`, `opt` and `loop` for choices, optional steps and repeats, but only where they teach something.
- Keep message text short. Avoid `;` in it and write `#` as `#35;`, because Mermaid treats them as syntax.

This example shows the right level of detail:

```mermaid
sequenceDiagram
  participant P as Publisher
  participant S as Server
  P->>S: PUBLISH (QoS 2)
  S-->>P: PUBREC
  P->>S: PUBREL
  S-->>P: PUBCOMP
```

Follow it with 1 to 3 short subsections, about 150 to 400 words in total. Explain why the order matters, and what happens when a message is lost, refused or late. Add a second, smaller diagram only when one exchange can't be shown clearly in the first. Reuse the case from the data model's example, so that both sections tell one story. If the standard has no data model, this section can also hold the example and "What is left out".

Say which parts the standard requires and which only show a typical case. Check every message name, reply and order against the documentation. Render the diagram as in step 4. End with what the flow leaves out, with links.

## 6. Update the index

Add the standard to `docs/README.md`. The file starts with a contents list that links to each domain. Each domain then has a heading, a short paragraph and a table with one row per standard. Keep the contents list, domains and rows in alphabetical order.

If the domain is new, write its paragraph in one or two sentences. Describe the subject, not the standard you are adding, so that the text stays true as more are added. If it could be confused with another domain, say what belongs in the other one.

Capitalize the domain in the heading the way it is normally written: `People`, `IoT`, `TV`. The folder name stays lowercase.

```markdown
## People

Information about individuals and how to reach them.

| Standard | Description |
|---|---|
| [vCard](people/vcard/README.md) | Contact details for people and organisations |
```

Also add the new domain to the contents list, with the heading in lowercase as the link target: `- [People](#people)`. The list only has domains, so a standard in an existing domain doesn't change it.

The root `README.md` has a line of links to every domain. Add a new domain there too, in alphabetical order: `[People](docs/README.md#people)`. Its table of examples is only a selection, so a new standard doesn't need a row.

## 7. Report

Tell the user which domain you chose and why, what shows that the standard is open (with the link), and which files you created. Commit only when asked, with one standard per commit.
