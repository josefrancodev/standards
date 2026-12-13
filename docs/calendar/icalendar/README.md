# iCalendar

A text format for calendar data, such as events, tasks and reminders. It is usually saved as an `.ics` file.

- **Documentation:** [RFC 5545](https://www.rfc-editor.org/info/rfc5545)
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** 2.0, September 2009, with later updates listed on the same page
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/): free to copy and distribute unmodified. They grant no patent rights, and a web search found no patent claims against RFC 5545 itself

This page covers RFC 5545 only. A [patent claim that may involve royalties](https://datatracker.ietf.org/ipr/6435/) was filed against a draft that appears to have become [RFC 10051](https://www.rfc-editor.org/info/rfc10051), an add-on for tasks.

## Purpose

People who share a meeting often use different calendar apps. iCalendar gives them a common way to describe what happens, when, in which time zone and how often it repeats, so an event created in one app can be opened in another.

## When to use it

Use it to add events to people's calendars, publish a calendar, or move data between calendar apps.

Repeating events and time zones are harder than they look, so use an existing library to read and write them. iCalendar only describes the data. Use [iTIP](https://www.rfc-editor.org/info/rfc5546) for invitations and replies, and [CalDAV](https://www.rfc-editor.org/info/rfc4791) for keeping calendars on a server.

## Context

Calendar apps use it: [Google Calendar](https://support.google.com/calendar/answer/37118), for example, can import `.ics` files.

Later RFCs extend it, such as [RFC 7986](https://www.rfc-editor.org/info/rfc7986), which adds new properties. For contact details, the related standard is [vCard](../../people/vcard/README.md).

## Data model

A calendar object, `VCALENDAR`, contains one or more components. The main ones are events (`VEVENT`), tasks (`VTODO`), journal entries (`VJOURNAL`) and busy times (`VFREEBUSY`). Events and tasks can have alarms.

```mermaid
classDiagram
  class VCALENDAR {
    PRODID
    VERSION
    METHOD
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
  class VJOURNAL {
    UID
    SUMMARY
    DESCRIPTION
  }
  class VFREEBUSY {
    UID
    DTSTART
    DTEND
    FREEBUSY
  }
  class VTIMEZONE {
    TZID
  }
  class VALARM {
    ACTION
    TRIGGER
    DESCRIPTION
  }

  VCALENDAR --> "0..*" VEVENT : contains
  VCALENDAR --> "0..*" VTODO : contains
  VCALENDAR --> "0..*" VJOURNAL : contains
  VCALENDAR --> "0..*" VFREEBUSY : contains
  VCALENDAR --> "0..*" VTIMEZONE : contains
  VEVENT --> "0..*" VALARM : contains
  VTODO --> "0..*" VALARM : contains
```

Each type of component is optional, but a calendar object needs at least one component. `RRULE` holds the rule for repeating an event. The diagram leaves out many properties, such as `ATTENDEE`, `ORGANIZER` and `LOCATION`, and the parts of `VTIMEZONE` that describe standard and daylight saving time.
