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

The content uses ordinary web standards, and the basic details, such as title and language, use [Dublin Core](../../meta/dublin-core/README.md) elements. Two companion specifications cover [reading systems](https://www.w3.org/TR/epub-rs-33/) and [accessibility](https://www.w3.org/TR/epub-a11y-11/). [EPUBCheck](https://www.w3.org/publishing/epubcheck/) tests whether a file is valid.

## Data model

A printed book holds its pages together with a binding, and the reader can see where it starts. A digital book is a set of separate files, so something has to say what they are and how to read them. In EPUB this is the job of one XML file, the package document. Most of the boxes below are elements inside it.

```mermaid
classDiagram
  class container {
    rootfile
  }
  class package {
    version
    unique-identifier
  }
  class metadata {
    dc:identifier
    dc:title
    dc:language
    dcterms:modified
  }
  class manifest
  class item {
    id
    href
    media-type
    properties
  }
  class spine {
    page-progression-direction
  }
  class itemref {
    idref
    linear
  }
  class content["content document"] {
    text
    images
  }
  class navigation["navigation document"] {
    toc
    page-list
    landmarks
  }

  container --> "1..*" package : locates
  package --> "1" metadata
  package --> "1" manifest
  package --> "1" spine
  manifest --> "1..*" item
  spine --> "1..*" itemref
  itemref --> "1" item : idref
  item --> "0..1" navigation : href
  item --> "0..1" content : href
```

`container` is the file `META-INF/container.xml`, and the two document boxes at the bottom are files of their own. "Locates" is a plain description, not an EPUB name.

### Opening the book

An EPUB file is a ZIP archive with two fixed points. The first file, `mimetype`, says that the archive is an EPUB. Then `META-INF/container.xml` says where the package document is, in an element called `rootfile`. The publisher chooses the names of the book's own files and how to arrange them.

The container can list more than one package document, each for a different rendering of the same publication. The specification doesn't say how to choose between them.

### Describing the book

The `metadata` lets a reading app show the book on a shelf. Four things are required:

- `dc:title`: the first one is the main title.
- `dc:language`: the language of the text.
- `dc:identifier`: an ISBN, a UUID or a similar code. A book can have several, and `unique-identifier` on the `package` points to the main one.
- `dcterms:modified`: when the file was last changed.

The identifier should stay the same after small corrections, while the modification date changes. Authors go in `dc:creator`, which is optional. A `meta` element can add detail to another element, for example to say that a person is the illustrator.

The `version` of the package is `3.0` for every EPUB 3 book, including those that follow version 3.3 of the specification.

### Manifest and spine

These two lists are easy to confuse. The `manifest` is the inventory. It has one `item` for every file used to show the book: chapters, images, fonts and styles. Its order means nothing. The `spine` is the reading order. It has one `itemref` for each document to be read in turn, and each refers to an item by its `id`. An item can appear in the spine only once.

An image inside a chapter is in the manifest only, since nobody turns the page to reach it. A chapter is in both. Every document that the book links to must be in the spine as well, even if it isn't part of the main text. A page of notes, for example, can be marked `linear="no"`, which tells the app that it can be read out of sequence.

In the manifest, `properties` picks out special files, such as the cover image (`cover-image`).

### Content and navigation

The chapters are content documents, written in XHTML or SVG. Reading apps must support a fixed list of other formats for images, audio, fonts and so on. If a book uses anything else, it normally has to provide an alternative.

By default, text flows to fit the screen, so there are no fixed pages. Picture books and others that depend on an exact layout can set `rendition:layout` to `pre-paginated`, and then each document is one page.

Exactly one item is the navigation document, marked with the property `nav`. It is an XHTML page with lists of links. The `toc` list is required. It is the table of contents, with places to jump to, while the spine is the path through the whole book. `page-list` is optional and can match places in the text to the pages of a printed edition. `landmarks` points to key parts, such as the start of the main text.

### Example

This is the package document of a fictional book with two chapters:

```xml
<package xmlns="http://www.idpf.org/2007/opf" version="3.0" unique-identifier="book-id">
  <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
    <dc:identifier id="book-id">urn:uuid:0b7c2a54-6f19-4e3d-8d52-91c4f7a6be08</dc:identifier>
    <dc:title>The Lighthouse Garden</dc:title>
    <dc:language>en-GB</dc:language>
    <dc:creator>Ida Marlow</dc:creator>
    <meta property="dcterms:modified">2026-12-01T09:00:00Z</meta>
  </metadata>
  <manifest>
    <item id="nav" href="nav.xhtml" media-type="application/xhtml+xml" properties="nav"/>
    <item id="cover" href="cover.png" media-type="image/png" properties="cover-image"/>
    <item id="style" href="book.css" media-type="text/css"/>
    <item id="notes" href="notes.xhtml" media-type="application/xhtml+xml"/>
    <item id="ch1" href="chapter1.xhtml" media-type="application/xhtml+xml"/>
    <item id="ch2" href="chapter2.xhtml" media-type="application/xhtml+xml"/>
  </manifest>
  <spine>
    <itemref idref="ch1"/>
    <itemref idref="ch2"/>
    <itemref idref="notes" linear="no"/>
  </spine>
</package>
```

The `unique-identifier` points to the element with the `id` `book-id`. The manifest has six files, but the spine only has three: two chapters, then the notes, which are opened from links in the text. The navigation document is in the manifest but not in the spine, so the app uses it for its contents menu without showing it as a page.

### What is left out

The diagram skips the `rootfiles` element that wraps each `rootfile`, and most of the optional metadata. The [specification](https://www.w3.org/TR/epub/) also describes:

- **[More metadata](https://www.w3.org/TR/epub/#sec-pkg-metadata):** subjects, dates, contributors and links to outside records.
- **[Fallbacks](https://www.w3.org/TR/epub/#sec-resource-fallbacks):** how to offer an alternative to an unsupported format.
- **[Fixed layouts](https://www.w3.org/TR/epub/#sec-fixed-layouts):** page sizes, orientation and two-page spreads.
- **[Media overlays](https://www.w3.org/TR/epub/#sec-media-overlays):** recorded narration that keeps in step with the text.
- **[Encryption](https://www.w3.org/TR/epub/#sec-container-metainf-encryption.xml) and [signatures](https://www.w3.org/TR/epub/#sec-container-metainf-signatures.xml):** optional files in `META-INF`.
- **[Collections](https://www.w3.org/TR/epub/#sec-pkg-collections):** named groups of files within the book.
