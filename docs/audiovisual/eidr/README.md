# EIDR

The Entertainment Identifier Registry gives films, television programmes and other audiovisual works a permanent identifier, along with the metadata needed to tell them apart. Each version of a work can have its own.

- **Documentation:** [EIDR Reference Library](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/1966571656), with the [data fields](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2328363037), [ID format](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2355331073) and [XML schemas](https://schema.eidr.org/)
- **Publisher:** [Entertainment ID Registry Association](https://www.eidr.org/organization), a US nonprofit
- **Version:** schema 2.7.0 ([files](https://schema.eidr.org/2.7.0/))
- **License:** [CC BY-ND 3.0 US](https://creativecommons.org/licenses/by-nd/3.0/us/) for the specification, under EIDR's [IPR policy](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2441379842). The policy's patent promise covers only EIDR's own registry

## Purpose

Studios, broadcasters and streaming services each have their own title and catalogue number for the same film. EIDR gives them one ID to share, such as `10.5240/7791-8534-2C23-9030-8610-5`. A director's cut or a particular encoding can have a separate ID that leads back to the original work.

## When to use it

Use it to match titles and versions between catalogues, or to say exactly which version is being delivered.

It identifies works and describes them only briefly. A record has no synopsis or artwork and names at most two directors and four actors, so keep richer metadata elsewhere.

[Looking up records](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2530050250) and [using the IDs](https://ui.eidr.org/help) is free. Registering new ones needs a [paid membership](https://www.eidr.org/pricing).

## Context

[Participants](https://www.eidr.org/eidr-participants) include studios, streaming services, broadcasters and archives, among them Disney, Netflix, PBS and the BFI.

Every EIDR ID is a [DOI](https://www.doi.org/the-identifier/resources/handbook/), and [RFC 7972](https://www.rfc-editor.org/info/rfc7972) defines its URN form. The schema borrows types from [MovieLabs Common Metadata](https://movielabs.com/md/md/). Records can also hold other identifiers, such as ISAN or Ad-ID, and EIDR publishes [mappings](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2522447874) to standards such as EBUCore.

## Data model

"Send me the film" isn't precise enough for a cinema or a streaming service. It could mean the film as a work, the director's cut, or a file with French dubbing. EIDR registers each of these as a separate record with its own ID. The records form a tree that runs from the work, through its creative versions, to its technical versions.

```mermaid
classDiagram
  class Series {
    SeriesClass
    EndDate
    NumberRequired
  }
  class Season {
    SeasonClass
    SequenceNumber
    EndDate
  }
  class Episode {
    EpisodeClass
    SequenceInfo
    TimeSlot
  }
  class Movie {
    ID
    ReferentType
    ResourceName
    OriginalLanguage
    ReleaseDate
    ApproximateLength
  }
  class Edit {
    EditUse
    EditClass
    ColorType
    ThreeD
  }
  class Manifestation {
    ManifestationClass
    MadeForRegion
    Digital
  }
  class Party {
    ID
    PartyName
    ContactInfo
    Active
  }

  Series "1" <-- "*" Season : isSeasonOf
  Series "0..1" <-- "*" Episode : isEpisodeOf
  Season "0..1" <-- "*" Episode : isEpisodeOf
  Episode "0..1" <-- "*" Edit : isEditOf
  Movie "0..1" <-- "*" Edit : isEditOf
  Party "1" <-- "*" Movie : Registrant
  Edit "1" <-- "*" Manifestation : isManifestationOf
```

`Movie` stands for any standalone title. The fields shown on it are common to all content records. Where a record has two possible parents, marked `0..1`, it has exactly one of them. Every content record names a `Registrant`, but the diagram draws that link only for `Movie`. It also shows only the usual parents: an `Edit` can come from another `Edit`, for example.

### Titles

At the top is the work itself, apart from any copy or version of it. EIDR calls this an abstraction. Nobody can play it, but it is what people mean when they say they have seen a film.

`ReferentType` says what kind of work it is: `Movie`, `TV` for a one-off television programme, `Short`, `Web` and so on. `ResourceName` is the title, and `AlternateResourceName` holds translations and other names. Two films can share a title, so the record also has the release date, country, length, companies, directors and leading actors. The registry uses such details to check whether a work is already registered.

### Series, seasons and episodes

Television needs more levels. A `Series` is the whole programme, a `Season` is a run of episodes, and an `Episode` is one story. An episode is a work in its own right, like a film. Series and seasons only group them.

Seasons are optional. An episode can belong directly to a series, which suits a short programme or a daily one. The words vary by country, and outside North America an EIDR season may be called a series.

`SeriesClass` separates a normal `Episodic` series from an `Anthology`, whose stories are unrelated, or a `Mini-series`. `SequenceInfo` holds the episode's number. It can have more than one, because the order shown to the public can differ from the order the producer used.

### Edits

An `Edit` is a creative version. The test is whether the content has changed: scenes added or cut, a new ending, different music, bleeped words. `EditUse` says where the version was first meant to be seen, such as `Theatrical`, `Broadcast`, `Home Video` or `Airline`. `EditClass` says what is different about it, such as `Director's Cut`, `Extended`, `Censored` or `Colorized`.

The version first shown in cinemas is also an `Edit`. It can have the class `Original`, and is a separate record from the title above it.

### Manifestations

A `Manifestation` is a technical version of an edit. The story is the same, but the form is different. `ManifestationClass` can name a disc (`Blu-ray`, `DVD`), a picture quality (`SD`, `HD`, `UHD`) or a way of selling it (`VOD`, or `EST` for a digital purchase). A record can have several of these, and `Digital` can list the audio, video and subtitle tracks.

A dubbed or subtitled film is a manifestation too, because translation doesn't change the creative cut. A version with scenes removed is an edit.

An EIDR ID therefore identifies a kind of product, down to a particular encoding. It doesn't identify a single copy, such as the disc on your shelf.

### Inheritance, status and parties

A child record takes many values from its parent, such as the title, the original language and the country. It only stores what is different, which keeps the records short and consistent. Some values can't be inherited: an edit always gives its own release date and length.

A record's `Status` is `valid`, `in development` for something not yet public, or `alias`. An alias is a duplicate that now points to the record that was kept. The old ID still works, so nobody has to correct their catalogue.

A `Party` is an organisation in the registry. The `Registrant` is the one that registered the record, and isn't necessarily the owner or producer. The companies behind the work are listed as `AssociatedOrg`, with a role.

### Example

This record describes the director's cut of a made-up film. It is in the form that shows only the record's own values:

```xml
<SelfDefinedMetadata xmlns="http://www.eidr.org/schema">
  <BaseObjectData>
    <ID>10.5240/0000-0000-0000-0000-0002-T</ID>
    <StructuralType>Performance</StructuralType>
    <ReleaseDate>2026-03-20</ReleaseDate>
    <ApproximateLength>PT2H11M</ApproximateLength>
    <Administrators>
      <Registrant>10.5237/0000-0001</Registrant>
    </Administrators>
    <Description lang="en">Longer cut with a new ending</Description>
  </BaseObjectData>
  <ExtraObjectMetadata>
    <EditInfo>
      <Parent>10.5240/0000-0000-0000-0000-0001-V</Parent>
      <EditUse>Home Video</EditUse>
      <EditClass>Director's Cut</EditClass>
      <ColorType>color</ColorType>
      <ThreeD>false</ThreeD>
    </EditInfo>
  </ExtraObjectMetadata>
</SelfDefinedMetadata>
```

The ID ends in a check character, which helps to catch typing errors. `Performance` is the structural type of every edit. This one lasts 2 hours 11 minutes, came out in March 2026 and was made for home video.

There is no title. It comes from `Parent`, the record of the film, along with the language and country. The party with the ID `10.5237/0000-0001` registered it. A Blu-ray of this cut would be another record, a `Manifestation` whose parent is the ID at the top.

### What is left out

The [EIDR Reference Library](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/1966571656) also describes:

- **Links between trees:** [lightweight relationships](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2204270653) such as `isPromotionFor`, which joins a trailer to its film. No values are inherited through them.
- **Combined works:** [compilations](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2204270644) group whole items, such as the films in a box set. Composites are made from parts of other works.
- **Clips:** a `Clip` is an extract from another record.
- **Other uses of the tree:** radio programmes, podcasts and interactive material.
- **Video services:** channels and streaming services have their own IDs.

For the full set of rules about the tree, see the [content hierarchy](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2204663809).
