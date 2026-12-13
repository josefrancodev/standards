# MEAD

Media Enrichment and Description is a DDEX message standard for describing music in depth: its mood, themes, genre, tempo, instruments, awards and more.

- **Documentation:** [MEAD specification](https://mead.ddex.net/media-enrichment-and-description/), with an [overview](https://kb.ddex.net/implementing-each-standard/media-enrichment-and-description-(mead)/)
- **Publisher:** [Digital Data Exchange, LLC (DDEX)](https://ddex.net/)
- **Version:** 1.1, which DDEX still labels a Candidate Standard
- **License:** free [implementation licence](https://ddex.net/implementation/implementation-licence-terms-and-conditions/), which each organisation must take out before production use. The [IP policy](https://service.ddex.net/doc/IPPolicy/Board-1732%20-%20IP%20Policy%20as%20per%20OA%20151119.pdf) lets members charge reasonable royalties on their patents

## Purpose

Basic release data says what a track is called and who made it, but not that it is calm, suits a dinner or features a cello. MEAD gives companies a common way to share those details, so that services can use them for search, playlists and recommendations.

## When to use it

Use it to send or receive descriptive music data, or as a source of fields and values for your own catalogue. Its [value lists](http://service.ddex.net/xml/allowed-value-sets/allowed-value-sets.xsd) include more than 50 moods, about 100 activities and over 1,300 themes, and you can add your own values.

It is a message format, not a database design. It also doesn't say how to decide a track's mood, so two sources may describe the same track differently. Messages can [record where each detail came from](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/general-guidance-on-messages/origin-and-trustworthiness-of-mead-and-pie-information) to help you choose between them. Release details and commercial terms belong in ERN.

## Context

Record companies, distributors and metadata providers send it to digital music services, usually alongside ERN. It is part of the [DDEX](../ddex/README.md) family, and its sister standard PIE covers the people and organisations involved.

For identifying artists, recordings and works in a catalogue, see [MusicBrainz](../musicbrainz/README.md).

## Data model

A `MeadMessage` describes three kinds of thing: works (compositions), resources (such as recordings) and releases. Each description starts with a summary that identifies its subject, and everything after that is optional. `MoodType` says whether a mood comes from the lyrics, the melody or both, and `ThemeType` does the same for a theme.

```mermaid
classDiagram
  class MeadMessage {
    MessageHeader
    MetadataSourceList
  }
  class WorkInformation {
    WorkSummary
    TargetInstrument
    Lyrics
  }
  class ResourceInformation {
    ResourceSummary
    BeatsPerMinute
    Tempo
    Harmony
    InstrumentUsed
    IsSimilar
  }
  class ReleaseInformation {
    ReleaseSummary
    HistoricChartingInformation
    Award
  }
  class Mood {
    Value
    Description
    MoodType
  }
  class Theme {
    Value
    Description
    ThemeType
  }
  class Activity {
    Value
    Description
  }
  class GenreCategory {
    Value
    Description
  }

  MeadMessage --> "0..*" WorkInformation : WorkInformationList
  MeadMessage --> "0..*" ResourceInformation : ResourceInformationList
  MeadMessage --> "0..*" ReleaseInformation : ReleaseInformationList
  ResourceInformation --> "0..*" Mood
  ResourceInformation --> "0..*" Theme
  ResourceInformation --> "0..*" Activity
  ResourceInformation --> "0..*" GenreCategory
```

Works and releases can also have moods, themes, activities and genres, but the diagram draws those links only for resources. The list elements are drawn as arrows. It leaves out most of the optional details, such as sub-genre, dance style, time signature and related recordings, and the source that can be recorded for each detail.
