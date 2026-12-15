<div align="center">

# Standards

**Plain-language guides to open standards in domains such as health, finance, music and software.**

[Browse all the standards](docs/README.md) · [Find a standard](#find-a-standard) · [What a guide looks like](#what-a-guide-looks-like) · [Contributing](#contributing)

</div>

---

Each guide helps you decide whether a standard is relevant to you. If the standard has a data model, the guide also explains it with a diagram and a short example, so you can learn how the domain works.

## Find a standard

| If you want to... | Read about |
|---|---|
| Add events to people's calendars | [iCalendar](docs/calendar/icalendar/README.md) |
| Publish public transport timetables | [GTFS Schedule](docs/transport/gtfs/README.md) |
| Exchange health records between systems | [FHIR](docs/health/fhir/README.md) |
| Describe artists, recordings and releases | [MusicBrainz](docs/music/musicbrainz/README.md) |
| Send orders and invoices to other companies | [UBL](docs/commerce/ubl/README.md) |
| Put places and shapes on a map | [GeoJSON](docs/geography/geojson/README.md) |
| Connect separate social networks | [ActivityPub](docs/social/activitypub/README.md) |
| Let people sign in with an existing account | [OpenID Connect](docs/identity/openid-connect/README.md) |
| Connect AI applications to tools and data | [MCP](docs/ai/mcp/README.md) |
| List the components in your software | [CycloneDX](docs/software/cyclonedx/README.md) or [SPDX](docs/software/spdx/README.md) |

These are only a few of them. See [all the standards](docs/README.md), or go straight to a domain:

<details>
<summary><b>All domains</b></summary>
<br>

[AI](docs/README.md#ai) · [API](docs/README.md#api) · [Audiovisual](docs/README.md#audiovisual) · [Biology](docs/README.md#biology) · [Calendar](docs/README.md#calendar) · [Commerce](docs/README.md#commerce) · [Construction](docs/README.md#construction) · [Education](docs/README.md#education) · [Finance](docs/README.md#finance) · [Genealogy](docs/README.md#genealogy) · [Geography](docs/README.md#geography) · [Government](docs/README.md#government) · [Health](docs/README.md#health) · [Heritage](docs/README.md#heritage) · [Identity](docs/README.md#identity) · [Industry](docs/README.md#industry) · [IoT](docs/README.md#iot) · [Law](docs/README.md#law) · [Messaging](docs/README.md#messaging) · [Meta](docs/README.md#meta) · [Music](docs/README.md#music) · [Observability](docs/README.md#observability) · [People](docs/README.md#people) · [Publishing](docs/README.md#publishing) · [Research](docs/README.md#research) · [Security](docs/README.md#security) · [Social](docs/README.md#social) · [Software](docs/README.md#software) · [Syndication](docs/README.md#syndication) · [Transport](docs/README.md#transport) · [Web](docs/README.md#web)

</details>

## What a guide looks like

The first screen covers the basics: what problem the standard solves, when to use it and who uses it, with links to the official documentation and licence terms.

The rest is a tour of the data model. This is a simplified part of the diagram from the [iCalendar guide](docs/calendar/icalendar/README.md):

```mermaid
classDiagram
  class VCALENDAR {
    VERSION
    PRODID
  }
  class VEVENT {
    SUMMARY
    DTSTART
    DTEND
    RRULE
  }
  class VTODO {
    SUMMARY
    DUE
    STATUS
  }
  class VALARM {
    ACTION
    TRIGGER
  }

  VCALENDAR --> "*" VEVENT : contains
  VCALENDAR --> "*" VTODO : contains
  VEVENT --> "*" VALARM : contains
  VTODO --> "*" VALARM : contains
```

A calendar contains events and tasks, and both can have reminders. The guide goes on to explain time zones, repeating events and invitations, then works through a short example.

Some standards also say who sends what, and in which order. Their guides show this as a sequence diagram, as in the [MQTT guide](docs/iot/mqtt/README.md#message-flow).

Very large models, such as FHIR, are only covered in outline.

## What is included

The standards here can be read in full at no cost, and their publishers don't charge for implementing them. This leaves out standards that are only available behind a paywall, as many from ISO and IEC are.

Terms still differ. Some standards ask you to accept a free licence first, and some make no promise about patents. Each guide links to the terms, so check them before you build on a standard.

The guides are summaries in our own words. If one disagrees with the publisher's documentation, trust the documentation.

## Contributing

You can add a standard, or correct a guide that is wrong or out of date. [CONTRIBUTING.md](CONTRIBUTING.md) explains how.

## License

The guides are under [CC BY 4.0](LICENSE): you can share and adapt them, including commercially, if you give credit. The standards themselves have their own terms, which each guide links to.

© José Franco
