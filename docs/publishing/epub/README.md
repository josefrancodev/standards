# EPUB

A file format for digital books and other publications. An EPUB file is a ZIP archive that holds web content, such as HTML, CSS and images, with a description of the publication and its reading order.

- **Documentation:** [EPUB 3](https://www.w3.org/TR/epub/), with an [overview](https://www.w3.org/TR/epub-overview-33/)
- **Publisher:** [W3C](https://www.w3.org/groups/wg/pm/). Earlier versions came from the International Digital Publishing Forum
- **Version:** 3.3, 13 January 2026. Version 3.4 is a [candidate](https://www.w3.org/standards/history/epub-34/) and not yet final
- **License:** [W3C document licence](https://www.w3.org/copyright/document-license-2023/), with royalty-free commitments from working group members. The group lists [no patent disclosures](https://www.w3.org/groups/wg/pm/ipr/)

## Purpose

A book made from web pages is a loose set of files, with nothing to say which belong together or which comes first. EPUB packs them into one file and adds a title, an identifier, a language, a list of contents and a reading order, so any compatible reading app can open it.

## When to use it

Use it to distribute books, reports and similar publications that people read on screens of different sizes. Text can adapt to the screen, and fixed layouts are possible too.

It describes one publication as a file. It isn't a catalogue format for exchanging details about many books between publishers and shops, and it is more than you need for a single web page.

## Context

Publishers use it to deliver ebooks, and reading apps such as Apple Books, Google Play Books and Kobo [support it](https://msi.dublincore.org/standards/epub).

The content uses ordinary web standards, and the basic details, such as title and language, use Dublin Core elements. Two companion specifications cover [reading systems](https://www.w3.org/TR/epub-rs-33/) and [accessibility](https://www.w3.org/TR/epub-a11y-11/). [EPUBCheck](https://www.w3.org/publishing/epubcheck/) tests whether a file is valid.

## Data model

The `container` file points to the `package` document, which describes the publication. Its `manifest` lists every file used, and its `spine` puts the files to be read in order by referring to items in the manifest.

```mermaid
classDiagram
  class container {
    version
  }
  class rootfile {
    full-path
    media-type
  }
  class package {
    unique-identifier
    version
  }
  class metadata {
    dc:identifier
    dc:title
    dc:language
  }
  class manifest {
    id
  }
  class spine {
    page-progression-direction
  }
  class item {
    id
    href
    media-type
    properties
  }
  class itemref {
    idref
    linear
  }

  container --> "1..*" rootfile : lists
  rootfile --> "1" package : locates
  package --> "1" metadata
  package --> "1" manifest
  package --> "1" spine
  manifest --> "1..*" item
  spine --> "1..*" itemref
  itemref --> "1" item : idref
```

The labels "lists" and "locates" are plain descriptions, not EPUB names. The diagram skips the `rootfiles` element that wraps each `rootfile`, and leaves out optional metadata such as `dc:creator`, the `collection` element, and the files for encryption and signatures. It also doesn't show the publication's content or its navigation document, which holds the table of contents.
