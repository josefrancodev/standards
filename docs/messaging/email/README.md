# Email

The standards behind electronic mail. The Internet Message Format says what a message looks like, and the Simple Mail Transfer Protocol (SMTP) says how servers pass it on.

- **Documentation:** [RFC 5322](https://www.rfc-editor.org/info/rfc5322) for the message and [RFC 5321](https://www.rfc-editor.org/info/rfc5321) for SMTP, with [RFC 2045](https://www.rfc-editor.org/info/rfc2045) for attachments
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** October 2008. Replacements for [the format](https://datatracker.ietf.org/doc/draft-ietf-emailcore-rfc5322bis/) and [SMTP](https://datatracker.ietf.org/doc/draft-ietf-emailcore-rfc5321bis/) are approved but, as of December 2026, not yet published
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/): free to copy and distribute unmodified. They grant no patent rights, and the IETF lists no patent claims against either RFC

## Purpose

Anyone with an email address can write to anyone else, whatever company runs their mail. That works because every server accepts messages in the same form and hands them over in the same way. No central service is involved.

## When to use it

Use it to reach people who aren't using your system, and for anything they may want to keep. It is also the usual way to send receipts, reminders and links for a new password.

Email doesn't promise speed, and the sender often can't tell whether a message was read. On its own, it doesn't prove who wrote a message either. For quick conversation, a chat system fits better. To pass data between programs, use [HTTP](../../web/http/README.md) or a message queue.

## Context

Several other standards complete the picture. [IMAP](https://www.rfc-editor.org/info/rfc9051) and the newer [JMAP](https://www.rfc-editor.org/info/rfc8621) let an app read a mailbox on a server. [SPF](https://www.rfc-editor.org/info/rfc7208), [DKIM](https://www.rfc-editor.org/info/rfc6376) and [DMARC](https://www.rfc-editor.org/info/rfc9989) help to detect a faked sender.

Invitations in the [iCalendar](../../calendar/icalendar/README.md) format often travel by email, and [vCard](../../people/vcard/README.md) holds the addresses in a contact list.

## Data model

An email is like a letter. There is an envelope, which the servers use to deliver it, and the letter inside, which the recipient reads. The letter has a header with details such as the subject, and then a body.

```mermaid
classDiagram
  class Envelope {
    MAIL FROM
    RCPT TO
  }
  class Message
  class Header {
    From
    To
    Cc
    Date
    Subject
    Message-ID
  }
  class Body
  class BodyPart["Body part"] {
    Content-Type
    Content-Disposition
    Content-Transfer-Encoding
  }

  Envelope "1" --> "1" Message : delivers
  Message "1" --> "1" Header : starts with
  Message "1" --> "0..1" Body : contains
  Body "1" --> "*" BodyPart : can be split into
  Message "*" --> "*" Message : In-Reply-To, References
```

The fields have the standards' own names, and the other relation labels are descriptions. The envelope comes from SMTP, the body parts from MIME, and the rest from the message format.

### The header

Only two header fields are required: `From`, for the author, and `Date`. `Reply-To` can ask for replies to go to another address.

The recipients are in three fields. `To` is for the people the message is meant for, and `Cc` for others who should see it. `Bcc` is for people whom the others shouldn't know about. Mail programs usually remove that field before sending, so nothing in the message shows that those people received it.

### The envelope and the letter

The envelope has its own sender and recipients, and the servers only use those. They normally match the header, but they don't have to. This explains a lot:

- A `Bcc` recipient is on the envelope and not in the letter.
- A message from a mailing list still has the author's name in `From`, but its envelope says that problems should be reported to the list.
- Anyone can write any name in the letter, just as on paper. That is how fake messages work.

### Conversations

Each message should have a `Message-ID`, which is unique in the world. A reply puts that value in `In-Reply-To`. It also lists the earlier messages in `References`, so a mail program can show the whole conversation in order. The subject line plays no part in this, although some programs look at it too.

### Attachments

The original format only allowed plain text in basic Latin letters. MIME added the rest. `Content-Type` says what the body is, such as `text/html`. A `multipart` body holds several parts, each with its own type.

Two kinds are common. `multipart/mixed` holds different things, such as a text and a file. `multipart/alternative` holds the same content in several forms, such as plain text and HTML, and the program shows the best one that it can. Files are usually turned into text with `base64`, which makes them about a third larger.

### Example

Alice answers Bob and attaches a drawing. She also sends a blind copy to Carol. The attachment is shortened to its first few bytes:

```text
From: Alice <alice@example.org>
To: Bob <bob@example.com>
Date: Mon, 14 Dec 2026 10:15:00 +0000
Subject: Re: Kitchen measurements
Message-ID: <b2f7.1015@example.org>
In-Reply-To: <a91c.0850@example.com>
References: <a91c.0850@example.com>
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="part-7d1"

--part-7d1
Content-Type: text/plain; charset=utf-8

Hi Bob, the drawing is attached.
--part-7d1
Content-Type: application/pdf
Content-Disposition: attachment; filename="kitchen.pdf"
Content-Transfer-Encoding: base64

JVBERi0xLjcK
--part-7d1--
```

An empty line ends the header. The `boundary` is a piece of text that doesn't appear in the content, and it marks where each part starts. The body has two parts: what Alice wrote and the file. `In-Reply-To` connects the message to the one that Bob sent at 8:50. Carol isn't mentioned anywhere.

### What is left out

- **Trace fields:** each server adds a `Received` line at the top of the header, so you can follow the route.
- **[Names and subjects in any script](https://www.rfc-editor.org/info/rfc2047), and [addresses too](https://www.rfc-editor.org/info/rfc6532):** later additions to the format.
- **Protecting the content:** [S/MIME](https://www.rfc-editor.org/info/rfc8551) and [OpenPGP](https://www.rfc-editor.org/info/rfc9580) can sign or encrypt a message from end to end.

## Message flow

Alice's program hands the message to her own provider's server. That server looks up, in the DNS, which server accepts mail for `example.com`, and connects to it. Bob's program later collects the message from his provider. SMTP covers the middle step, between the two servers:

```mermaid
sequenceDiagram
  participant A as mail.example.org (client)
  participant B as mx.example.com (server)
  B-->>A: 220 ready
  A->>B: EHLO mail.example.org
  B-->>A: 250, list of extensions
  A->>B: MAIL FROM alice@example.org
  B-->>A: 250 OK
  A->>B: RCPT TO bob@example.com
  B-->>A: 250 OK
  A->>B: DATA
  B-->>A: 354 go ahead
  A->>B: the message, then a line with only a dot
  B-->>A: 250 OK
  A->>B: QUIT
  B-->>A: 221 goodbye
```

The order is fixed: greeting, sender, recipients, then the message. `RCPT TO` can be repeated, once for each recipient at the same provider. Carol's address is at `example.net`, so she gets her copy through a separate connection to another server, and Bob's server never hears about her.

Servers usually switch to an encrypted connection after the first `EHLO`. This is an [extension](https://www.rfc-editor.org/info/rfc3207) and isn't shown.

### Who is responsible

The last `250` matters most. With it, the receiving server takes responsibility for the message and must not lose it. Until then, the sending server keeps its copy and tries again if the connection breaks. If the connection breaks just before the answer arrives, Bob may get the message twice, which is better than not at all.

### When delivery fails

The first digit of a reply says what to do next. A code that starts with `4` is a temporary problem, such as a server that is short of disk space. The sending server waits and tries again, usually for four or five days. A code that starts with `5` is final, such as `550` for an address that doesn't exist.

When a server gives up, it sends a report to the address in `MAIL FROM`. This is the "undelivered" message that most people have seen. The report itself has an empty envelope sender, so that a failed report can't cause another one, and so on for ever.

### Proving the sender

Nothing in this exchange checks that the message is really from Alice. That is what SPF, DKIM and DMARC add. With them, the owner of `example.org` can publish which servers may send its mail, sign its messages, and say what to do with mail that fails the checks.

The flow leaves out how Alice's program [hands over the message](https://www.rfc-editor.org/info/rfc6409) and how Bob's program collects it. RFC 5321 has [all the reply codes](https://www.rfc-editor.org/rfc/rfc5321#section-4.2.3).
