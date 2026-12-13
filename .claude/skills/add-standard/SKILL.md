---
name: add-standard
description: Add a published standard to this repository, from choosing its domain and checking that it is open, to writing its README and data model diagram. Use whenever the user wants to add, document, describe or include a standard, specification, schema, vocabulary, ontology, protocol or format in the docs, even if they only name one ("let's do MusicBrainz next", "what about vCard?").
---

# Add a standard

Each standard gets its own folder:

```
docs/<domain>/<standard>/
├── README.md         what the standard is, with links to its documentation
└── data-model.puml   simplified diagram, if the standard has a data model
```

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

```markdown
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

<A few sentences to help read the diagram, linking to [data-model.puml](data-model.puml).>
```

Keep it to about one screen. This is a rough description that helps someone decide whether the standard is relevant, and the documentation covers the rest. Leave out "Data model" if the standard doesn't have one.

Open every link to confirm that it works and shows what you say it does. Prefer the publisher's stable "latest version" address over a dated one. For an RFC, use its `rfc-editor.org/info/` page, which lists updates and replacements.

## 4. Draw the data model

Most standards have a data model, even when it is described as a format or vocabulary. If this one does, create `data-model.puml`.

The diagram should let a newcomer grasp the standard in under a minute. It is a sketch of the main ideas, so leave things out freely:

- Show about 5 to 10 core entities, and fewer if the standard is small.
- Give each entity only its 3 to 6 most telling fields.
- Label relations with plain verbs, and add cardinalities.
- Keep the standard's own entity and field names, so readers can find them in the documentation. If it doesn't name something, use a plain label and say so in the note.
- Add a note saying what was left out.

This example shows the right level of detail:

```plantuml
@startuml
title iCalendar: simplified data model

hide circle
hide empty members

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

note as Omitted
  Left out: journals, free/busy
  and time zone definitions.
end note
@enduml
```

Render it to a temporary folder outside the repository and look at the image. Fix crossing lines, overlapping labels and anything that takes effort to follow. Use a local `plantuml`, or Docker:

```bash
docker run --rm -i plantuml/plantuml -tpng -pipe < data-model.puml > <temp-folder>/data-model.png
```

Don't send the diagram to the public PlantUML server without asking. If you can't render it, say so in the report.

## 5. Update the index

Add the standard to `docs/README.md`, under a heading for its domain. Keep domains and standards in alphabetical order.

```markdown
## people

- [vCard](people/vcard/README.md): contact details for people and organisations
```

## 6. Report

Tell the user which domain you chose and why, what shows that the standard is open (with the link), and which files you created. Don't commit unless asked.
