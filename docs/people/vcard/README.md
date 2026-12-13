# vCard

A text format for contact details, like an electronic business card. A vCard describes a person, an organisation, a group or a location, and is usually saved as a `.vcf` file.

- **Documentation:** [RFC 6350](https://www.rfc-editor.org/info/rfc6350)
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** 4.0, August 2011, updated by RFC 6868, [RFC 9554](https://www.rfc-editor.org/info/rfc9554) and [RFC 9555](https://www.rfc-editor.org/info/rfc9555)
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/): free to copy and distribute unmodified. They grant no patent rights, and a web search found no patent claims against RFC 6350

## Purpose

Address books store the same details in different ways. vCard gives names, phone numbers, email addresses and postal addresses a common form, so a contact can move between apps and devices without being typed again.

## When to use it

Use it to import, export or share contacts, or to offer contact details as a download.

It describes how to reach someone, so it is a poor fit for detailed records about a person, such as their employment history. If you only need JSON and don't have to work with existing address books, consider [JSContact](https://www.rfc-editor.org/info/rfc9553), a newer IETF standard intended as an alternative.

## Context

Address book apps use it: [Google Contacts](https://support.google.com/contacts/answer/7199294), for example, can export contacts as vCard files. Earlier versions of the format exist too, so check which one the other side supports.

[CardDAV](https://www.rfc-editor.org/info/rfc6352) uses vCard to keep address books on a server. [iCalendar](../../calendar/icalendar/README.md) has a similar text format, for events instead of contacts.

## Data model

A vCard is a flat list of properties. Every vCard must include `VERSION` and `FN`, the name to display. The numbers in brackets say how many times a property can appear.

```mermaid
classDiagram
  direction LR
  class VCARD {
    VERSION [1]
    KIND [0..1]
    UID [0..1]
  }
  class Identification {
    FN [1..*]
    N [0..1]
    NICKNAME [0..*]
    PHOTO [0..*]
    BDAY [0..1]
  }
  class DeliveryAddressing["Delivery addressing"] {
    ADR [0..*]
  }
  class Communications {
    TEL [0..*]
    EMAIL [0..*]
    IMPP [0..*]
    LANG [0..*]
  }
  class Organizational {
    ORG [0..*]
    TITLE [0..*]
    ROLE [0..*]
    MEMBER [0..*]
    RELATED [0..*]
  }

  VCARD -- Identification
  VCARD -- DeliveryAddressing
  VCARD -- Communications
  VCARD -- Organizational
```

The boxes around `VCARD` are a simplification. They follow the headings in the specification, but a real vCard has no such groups. `MEMBER` is only allowed when `KIND` is `group`, and can point to the vCards of the group's members. The diagram leaves out the other properties, such as `NOTE`, `URL` and `GEO`, and the parameters that mark a phone number as, say, work or home.
