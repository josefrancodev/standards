# MusicBrainz

The database schema and identifiers of MusicBrainz, an open, community-edited encyclopedia of music. It is the project's own schema, not the output of a standards body, but other software and databases reuse its data and identifiers.

- **Documentation:** [MusicBrainz Database / Schema](https://musicbrainz.org/doc/MusicBrainz_Database/Schema), with the [SQL table definitions](https://github.com/metabrainz/musicbrainz-server/blob/master/admin/sql/CreateTables.sql)
- **Publisher:** [MetaBrainz Foundation](https://metabrainz.org/about)
- **Version:** schema v31, 11 May 2026 ([release notes](https://blog.metabrainz.org/2026/05/12/musicbrainz-database-schema-change-release-2026-05-11-with-upgrade-instructions/))
- **License:** [MusicBrainz data licences](https://musicbrainz.org/doc/About/Data_License): core data CC0, documentation CC BY-NC-SA 3.0. The server code, including the SQL, is [GPL](https://github.com/metabrainz/musicbrainz-server/blob/master/COPYING.md). We found no explicit licence for the schema design itself.

## Purpose

"The same song" can mean a composition, one performance of it, or a line on an album's track list. MusicBrainz gives each of these its own entity and a permanent identifier, the [MBID](https://musicbrainz.org/doc/MusicBrainz_Identifier), so that systems can agree on which one they mean. When duplicates are merged, the old MBIDs redirect to the entity that remains.

## When to use it

Use it to tag or match music files, to look up albums, or as a model for a music catalogue. Storing MBIDs is useful even if your own schema is different.

It describes music and who made it. It is a poor fit for managing rights and royalties, or for delivering releases to shops and streaming services.

Check the terms for how you get the data. The core data is free for any use, but tags, ratings and other supplementary data are for non-commercial use unless you arrange a licence. The hosted [API](https://musicbrainz.org/doc/MusicBrainz_API) is free only for non-commercial use. Commercial users need a [support plan](https://metabrainz.org/supporters/account-type), which is paid for most companies. Plans starting at $0 exist for some users, such as non-profits doing research and start-ups that haven't launched.

## Context

[Organisations that use the data](https://metabrainz.org/supporters) include Google, the BBC, Spotify, Plex, Kodi and Wikidata. [MusicBrainz Picard](https://picard.musicbrainz.org/) is the project's own file tagger.

The schema stores industry identifiers next to its own: [ISRC](https://isrc.ifpi.org/) for recordings, [ISWC](https://www.iswc.org/) for works, and [ISNI](https://musicbrainz.org/doc/ISNI) for artists and labels. [DDEX](https://ddex.net/standards/) covers the exchange of data between music companies, and the [Music Ontology](https://github.com/motools/musicontology) describes music for the Semantic Web.

## Data model

A `work` is a composition, and a `recording` is a distinct piece of audio. A `release` is a product you can buy, and a `release_group` is the album or single as a concept. A `track` places a recording on a `medium`, such as one CD of a release. An `artist_credit` holds the artists' names as they are credited, such as "Queen & David Bowie". The `gid` field is the MBID.

```mermaid
classDiagram
  class release_group {
    gid
    name
    type
  }
  class release {
    gid
    name
    status
    barcode
  }
  class label {
    gid
    name
    label_code
  }
  class medium {
    gid
    position
    format
  }
  class track {
    gid
    position
    name
    length
  }
  class recording {
    gid
    name
    length
  }
  class work {
    gid
    name
    type
  }
  class artist_credit {
    gid
    name
    artist_count
  }
  class artist {
    gid
    name
    sort_name
    type
  }

  track "*" --> "1" medium : part of
  track "*" --> "1" recording : represents
  medium "*" --> "1" release : part of
  release "*" --> "1" release_group : belongs to
  release "*" --> "*" label : issued by
  recording --> work : recording of
  recording "*" --> "1" artist_credit : credited to
  artist_credit "*" --> "*" artist : names
```

The relation labels are plain descriptions, not names from the schema. Release groups, releases and tracks also have an `artist_credit`; only the link from `recording` is drawn. The links to `label` and `artist` go through the join tables `release_label`, which holds the catalogue number, and `artist_credit_name`. The link from `recording` to `work` is one of many typed relationships, which also connect composers to works. It has no cardinality because the schema sets no limit. The diagram leaves out release dates and countries, the tables for ISRC, ISWC and ISNI, and other entities such as `area`, `event`, `place` and `series`.
