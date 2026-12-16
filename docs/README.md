# Standards

Standards are organized by domain.

## Contents

- [AI](#ai)
- [API](#api)
- [Audiovisual](#audiovisual)
- [Biology](#biology)
- [Calendar](#calendar)
- [Commerce](#commerce)
- [Construction](#construction)
- [Education](#education)
- [Finance](#finance)
- [Genealogy](#genealogy)
- [Geography](#geography)
- [Government](#government)
- [Health](#health)
- [Heritage](#heritage)
- [IAM](#iam)
- [Industry](#industry)
- [IoT](#iot)
- [Law](#law)
- [Messaging](#messaging)
- [Meta](#meta)
- [Music](#music)
- [Observability](#observability)
- [People](#people)
- [Publishing](#publishing)
- [Research](#research)
- [Security](#security)
- [Social](#social)
- [Software](#software)
- [Syndication](#syndication)
- [Transport](#transport)
- [Web](#web)

## AI

Artificial intelligence, such as assistants and agents that act for people: how they get instructions, use other systems and work together.

| Standard | Description |
|---|---|
| [A2A](ai/a2a/README.md) | Protocol for AI agents to give each other work |
| [Agent Skills](ai/agent-skills/README.md) | Folders of instructions that teach an AI agent a task |
| [AGENTS.md](ai/agents-md/README.md) | Instructions for AI coding agents, kept with a project's code |
| [MCP](ai/mcp/README.md) | Protocol for connecting AI applications to tools and data |

## API

The interfaces through which programs talk to each other, and how to describe them.

| Standard | Description |
|---|---|
| [AsyncAPI](api/asyncapi/README.md) | Descriptions of event-driven and message-based APIs |
| [OpenAPI](api/openapi/README.md) | Descriptions of HTTP APIs |

## Audiovisual

Films, television and other video, including how works and their versions are identified and described.

| Standard | Description |
|---|---|
| [EIDR](audiovisual/eidr/README.md) | Permanent identifiers for films, TV programmes and their versions |

## Biology

Living things and the evidence of them, from sightings in the wild to specimens in museum collections.

| Standard | Description |
|---|---|
| [Darwin Core](biology/darwin-core/README.md) | Shared terms for records of species, specimens and where they were found |

## Calendar

Dates and scheduling: what happens when, who is invited and how often it repeats.

| Standard | Description |
|---|---|
| [iCalendar](calendar/icalendar/README.md) | Events, tasks and reminders shared between calendar apps |

## Commerce

Buying and selling between organisations, including the paperwork from order to delivery. Payments and financial markets are under Finance.

| Standard | Description |
|---|---|
| [UBL](commerce/ubl/README.md) | Business documents such as orders, invoices and delivery notes |

## Construction

The design, construction and upkeep of buildings and of infrastructure such as bridges and railways.

| Standard | Description |
|---|---|
| [IFC](construction/ifc/README.md) | Data model for buildings and infrastructure, shared between design and construction tools |

## Education

Teaching and training, in schools and at work, and the records of what people have learned.

| Standard | Description |
|---|---|
| [xAPI](education/xapi/README.md) | Records of learning activities from courses, apps and simulations |

## Finance

Payments, trading and financial reporting, mostly between banks, investors, companies and regulators.

| Standard | Description |
|---|---|
| [FIX](finance/fix/README.md) | Messages for electronic trading, such as orders and trade reports |
| [ISO 20022](finance/iso-20022/README.md) | Messages for payments, securities and other financial transactions |
| [XBRL](finance/xbrl/README.md) | Business and financial reports that software can read |

## Genealogy

Family history: who people's ancestors were, how they were related and which sources show it.

| Standard | Description |
|---|---|
| [GEDCOM](genealogy/gedcom/README.md) | File format for exchanging family trees between genealogy programs |

## Geography

Places on the Earth and their shapes, as used in maps and location data.

| Standard | Description |
|---|---|
| [GeoJSON](geography/geojson/README.md) | Places and shapes on a map, described in JSON |

## Government

The work of public bodies and the data they publish about it, such as how public money is spent. Legislation is under Law.

| Standard | Description |
|---|---|
| [Open Contracting Data Standard](government/open-contracting/README.md) | Data about public contracts, from planning to completion |

## Health

Medical care and the records it produces, shared between hospitals, laboratories, insurers and patients.

| Standard | Description |
|---|---|
| [DICOM](health/dicom/README.md) | Medical images such as X-rays and CT scans, and their exchange |
| [FHIR](health/fhir/README.md) | Health records exchanged between systems, such as patients and test results |

## Heritage

Objects, sites and events of the past, as documented by museums, archives and libraries. Family history is under Genealogy.

| Standard | Description |
|---|---|
| [CIDOC CRM](heritage/cidoc-crm/README.md) | Concepts and relations for describing cultural heritage and its history |

## IAM

Identity and access management: who someone is online and what they may do. It covers signing in, giving apps access to accounts and data, and the rules that decide who can use what. Contact details are under People.

| Standard | Description |
|---|---|
| [AuthZEN Authorization API](iam/authzen/README.md) | API for asking a decision service whether someone may do something |
| [OAuth 2.0](iam/oauth-2/README.md) | Permission for an app to use someone's data without their password |
| [OPA](iam/opa/README.md) | Policy engine and language for access rules and other policies |
| [OpenFGA](iam/openfga/README.md) | Access decisions based on relationships between people and resources |
| [OpenID Connect](iam/openid-connect/README.md) | Signing in to an app with an account from another provider |
| [SCIM](iam/scim/README.md) | Creating, updating and removing user accounts and groups in other apps |
| [WebAuthn](iam/webauthn/README.md) | Signing in with a passkey or security key instead of a password |

## Industry

Manufacturing and the machines, components and products involved in it.

| Standard | Description |
|---|---|
| [Asset Administration Shell](industry/asset-administration-shell/README.md) | Digital twins of industrial assets such as machines and products |

## IoT

The Internet of Things: sensors and other connected devices, and how they send and receive data.

| Standard | Description |
|---|---|
| [MQTT](iot/mqtt/README.md) | Lightweight publish and subscribe messaging for devices and applications |

## Law

Legislation, court decisions and other legal texts, along with the debates that lead to them.

| Standard | Description |
|---|---|
| [Akoma Ntoso](law/akoma-ntoso/README.md) | Legal and parliamentary documents such as acts, bills and judgments |

## Messaging

Messages between people, and the systems that deliver them. Messages between devices are under IoT, and social networks are under Social.

| Standard | Description |
|---|---|
| [Email](messaging/email/README.md) | The format of email messages and how servers deliver them |

## Meta

Standards that are cross-domain by design, such as general-purpose vocabularies and ways to describe data.

| Standard | Description |
|---|---|
| [Dublin Core](meta/dublin-core/README.md) | Basic terms for describing any resource, such as title, creator and date |
| [JSON Schema](meta/json-schema/README.md) | Describes and validates the structure of JSON data |
| [RDF](meta/rdf/README.md) | Facts as short statements that can be joined across sources |
| [Schema.org](meta/schema-org/README.md) | General-purpose vocabulary for structured data on the web |

## Music

Recordings and the works behind them, the artists who make them, and the rights and sales data that the music business exchanges.

| Standard | Description |
|---|---|
| [DDEX](music/ddex/README.md) | Messages for exchanging music release, rights and sales data between companies |
| [MEAD](music/mead/README.md) | Descriptive music data such as mood, theme, genre and tempo |
| [MusicBrainz](music/musicbrainz/README.md) | Database schema and identifiers for artists, recordings, releases and works |

## Observability

What running software reports about itself, so that people can see how it behaves and find out what went wrong.

| Standard | Description |
|---|---|
| [OpenTelemetry semantic conventions](observability/opentelemetry-semantic-conventions/README.md) | Shared names for traces, metrics, logs and other telemetry |

## People

Information about individuals and how to reach them.

| Standard | Description |
|---|---|
| [vCard](people/vcard/README.md) | Contact details for people and organisations |

## Publishing

Books and other publications, and the formats they are distributed in. Feeds of new content are under Syndication.

| Standard | Description |
|---|---|
| [EPUB](publishing/epub/README.md) | File format for digital books and other publications |

## Research

Scholarly work and its outputs, such as papers, datasets and software, and how they are cited and found.

| Standard | Description |
|---|---|
| [DataCite Metadata Schema](research/datacite/README.md) | Metadata for citing and finding datasets and other research outputs |

## Security

Weaknesses in software and other systems, and how people share what they know about them. Signing in and access control are under IAM.

| Standard | Description |
|---|---|
| [CVE Record Format](security/cve-record-format/README.md) | Records of publicly known security vulnerabilities |

## Social

Social networks: profiles, posts, followers and the exchange of messages between servers.

| Standard | Description |
|---|---|
| [ActivityPub](social/activitypub/README.md) | Protocol for connecting separate social networks |

## Software

What software is made of: its components, where they came from and how they are licensed. Known vulnerabilities are under Security.

| Standard | Description |
|---|---|
| [CycloneDX](software/cyclonedx/README.md) | Bill of materials for software and other systems, with a focus on security |
| [SPDX](software/spdx/README.md) | Bill of materials for software and other systems, with a focus on licensing |

## Syndication

Ways for a site to announce new content so that other sites and apps can pick it up.

| Standard | Description |
|---|---|
| [RSS](syndication/rss/README.md) | Feeds of a site's latest items, such as articles and podcasts |

## Transport

Moving people and goods, including the routes, timetables and vehicles involved.

| Standard | Description |
|---|---|
| [GTFS Schedule](transport/gtfs/README.md) | Public transport timetables, routes and stops |

## Web

How browsers, websites and servers work together. Descriptions of APIs are under API.

| Standard | Description |
|---|---|
| [HTTP](web/http/README.md) | Requests and responses between clients, such as browsers, and servers |
