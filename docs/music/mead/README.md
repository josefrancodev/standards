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

MEAD answers the question "what is this music like?". It describes three kinds of thing. A work is the composition: the melody and words that someone wrote. A resource is usually a recording of it, by a particular artist on a particular day. A release is the product that contains recordings, such as an album. Each box below is an XML element.

```mermaid
classDiagram
  class MeadMessage {
    MessageHeader
    LanguageAndScriptCode
  }
  class WorkInformation {
    WorkSummary
    TargetInstrument
    Form
    Lyrics
  }
  class ResourceInformation {
    ResourceSummary
    BeatsPerMinute
    Tempo
    Harmony
    InstrumentUsed
    IsCover
  }
  class ReleaseInformation {
    ReleaseSummary
    HistoricChartingInformation
    Award
  }
  class MetadataSource {
    SourceReference
    PartyName
    MetadataSourceType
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

  MeadMessage --> "0..*" ReleaseInformation : ReleaseInformationList
  MeadMessage --> "0..*" ResourceInformation : ResourceInformationList
  MeadMessage --> "0..*" WorkInformation : WorkInformationList
  ResourceInformation --> "0..*" WorkInformation : UsedMusicalWork
  ResourceInformation --> "0..*" GenreCategory
  ResourceInformation --> "0..*" Activity
  ResourceInformation --> "0..*" Theme
  ResourceInformation --> "0..*" Mood
  Mood --> "0..*" MetadataSource : MetadataSourceReference
```

The lists are drawn as arrows. Works and releases can also have moods, themes, activities and genres, but the diagram draws those links only for resources. Almost every detail can name its source, and `Mood` stands for them all.

### Works, recordings and releases

Each description starts with a summary that says what it is about. A `WorkSummary` has an identifier such as an ISWC, and the writers. A `ResourceSummary` has one such as an ISRC, and a `ReleaseSummary` has a GRid or the barcode number of the physical product. These let the receiver match the description to music it already has. Everything after the summary is optional.

The details depend on the kind of thing. A work has a `TargetInstrument`, the one it was written for, while a recording has an `InstrumentUsed`, the one you hear. A piano sonata played on an accordion shows the difference. Absolute pitch, samples and beats per minute belong only to recordings, and so does `IsCover`. Chart positions belong to recordings and releases.

A recording can point to its work with `UsedMusicalWork`. This is a reference such as `W1`, and works only if the same message describes that work.

### Mood, theme and activity

A track can have several of each:

- **Mood** is the feeling, such as `Calm`, `Happy` or `Suspenseful`.
- **Theme** is the subject, such as `Adolescence` or `Autumn`.
- **Activity** is what the music suits, such as `Dinner`, `Commute` or `Sleep`.

A song about running has running as its theme. A song with a good pace for running has it as an activity, whatever its words say.

Words and music can disagree, as in a cheerful tune with sad lyrics. `MoodType` and `ThemeType` deal with this by saying whether a value is about the `Lyrics`, the `Melody` or both (`LyricsAndMelody`).

The values come from DDEX lists, and `Description` can add free text. To use a value of your own, set it to `UserDefined` and give the real one in an attribute.

### Musical details

Tempo can be given in two ways. `BeatsPerMinute` is a number, and `Tempo` is a traditional term such as `Adagio` (slow) or `Presto` (very fast). `Harmony` gives the main chord, and can add the mode and key changes. A classical work can also have a `Form`, such as a concerto, and a period.

A service can use these to find the next track at a similar speed, or to answer "play something slow with a cello".

### Genre

Genre also appears in ERN. DDEX [divides the job](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-releaseresourcework-metadata/communicating-genres-in-ern-and-which-in-mead/) like this: ERN carries the one genre under which the label wants to market the release, and MEAD carries all the others. `GenreCategory` has a short list of broad values, such as `Jazz` or `HipHop`, and `SubGenreCategory` is more precise.

### Who says so

Two people can hear different moods in the same track. A message can therefore list its sources in `MetadataSourceList`, each with a type: `RightsController`, `MetadataProvider` or `Journalist`. Details then refer to a source with `MetadataSourceReference`. The reference can carry the date of the claim, a status that says it was verified, and a weight between 0 and 100 calculated by an algorithm.

The source may differ from the sender, as when a distributor passes on what a specialist company wrote.

### Example

This is a fragment of a message about one made-up recording:

```xml
<ResourceInformation>
  <ResourceSummary>
    <ResourceId><ISRC>ZZXXX2600001</ISRC></ResourceId>
    <DisplayTitle><TitleText><Title>Paper Lanterns</Title></TitleText></DisplayTitle>
  </ResourceSummary>
  <BeatsPerMinute><Value>72</Value></BeatsPerMinute>
  <InstrumentUsed IsFeatured="true"><Value>Accordion</Value></InstrumentUsed>
  <Mood MoodType="Melody">
    <MetadataSourceReference>U1</MetadataSourceReference>
    <Value>Calm</Value>
  </Mood>
  <Mood MoodType="Lyrics">
    <MetadataSourceReference>U1</MetadataSourceReference>
    <Value>Sad</Value>
  </Mood>
  <Theme ThemeType="Lyrics"><Value>Farewell</Value></Theme>
  <Activity><Value>Commute</Value></Activity>
  <UsedMusicalWork>
    <ResourceMusicalWorkReference>W1</ResourceMusicalWorkReference>
  </UsedMusicalWork>
</ResourceInformation>
```

The summary identifies the recording by its ISRC. It is slow, at 72 beats per minute, and an accordion stands out. Source `U1` finds the melody calm and the lyrics sad, so there are two moods. The words are about a farewell, and the track suits a commute. `W1` is the composition. `U1` and `W1` are described elsewhere in the message, in `MetadataSourceList` and `WorkInformationList`.

### What is left out

The [list of supported details](https://kb.ddex.net/implementing-each-standard/media-enrichment-and-description-(mead)/mead-explained/) shows which ones apply to works, recordings and releases. Among those not covered here are:

- **Text:** lyrics, commentary notes and alternative titles, including ones that people get wrong.
- **Style:** vocal register, time signature, dance style and rhythm style.
- **Connections:** similar recordings, samples, artistic influences and the parts of a larger work.
- **History and marketing:** awards, recording sessions and [focus tracks](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-releaseresourcework-metadata/communicating-focus-tracks-in-mead-and-pie/), which a label is promoting at the moment.

The [specification](https://mead.ddex.net/media-enrichment-and-description/) has the complete structure. For the release itself and its terms, see [ERN](../ddex/README.md#data-model).

## Message flow

DDEX expects MEAD messages to [travel in two ways](https://kb.ddex.net/implementing-each-standard/media-enrichment-and-description-(mead)/mead-choreography/):

- **With a release:** a record company sends the MEAD message next to an ERN message, as if it were another file of the release. The steps are the ones in the [ERN message flow](../ddex/README.md#message-flow).
- **On its own:** a music service subscribes to a provider of metadata, and receives new details when there are any. This can use file transfer or a web service like the one for ERN.

The two kinds of message can be updated separately. If a later ERN message arrives without a MEAD message, the MEAD details sent earlier still apply.
