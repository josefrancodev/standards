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

An entry in a calendar app looks simple: a title, a day and two times. To show it correctly, another app also has to know the time zone, the weeks in which it repeats and who is coming. iCalendar stores all of this in components, such as an event or an alarm, which hold properties, such as a title or a start time. The boxes below are components, and the fields are properties.

```mermaid
classDiagram
  class VCALENDAR {
    VERSION
    PRODID
    METHOD
  }
  class VTIMEZONE {
    TZID
  }
  class OFFSET["STANDARD / DAYLIGHT"] {
    DTSTART
    TZOFFSETFROM
    TZOFFSETTO
    RRULE
  }
  class VEVENT {
    UID
    SUMMARY
    DTSTART
    DTEND
    RRULE
    ATTENDEE
  }
  class VTODO {
    UID
    SUMMARY
    DUE
    STATUS
  }
  class VJOURNAL {
    UID
    DTSTART
    DESCRIPTION
  }
  class VFREEBUSY {
    UID
    DTSTART
    DTEND
    FREEBUSY
  }
  class VALARM {
    ACTION
    TRIGGER
  }

  VCALENDAR --> "*" VTIMEZONE : contains
  VCALENDAR --> "*" VEVENT : contains
  VCALENDAR --> "*" VTODO : contains
  VCALENDAR --> "*" VJOURNAL : contains
  VCALENDAR --> "*" VFREEBUSY : contains
  VTIMEZONE --> "1..*" OFFSET : contains
  VEVENT --> "*" VALARM : contains
  VTODO --> "*" VALARM : contains
```

`VCALENDAR` is the outer block, and needs at least one component of any type. It also names the format version and the program that wrote the file (`PRODID`). `STANDARD` and `DAYLIGHT` are two components with the same properties, drawn here as one box.

### Events

A `VEVENT` is something planned for a stretch of time, such as a meeting or a holiday. It has a `DTSTART`, and usually a `DTEND` or a `DURATION`. The end isn't part of the event. A meeting with a `DTEND` of 10:00 leaves 10:00 free, and an all-day event on 1 and 2 August has a `DTEND` of 3 August. All-day events use dates without a time.

The `UID` identifies the event for good, in every app. When a changed copy arrives with the same `UID`, the app can update the event instead of adding a second one. `SEQUENCE` counts the important revisions.

The `STATUS` of an event is `TENTATIVE`, `CONFIRMED` or `CANCELLED`. `TRANSP` says whether it takes up the person's time. A birthday can be `TRANSPARENT`, so the person still appears to be free that day.

### Local time and time zones

A time can be written in three ways:

- `20270112T100000Z`, with a `Z`, is in UTC, the world's reference time.
- `TZID=Asia/Tokyo:20270112T100000` is local time in a named time zone.
- `20270112T100000` alone is "floating": ten o'clock wherever the person is, which suits a reminder to take medicine every morning.

UTC alone isn't enough for events that repeat. If a weekly 9:00 meeting were stored in UTC, it would move by an hour on local clocks whenever summer time began or ended.

A file that uses a `TZID` must include a `VTIMEZONE` that defines it. Inside, each `STANDARD` or `DAYLIGHT` component gives the offset from UTC before and after a clock change, and the rule for when that change happens.

### Repeating events

A weekly class is stored as one event with a rule, not as one event per week. In `RRULE`, `FREQ` is the basic step, such as `DAILY`, `WEEKLY`, `MONTHLY` or `YEARLY`. Other parts refine it: `FREQ=MONTHLY;BYDAY=-1FR` is the last Friday of every month. `COUNT` or `UNTIL` ends the series, and without them it goes on for ever.

`RDATE` adds single dates and `EXDATE` removes them. To move or edit one occurrence, the file adds another `VEVENT` with the same `UID` and a `RECURRENCE-ID`. This holds the time at which the occurrence was originally due, even if it now happens on another day.

### Organisers and attendees

People aren't components. They appear in the `ORGANIZER` property and in one `ATTENDEE` property for each person invited. The value is an address, normally an email address, and details are attached to it as parameters:

- `ROLE` says whether the person leads the meeting, is required, is optional or is only kept informed.
- `PARTSTAT` is their answer, such as `NEEDS-ACTION`, `ACCEPTED`, `DECLINED` or `TENTATIVE`.
- `RSVP=TRUE` asks them to reply.

`PARTSTAT` is easy to confuse with `STATUS`. The organiser sets the status of the whole event, and each attendee has their own answer. When a file is sent as an invitation or a reply, `METHOD` says which it is. The methods are defined by [iTIP](https://www.rfc-editor.org/info/rfc5546).

### Tasks, notes, busy times and reminders

A `VTODO` is a task. It can have a `DUE` time, or no dates at all, and its status goes from `NEEDS-ACTION` to `IN-PROCESS` and `COMPLETED`, or to `CANCELLED`. A `VJOURNAL` is a note attached to a date, such as the minutes of a meeting, and takes up no time.

A `VFREEBUSY` helps people to find a time to meet. It can ask when someone is busy, answer that question or publish busy periods, with no details of the events behind them.

A `VALARM` is a reminder inside an event or a task. Its `TRIGGER` is usually relative, so `-PT15M` means 15 minutes before the start, and the reminder moves if the event does. `ACTION` says whether to play a sound (`AUDIO`), show a message (`DISPLAY`) or send an email (`EMAIL`).

### Example

This is a complete file for a fictional team review, held every second Tuesday in Tokyo:

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Example Org//Team Calendar//EN
BEGIN:VTIMEZONE
TZID:Asia/Tokyo
BEGIN:STANDARD
DTSTART:19700101T000000
TZOFFSETFROM:+0900
TZOFFSETTO:+0900
END:STANDARD
END:VTIMEZONE
BEGIN:VEVENT
UID:team-review-2027@example.org
DTSTAMP:20261214T010000Z
DTSTART;TZID=Asia/Tokyo:20270112T100000
DTEND;TZID=Asia/Tokyo:20270112T110000
SUMMARY:Team review
RRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=TU;COUNT=6
EXDATE;TZID=Asia/Tokyo:20270223T100000
ORGANIZER;CN=Mika:mailto:mika@example.org
ATTENDEE;CN=Leo;PARTSTAT=ACCEPTED:mailto:leo@example.org
BEGIN:VALARM
ACTION:DISPLAY
TRIGGER:-PT15M
DESCRIPTION:Team review
END:VALARM
END:VEVENT
END:VCALENDAR
```

The rule gives six Tuesdays from 12 January 2027, and `EXDATE` takes out 23 February, a public holiday in Japan. That leaves five meetings. Mika organises them, Leo has accepted, and a message appears 15 minutes before each one. The time zone is short because Tokyo doesn't change its clocks, so a single `STANDARD` component is enough.

### What is left out

The tour covers every component, but only some of the properties. [RFC 5545](https://www.rfc-editor.org/info/rfc5545) also describes:

- **[Descriptive properties](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.1):** location, categories, priority, attachments and others.
- **[Recurrence rules](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.10):** the remaining parts of `RRULE`, and how they combine.
- **[Links between components](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.4.5):** `RELATED-TO` can make one task part of another, for example.
- **[Text rules](https://www.rfc-editor.org/rfc/rfc5545#section-3.1):** how long lines are folded and special characters escaped.
- **[Extensions](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.8):** properties added by other standards, or by a single program with an `X-` name.
