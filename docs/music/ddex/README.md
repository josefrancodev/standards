# DDEX

A family of message standards that music companies use to exchange data about recordings, releases, rights and sales. The best known is ERN, which tells digital music services what is being released and on what terms.

- **Documentation:** [DDEX Knowledge Base](https://kb.ddex.net/), with the [list of specifications](https://kb.ddex.net/reference-material/standards-specifications/)
- **Publisher:** [Digital Data Exchange, LLC (DDEX)](https://ddex.net/)
- **Version:** each standard has its own; [ERN](https://kb.ddex.net/implementing-each-standard/electronic-release-notification-message-suite-(ern)/) is at 4.3.2
- **License:** free [implementation licence](https://ddex.net/implementation/implementation-licence-terms-and-conditions/), which each organisation must take out before production use. The [IP policy](https://service.ddex.net/doc/IPPolicy/Board-1732%20-%20IP%20Policy%20as%20per%20OA%20151119.pdf) lets members charge reasonable royalties on their patents

## Purpose

A recording passes through studios, labels, distributors, streaming services and rights societies, and each needs data from the others. DDEX gives them common formats, so they don't have to agree a new one with every partner. The main standards are:

- **[ERN](https://ddex.net/standards/electronic-release-notification-message-suite/):** releases, and when, where and how they can be offered
- **[MEAD](https://ddex.net/standards/media-enrichment-and-description/):** extra descriptive details, such as mood, chart positions and awards ([entry](../mead/README.md))
- **[RIN](https://ddex.net/standards/recording-information-notification/):** who did what in a studio session
- **[DSR](https://ddex.net/standards/digital-sales-reporting-message-suite/):** sales and usage reports from services to rights owners
- **[CDM](https://ddex.net/standards/claim-detail-message-suite/):** claims and invoice details for musical works
- **[MWN](https://ddex.net/standards/musical-works-data-and-rights-communication/):** who holds which share of a musical work
- **[RDR](https://ddex.net/standards/recording-data-and-rights/):** rights and revenue data for recordings and performers

## When to use it

Use it to exchange music data with other companies in the supply chain, such as delivering releases to a streaming service or reporting sales to a label. Pick the standard for that exchange and agree the version with your partner.

It is more than a personal music library or a web page needs. An ERN message also doesn't prove that the rights to a release [have been cleared](https://ern.ddex.net/electronic-release-notification-message-suite-part-1-definitions-of-messages/1-introduction/).

## Context

Record companies, distributors, digital retailers, publishers and rights societies use it, and DDEX reports [more than 4,100 implementation licences](https://ddex.net/implementation/frequently-asked-questions/). Its [members](https://ddex.net/membership/current-members/) include Amazon, Apple, Spotify, Sony, Universal and Warner.

The messages carry identifiers from other standards: [ISRC](https://isrc.ifpi.org/en/) for recordings, [GRid](https://www.ifpi.org/resource/grid/) for releases, [ISNI](https://isni.org/page/what-is-isni/) for people and organisations, and ISWC for musical works.

## Data model

This section covers only ERN 4.3.2, and within it the `NewReleaseMessage`. The other standards have their own structures.

A record company sends this message to tell a music service what it is releasing and on what terms. DDEX keeps three things apart that everyday speech mixes up. A song that someone wrote is a musical work. One performance of it, captured as audio, is a sound recording. The album or single that people stream or buy is a release. ERN is about recordings and releases, and only points to works. Each box below is an XML element.

```mermaid
classDiagram
  class NewReleaseMessage {
    MessageHeader
    ReleaseProfileVersionId
    LanguageAndScriptCode
  }
  class ReleaseDeal {
    DealReleaseReference
  }
  class DealTerms {
    TerritoryCode
    ValidityPeriod
    CommercialModelType
    UseType
    PriceInformation
  }
  class Release {
    ReleaseReference
    ReleaseId
    ReleaseType
    DisplayTitleText
    ReleaseDate
  }
  class TrackRelease {
    ReleaseReference
    ReleaseId
  }
  class SoundRecording {
    ResourceReference
    DisplayTitleText
    Duration
    WorkId
  }
  class SoundRecordingEdition {
    ResourceId
    PLine
    TechnicalDetails
  }
  class Party {
    PartyReference
    PartyId
    PartyName
  }

  NewReleaseMessage --> "0..*" ReleaseDeal : DealList
  NewReleaseMessage --> "0..1" Release : ReleaseList
  ReleaseDeal --> "0..*" DealTerms : sets
  ReleaseDeal --> Release : covers
  ReleaseDeal --> TrackRelease : covers
  Release --> "0..*" SoundRecording : groups
  TrackRelease --> "1" SoundRecording : offers
  SoundRecording --> "1..*" SoundRecordingEdition : has
  Release --> "0..*" Party : DisplayArtist
  SoundRecording --> "0..*" Party : DisplayArtist
```

"Covers", "sets", "groups", "offers" and "has" are plain labels, not DDEX names. The arrows from the message and to `Party` carry the names of the elements they stand for. Two steps are collapsed: `Deal`, between `ReleaseDeal` and `DealTerms`, and `ResourceGroup`, between `Release` and `SoundRecording`.

### One message for one release

A message describes a single main release, with everything the service needs to offer it. Parties, recordings, releases and deals sit in separate lists: `PartyList`, `ResourceList`, `ReleaseList` and `DealList`. They point to each other with short references, such as `P1` for a party, `A1` for a recording and `R0` for a release. A band is described once, and every recording it plays on refers to it.

These references work only inside the message. Other systems recognise identifiers such as the ISRC.

Each message [replaces the previous one](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-message-exchange-protocols-and-choreographies/ern-messages-as-a-statements-of-truth/) about the same release. To correct a title, the sender repeats all the metadata and all the current and future deals, because anything missing no longer applies.

### Recordings and works

A `SoundRecording` is one of several kinds of resource, next to `Video`, `Image`, `Text` and others. The studio version of a song and a concert version are two sound recordings, even by the same band. `Duration` and the artists belong here, because they describe the performance.

The optional `WorkId` names the song behind the recording, with an ISWC for example. Both versions would carry the same one.

The identifier of the recording, normally its ISRC, is in the `ResourceId` of a `SoundRecordingEdition`. This is because a track can be mixed in stereo and again in immersive audio, and the two mixes often have different ISRCs. Each edition also has its own technical details and ℗ line, which says who holds the rights in the recording.

### Releases and tracks

A `Release` is the product that the public sees. `ReleaseType` can be `Album`, `EP`, `Single`, `VideoAlbum` or one of many others. The `ReleaseId` holds a GRid, or the barcode number of the matching physical product (`ICPN`).

The `ResourceGroup` puts the recordings in order, and can be nested to show the discs of a set. A recording doesn't belong to one release. The same one can appear on a single, an album and a compilation, and keeps its ISRC on each.

Services also offer tracks on their own, so the message has one [`TrackRelease`](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-releaseresourcework-metadata/trackreleases/) for each main recording. A ten-track album therefore contains eleven releases. A track release is easy to confuse with its recording: the first is something that can be offered, and the second is the audio it contains.

### Artists and other parties

`PartyList` holds people, bands and companies. A `DisplayArtist` gives a party a role on a recording or release, such as `MainArtist` or `FeaturedArtist`. The text to show on screen is separate, in `DisplayArtistName`, because "A & B" and "A feat. B" can't be worked out reliably from a list of names. Session musicians, producers and others are listed as `Contributor`. The label is a party too.

### Deals

A release can't be offered until a deal allows it. A `ReleaseDeal` covers one or more releases, and its `DealTerms` say:

- **Where:** `TerritoryCode`, a country or `Worldwide`
- **When:** `ValidityPeriod`, with a start and perhaps an end
- **How people pay:** `CommercialModelType`, such as `SubscriptionModel`, `AdvertisementSupportedModel` or `PayAsYouGoModel`
- **What they can do:** `UseType`, such as `OnDemandStream`, `NonInteractiveStream` (like radio) or `PermanentDownload`

A release can have several deals, for example streaming now and downloads next month. A track can only be offered on its own if a deal covers its `TrackRelease`. To [withdraw a release](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/deals-and-commercial-aspects/takedowns/), the sender can send the message again without any deals.

### Example

This is a fragment of a message about a made-up album, with one of its recordings and one deal:

```xml
<SoundRecording>
  <ResourceReference>A1</ResourceReference>
  <Type>MusicalWorkSoundRecording</Type>
  <SoundRecordingEdition>
    <ResourceId><ISRC>ZZXXX2600001</ISRC></ResourceId>
  </SoundRecordingEdition>
  <DisplayTitleText>Paper Lanterns</DisplayTitleText>
  <!-- ... -->
  <Duration>PT3M34S</Duration>
</SoundRecording>

<Release>
  <ReleaseReference>R0</ReleaseReference>
  <ReleaseType>Album</ReleaseType>
  <ReleaseId><ICPN>2000000000015</ICPN></ReleaseId>
  <DisplayTitleText>Low Tide Letters</DisplayTitleText>
  <!-- ... -->
  <ResourceGroup>
    <ResourceGroupContentItem>
      <SequenceNumber>1</SequenceNumber>
      <ReleaseResourceReference>A1</ReleaseResourceReference>
    </ResourceGroupContentItem>
  </ResourceGroup>
</Release>

<ReleaseDeal>
  <DealReleaseReference>R0</DealReleaseReference>
  <Deal>
    <DealTerms>
      <TerritoryCode>Worldwide</TerritoryCode>
      <ValidityPeriod><StartDateTime>2027-01-15T00:00:00</StartDateTime></ValidityPeriod>
      <CommercialModelType>SubscriptionModel</CommercialModelType>
      <UseType>OnDemandStream</UseType>
    </DealTerms>
  </Deal>
</ReleaseDeal>
```

The comments mark where required elements, such as the artists, are left out. The header, the lists and the track releases are also missing.

Recording `A1` lasts 3 minutes 34 seconds. Album `R0` puts it first on its track list by pointing to `A1`. The deal points to `R0`, and lets the service stream the album to its subscribers anywhere in the world from 15 January 2027. No deal in the fragment covers a track release, so it doesn't allow selling "Paper Lanterns" separately.

### What is left out

The [ERN specification](https://ern.ddex.net/electronic-release-notification-message-suite-part-1-definitions-of-messages/) and the DDEX Knowledge Base also describe:

- **Other resources:** videos, cover images, lyrics and sheet music. Cover art is a [secondary resource](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-releaseresourcework-metadata/primary-and-secondary-resources/), which supports the main ones.
- **Other lists:** `CueSheetList`, `ChapterList`, and clips, which are listed as `ClipRelease`.
- **Profiles:** [release profiles](https://kb.ddex.net/implementing-each-standard/electronic-release-notification-message-suite-(ern)/ern-4-explained/ern-4-profiles/) set the rules for each kind of product, such as an audio album or a DJ mix.
- **Rights and visibility:** who controls the rights in a recording, and when a release can be shown before it can be played.
- **Purging:** the `PurgeReleaseMessage` removes a release completely.

Works have only an identifier in ERN. Their writers and shares are the subject of [MWN](https://ddex.net/standards/musical-works-data-and-rights-communication/).

## Message flow

ERN also defines how the messages reach a music service. There are two ways: [cloud storage](https://ernccloud.ddex.net/electronic-release-notification-message-suite-part-3-choreographies-for-cloud-based-storage/), where the sender places files on a server, and [web services](https://erncws.ddex.net/electronic-release-notification-message-suite-part-4-choreography-for-web-services/), where the music service asks for them. The diagram shows the second, in version 1.8:

```mermaid
sequenceDiagram
  participant M as Music service
  participant R as Record company
  M->>R: GET ERN Feed
  R-->>M: feed of available releases
  M->>R: GET ERN Message
  R-->>M: NewReleaseMessage
  loop for each audio or image file
    M->>R: GET ERN Resource
    R-->>M: file
  end
  M->>R: DELETE ERN Message
  R-->>M: 204 (done)
  opt report on the processing
    M->>R: POST Release Status
    R-->>M: 204 (received)
  end
```

DDEX presents this as a typical exchange. The two companies agree on the details, such as how often the music service checks the feed.

### Who starts

The record company can't push anything. It puts a release in its feed and waits for the music service to ask. This also applies to urgent news, such as a takedown, so the partners may agree on frequent checks or a separate feed for priority messages.

With cloud storage, the first step is the other way round. The sender uploads a folder with the message and its files, and the music service answers with an `AcknowledgementMessage`.

### Confirming and updating

With `DELETE`, the music service says that it has the message and all its files. The record company can then remove the entry from the feed. The music service may not have processed the release yet, which is why there is a separate status report for problems found later. Confirmations matter because the messages are part of a contract. A label may need to prove that a service received a takedown.

An update uses the same steps with a new `NewReleaseMessage`. The feed never offers two messages about one release. The record company removes the old entry first, so the music service can't pick up outdated information.

The flow leaves out logging in, errors, and the delivery of releases in batches. DDEX's [guidance on choreographies](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-message-exchange-protocols-and-choreographies/) covers these and the other standards in the family.
