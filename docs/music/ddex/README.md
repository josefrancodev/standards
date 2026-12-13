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

The diagram covers only ERN 4.3.2, and within it the `NewReleaseMessage`. The other standards have their own structures. One message lists the parties, recordings, releases and deals separately, and they point to each other with references that are local to the message.

```mermaid
classDiagram
  class NewReleaseMessage {
    MessageHeader
    AvsVersionId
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
  NewReleaseMessage --> "0..*" SoundRecording : ResourceList
  NewReleaseMessage --> "1..*" Party : PartyList
  ReleaseDeal --> Release : covers
  ReleaseDeal --> "0..*" DealTerms : sets
  Release --> "0..*" SoundRecording : groups
  Release --> "0..*" Party : DisplayArtist
  SoundRecording --> "0..*" Party : DisplayArtist
  SoundRecording --> "1..*" SoundRecordingEdition : has
```

"Covers", "sets", "groups" and "has" are plain labels, not DDEX names. The list elements are drawn as arrows, and two steps are collapsed: `Deal`, between `ReleaseDeal` and `DealTerms`, and `ResourceGroup`, which puts a release's recordings in order. The ISRC is in `ResourceId`, the GRid in `ReleaseId` and the ISWC in `WorkId`.

The diagram leaves out releases of single tracks and clips, which a message can also list and a `ReleaseDeal` can also cover. It also omits resources such as videos and images, other contributors, rights controllers, and the `PurgeReleaseMessage`, which removes a release completely.
