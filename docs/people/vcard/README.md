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

A vCard is a list of properties about one person, organisation, group or place. Most properties can be repeated, because people have several phone numbers and addresses. Each can also carry parameters, which are short notes about it, such as "this is the work number".

```mermaid
classDiagram
  class GROUP["VCARD of a group"] {
    KIND: group
    FN
  }
  class VCARD {
    VERSION
    KIND
    UID
    FN
    BDAY
    PHOTO
  }
  class N {
    family names
    given names
    honorific prefixes
  }
  class ORG {
    name
    units
  }
  class ADR {
    street address
    locality
    postal code
    country name
    TYPE
    PREF
  }
  class TEL {
    number
    TYPE
    PREF
  }
  class EMAIL {
    address
    TYPE
    PREF
  }

  GROUP --> "*" VCARD : MEMBER
  VCARD --> "0..1" N
  VCARD --> "*" ORG
  VCARD --> "*" ADR
  VCARD --> "*" TEL
  VCARD --> "*" EMAIL
```

In a real file there are no nested boxes. `N`, `ORG`, `ADR`, `TEL` and `EMAIL` are properties like the others, drawn apart to show what they hold. The names in lowercase are plain descriptions, and the ones in capitals belong to the standard.

### Who the card is about

`KIND` says what the card describes: an `individual` (the default), an `org`, a `group` or a `location`.

Every card has at least one `FN`, the name to display. `N` holds the same name in parts: family names, given names, additional names, and titles before and after. With the parts, an app can sort contacts by family name. They can't say how the whole name should be written, because the order varies between cultures, so `FN` gives that.

`UID` identifies the person or thing across address books, so that two copies of a card can be matched even if the name has changed. `REV` says when the card was last revised.

### Ways to reach them

`TEL`, `EMAIL` and `ADR` hold phone numbers, email addresses and postal addresses. `IMPP` is for instant messaging, and `LANG` gives the languages to use when contacting them.

Two parameters help to choose between several values. `TYPE` can be `work` or `home`, and for a phone also `cell`, `voice`, `fax` or `text`, among others. `PREF` is a rank from 1 to 100, where 1 is the most preferred.

`ADR` is one value with seven parts, always in the same order and separated by semicolons. An empty part keeps its semicolon. The first two, for the post office box and the flat or suite, should be left empty because apps handle them inconsistently.

### Organisations, groups and relations

`ORG` names the person's employer or other organisation, followed by its units, one level at a time. `TITLE` is their job title and `ROLE` the part they play.

An organisation and a group are different kinds of card. An `org` is a single entity, such as a company or a department. A `group` is a set of others, such as a family or a mailing list, and only a group can have `MEMBER` properties. Each one is a link, for example to the `UID` of another card. Details on a group card belong to the group, so its `EMAIL` could be a shared address.

`RELATED` links a card to another person, with a `TYPE` such as `spouse`, `child`, `colleague` or `emergency`.

### Example

This file has two cards, for a fictional museum worker and her team:

```vcard
BEGIN:VCARD
VERSION:4.0
UID:urn:uuid:5f0c2f1e-8a3b-4d67-9c21-7e4b1a90d3f2
FN:Dr. Tessa Quill
N:Quill;Tessa;;Dr.;
BDAY:--0415
ORG:Example Museum;Conservation
TITLE:Paper conservator
TEL;VALUE=uri;TYPE=cell;PREF=1:tel:+44-7700-900142
TEL;VALUE=uri;TYPE="work,voice":tel:+44-20-7946-0018
EMAIL;TYPE=work:tessa@example.org
ADR;TYPE=work:;;12 Quay Street;Exampleton;;EX1 2MP;United Kingdom
END:VCARD
BEGIN:VCARD
VERSION:4.0
KIND:group
FN:Conservation team
EMAIL:conservation@example.org
MEMBER:urn:uuid:5f0c2f1e-8a3b-4d67-9c21-7e4b1a90d3f2
END:VCARD
```

Tessa's card has no `KIND`, so it is about an individual. Her mobile is the preferred number. Her birthday, `--0415`, is 15 April with no year. The address starts with two empty parts, and has another empty one where the region would go. The team's card points to hers through `MEMBER`, and has an email address of its own.

### What is left out

[RFC 6350](https://www.rfc-editor.org/info/rfc6350) also has:

- **[Other personal details](https://www.rfc-editor.org/rfc/rfc6350#section-6.2):** nicknames, anniversaries and gender.
- **[Location](https://www.rfc-editor.org/rfc/rfc6350#section-6.5):** coordinates and time zone.
- **[Notes, links and tags](https://www.rfc-editor.org/rfc/rfc6350#section-6.7):** free text, web addresses, categories and sounds.
- **[Security](https://www.rfc-editor.org/rfc/rfc6350#section-6.8) and [calendars](https://www.rfc-editor.org/rfc/rfc6350#section-6.9):** public keys, and links to a person's calendar or busy times in [iCalendar](../../calendar/icalendar/README.md) format.
- **[Synchronisation](https://www.rfc-editor.org/rfc/rfc6350#section-7):** how to merge copies of a card that were edited on different devices.

Later updates add more. [RFC 9554](https://www.rfc-editor.org/info/rfc9554), for example, adds pronouns, social media profiles and more detailed name and address parts.
