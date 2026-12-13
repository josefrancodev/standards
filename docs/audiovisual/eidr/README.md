# EIDR

The Entertainment Identifier Registry gives films, television programmes and other audiovisual works a permanent identifier, along with the metadata needed to tell them apart. Each version of a work can have its own.

- **Documentation:** [EIDR Reference Library](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/1966571656), with the [data fields](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2328363037), [ID format](https://eidrdotorg.atlassian.net/wiki/spaces/ERL/pages/2355331073) and [XML schemas](https://schema.eidr.org/)
- **Publisher:** [Entertainment ID Registry Association](https://www.eidr.org/organization), a US nonprofit
- **Version:** schema 2.7.0 ([files](https://schema.eidr.org/2.7.0/)), described in a data fields reference dated 1 May 2024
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

Content records form a tree, and each has one parent unless it is at the top. `Movie` stands for any standalone title. An `Edit` is a creative version of a title or episode, and a `Manifestation` is a technical one, such as a Blu-ray or a dubbed copy. The fields shown on `Movie` are common to all content records, and a child can inherit many of their values from its parent.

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

Where a record has two possible parents, marked `0..1`, it has exactly one of them. Every content record names a `Registrant`, but the diagram draws that link only for `Movie`. It also shows only the usual parents: an `Edit` can come from another `Edit`, for example, and a `Manifestation` from another `Manifestation`. Clips, compilations, composites, video services and links such as `isPromotionFor` are left out.
