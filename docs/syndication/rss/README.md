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

A feed is one XML file at a fixed address. The publisher rewrites it when there is something new, and each reader's program downloads it again from time to time and compares. The file has one `channel`, which describes the source, and any number of `item` elements.

```mermaid
classDiagram
  class channel {
    title
    link
    description
    language
    lastBuildDate
    ttl
  }
  class image {
    url
    title
    link
  }
  class item {
    title
    link
    description
    author
    pubDate
    comments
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
  channel --> "*" item
  item --> "*" category
  item --> "0..1" guid
  item --> enclosure
  item --> "0..1" source
```

The fields of `category`, `enclosure`, `guid` and `source` are XML attributes. The other fields are elements. `enclosure` has no cardinality because the specification [doesn't make clear](https://www.rssboard.org/rss-profile#element-channel-item-enclosure) whether an item can have more than one. A channel can have categories too.

### The channel

The channel is the source that people subscribe to, such as a news site, a blog or a podcast. `title`, `link` and `description` are required. `link` is the address of the website, not of the feed file.

The rest is optional. `language` and `image` help programs to present the feed. `ttl` is the number of minutes for which a copy can be kept before checking again, so that readers don't download the file more often than they need to.

### Items

An item is one thing that was published: an article, an episode, a release. All its fields are optional, but it needs a `title` or a `description`. The `description` can be a summary, with a `link` to the full text. An item can also be complete in itself, with the whole text in the `description` and no link. The text can contain HTML, with its tags escaped so that they don't count as part of the XML.

`author` must be an email address, so publishers often use an extension, [`dc:creator`](https://www.rssboard.org/rss-profile#namespace-elements-dublin-creator), to give only a name. `comments` is the address of a page where people discuss the item.

### Telling what is new

A program needs to know which items it has already shown. `guid` is a text that identifies the item and should never change, even if the title is corrected. It is often the item's web address, and programs assume so unless `isPermaLink` is `false`. This is easy to miss when the identifier is only a number.

`link` isn't a safe replacement, because it says where to read more and may point to someone else's article. `pubDate` says when the item was published. No field says that an item was edited later.

### Attachments, topics and credit

An `enclosure` points to a media file, with its address, its size in bytes and its type. This is how podcasts work: the feed is the programme, each item is an episode, and the enclosure is the audio.

`category` places an item under a topic, and its `domain` can name the list that the topic comes from. `source` credits another feed, for items that were republished from it.

### Example

This is a complete feed for a fictional podcast:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>Harbour Stories</title>
    <link>https://example.org/harbour</link>
    <description>A monthly podcast about life in a small port.</description>
    <language>en-gb</language>
    <item>
      <title>The night ferry</title>
      <link>https://example.org/harbour/night-ferry</link>
      <description>&lt;p&gt;We join the crew of the &lt;b&gt;last boat&lt;/b&gt; home.&lt;/p&gt;</description>
      <category>Work</category>
      <enclosure url="http://example.org/audio/night-ferry.mp3" length="18350080" type="audio/mpeg"/>
      <guid isPermaLink="false">harbour-stories-012</guid>
      <pubDate>Tue, 01 Dec 2026 07:00:00 GMT</pubDate>
    </item>
    <item>
      <description>No episode in January. We are back in February.</description>
      <guid>https://example.org/harbour/notes/winter-break</guid>
      <pubDate>Fri, 11 Dec 2026 16:30:00 GMT</pubDate>
    </item>
  </channel>
</rss>
```

The first item is an episode, with an audio file of about 18 MB (`length` is in bytes). Its `guid` isn't a web address, so it needs `isPermaLink="false"`. The second item is a short announcement. It has no title or link, which is allowed because it has a `description`, and its `guid` is also its address.

### What is left out

The [specification](https://www.rssboard.org/rss-specification) has a few more channel fields, for copyright, contacts, the hours and days when programs needn't check, and [`cloud`](https://www.rssboard.org/rss-specification#ltcloudgtSubelementOfLtchannelgt), which lets programs ask to be told about updates. The [RSS profile](https://www.rssboard.org/rss-profile) has advice on writing feeds that work in many programs, and describes common extensions, such as [`content:encoded`](https://www.rssboard.org/rss-profile#namespace-elements-content-encoded) for the full text of an article.
