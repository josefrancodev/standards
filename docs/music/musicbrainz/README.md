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

"Have you got that song?" can mean several things: the composition, one performance of it, or a track on a certain album. MusicBrainz keeps them apart. A `work` is the composition, a `recording` is a distinct piece of audio, and a `release` is a product you can buy. The other core entities connect these three or say who made them. Each box below is a database table, and `gid` is the MBID.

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

The relation labels are plain descriptions, not names from the schema. The links to `label` and `artist` go through the join tables `release_label` and `artist_credit_name`. The link to `work` has no cardinality because the schema sets no limit.

### Works and recordings

A `work` exists apart from any performance. It can be a song, or something larger such as a symphony or an opera, whose movements or numbers can be works of their own. The `iswc` table holds its ISWCs.

A `recording` is the result of capturing and mixing a performance. The studio version of a song, a concert version and a remix are three recordings. Another band's cover is a fourth. All of them can lead back to one work, which is how you find every version of a song.

[Mastering doesn't create a new recording](https://musicbrainz.org/doc/Recording). This is the final adjustment of the sound for a product, so an album and its later remaster can share their recordings. The ISRCs are in the `isrc` table. `length` is in milliseconds.

Not every recording has a work in the database, and a medley can have several.

### Releases and release groups

A `release` is one particular edition: the CD sold in Japan, the vinyl, the download. Each has its own barcode, label, catalogue number and packaging. The same release can come out in several countries on different dates, so these are in their own table, `release_country`. The `status` tells official releases from others, such as promotional copies and bootlegs (unauthorised ones).

A `release_group` is what people normally mean by "the album". It gathers all the editions, and every release belongs to exactly one. Someone who loves an album is talking about the release group, and someone who sells you a copy is selling a release.

The type belongs to the group. It has one [main type](https://musicbrainz.org/doc/Release_Group/Type), which is album, single, EP, broadcast or other. It can add others, such as compilation, live or soundtrack.

### Mediums and tracks

A `medium` is one of the things in the box, such as a disc. An album on two CDs has two mediums. A vinyl record is one, even though it has two sides. A download normally has one too.

A `track` is an entry in the track list of a medium, and points to the recording that you hear there. It is easy to confuse the two. If a song appears on a single, an album and a "best of", that makes three tracks and can be one recording. Each track keeps its own title, length and artist credit, because the same audio may be labelled differently on each product. `position` is the order as a number, and `number` is what is printed, such as "A1" on vinyl.

### Artists and credits

An `artist` can be a person, a group, an orchestra, a choir or a fictional character. `sort_name` is the form used in alphabetical lists, such as "Tin Harbours, The".

Music is often credited to several artists, or to one under a variant of their name. An `artist_credit` records the wording used. It consists of rows in `artist_credit_name`, each with an artist, the name as printed and a joining phrase such as " & " or " feat. ". Release groups, releases, tracks and recordings each have one. The database can then show "Ada & The Tin Harbours" as written, and still find it under both artists.

Works have no artist credit. Their composers and lyricists are linked as relationships.

### Relationships

Everything else is said with typed relationships between two entities. There is a table for each pair, such as `l_recording_work` or `l_artist_recording`. Each row points to a `link`, which has a type and can have dates and attributes.

For example, an artist can be the composer of a work, or the producer, engineer or guitarist on a recording. The link from a recording to a work can be marked as a cover, live, instrumental or partial version. New kinds of relationship can be added as data, without changing the tables.

### Example

These SQL statements add a made-up song to the tables. It is on one album, released on CD and as a download:

```sql
INSERT INTO artist (id, gid, name, sort_name, type)
  VALUES (10, gen_random_uuid(), 'The Tin Harbours', 'Tin Harbours, The', 2);
INSERT INTO artist_credit (id, gid, name, artist_count)
  VALUES (20, gen_random_uuid(), 'The Tin Harbours', 1);
INSERT INTO artist_credit_name (artist_credit, position, artist, name)
  VALUES (20, 0, 10, 'The Tin Harbours');

INSERT INTO work (id, gid, name, type) VALUES (30, gen_random_uuid(), 'Paper Lanterns', 17);
INSERT INTO recording (id, gid, name, artist_credit, length)
  VALUES (40, gen_random_uuid(), 'Paper Lanterns', 20, 214000);
INSERT INTO link (id, link_type) VALUES (50, 278);
INSERT INTO l_recording_work (link, entity0, entity1) VALUES (50, 40, 30);

INSERT INTO release_group (id, gid, name, artist_credit, type)
  VALUES (60, gen_random_uuid(), 'Low Tide Letters', 20, 1);
INSERT INTO release (id, gid, name, artist_credit, release_group, status, barcode)
  VALUES (71, gen_random_uuid(), 'Low Tide Letters', 20, 60, 1, '2000000000015'),
         (72, gen_random_uuid(), 'Low Tide Letters', 20, 60, 1, NULL);
INSERT INTO medium (id, gid, release, position, format)
  VALUES (81, gen_random_uuid(), 71, 1, 1), (82, gen_random_uuid(), 72, 1, 12);
INSERT INTO track (gid, recording, medium, position, number, name, artist_credit, length)
  VALUES (gen_random_uuid(), 40, 81, 1, '1', 'Paper Lanterns', 20, 214000),
         (gen_random_uuid(), 40, 82, 1, '1', 'Paper Lanterns', 20, 213000);
```

Work 30 is the song, and recording 40 is the band's version of it. Link 50 joins them, with type 278 (a recording of a work). Release group 60 is an album (type 1) with two official releases (status 1): 71 has a CD (format 1) and a barcode, and 72 is digital (format 12). The song is therefore one work, one recording and two tracks. The numbers for types, statuses and formats come from lookup tables such as `medium_format`.

In practice, data reaches the database through the website's editing forms, and software usually reads it through the API.

### What is left out

The [schema page](https://musicbrainz.org/doc/MusicBrainz_Database/Schema) also covers:

- **Places and events:** `area`, `place` and `event`, for where artists are from and where music is recorded or performed.
- **Other entities:** `series`, `instrument`, `genre` and `url`, which links to pages elsewhere.
- **Extra data on entities:** aliases, tags, ratings and annotations.
- **Identifiers:** redirects from merged MBIDs, and ISNI and IPI codes for artists and labels.
- **Editing and cover art:** the history of edits, and links to images in the Cover Art Archive.
