# RSS

An XML format for feeds: lists of a site's latest items, such as articles or podcast episodes. The name stands for Really Simple Syndication.

- **Documentation:** [RSS 2.0 specification](https://www.rssboard.org/rss-specification)
- **Publisher:** [RSS Advisory Board](https://www.rssboard.org/)
- **Version:** 2.0.11, 30 March 2009
- **License:** [CC BY-SA 1.0](https://creativecommons.org/licenses/by-sa/1.0/) for the specification. No patent terms were found, either in this specification or in the [original](https://cyber.harvard.edu/rss/rss.html) it is based on

## Purpose

Checking many sites for something new takes time. With RSS, each site publishes a small file that lists its recent items. A program reads those files regularly and shows everything new in one place.

## When to use it

Use it to let people and programs follow anything that is published over time, such as news, blogs, podcasts or release notes.

It carries only a list of items, with a summary or the full text, so it is a poor fit for conversations or for describing content in depth. The core format no longer gains features, so anything extra comes from extensions that use their own XML namespace.

## Context

Publishers offer feeds, and feed readers and podcast apps collect them. Apple Podcasts, for example, [requires RSS 2.0](https://podcasters.apple.com/support/823-podcast-requirements) and adds its own extension for podcast details.

[Atom](https://www.rfc-editor.org/info/rfc4287) is a separate IETF standard for the same job, with a different structure.

## Data model

A feed has one `channel`, which describes the source, and any number of `item` elements. Every field of an item is optional, but it must have at least a `title` or a `description`.

```mermaid
classDiagram
  class channel {
    title
    link
    description
    language
    pubDate
  }
  class item {
    title
    link
    description
    author
    pubDate
  }
  class image {
    url
    title
    link
  }
  class category {
    domain
  }
  class enclosure {
    url
    length
    type
  }
  class guid {
    isPermaLink
  }
  class source {
    url
  }

  channel --> "0..1" image
  channel --> "0..*" item
  item --> "0..*" category
  item --> enclosure
  item --> "0..1" guid
  item --> "0..1" source
```

An `enclosure` is an attached file, such as a podcast episode. It has no cardinality here because the specification [doesn't make clear](https://www.rssboard.org/rss-profile) whether an item can have more than one. A `guid` identifies the item, so that readers can tell whether they have seen it. The diagram leaves out the channel's less common fields, and the fact that a channel can have categories too.
