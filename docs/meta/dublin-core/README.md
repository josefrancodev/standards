# Dublin Core

A small vocabulary for describing almost anything: a book, a photograph, a dataset or a museum object. It began with 15 simple terms, such as title, creator and date, and later gained more precise ones.

- **Documentation:** [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/), with a [user guide](https://www.dublincore.org/resources/userguide/)
- **Publisher:** [Dublin Core Metadata Initiative](https://www.dublincore.org/) (DCMI)
- **Version:** 20 January 2020
- **License:** [CC BY 4.0](https://www.dublincore.org/about/copyright/). The licence doesn't mention patents, and DCMI's copyright page makes no patent claims

## Purpose

Libraries, archives and websites each describe things in their own way, so a search across all of them is hard. Dublin Core gives them a few terms that mean the same everywhere. A catalogue can keep its detailed records and still share a simple version that others understand.

## When to use it

Use it for basic descriptions that have to work across different kinds of things, or as the common part of a more specialised format.

It is deliberately general. It has no term for the number of a journal issue or the shutter speed of a photo. For details like those, add a vocabulary made for the subject. If your aim is to appear in web search results, [Schema.org](../schema-org/README.md) is the better choice.

## Context

Other standards borrow from it. [EPUB](../../publishing/epub/README.md) books use it for their title and language, [Darwin Core](../../biology/darwin-core/README.md) takes several of its terms, and [DataCite](../../research/datacite/README.md) has a mapping to it.

The original 15 terms are also published as ISO 15836-1, and the most useful of the others as ISO 15836-2. DCMI's own text is free.

## Data model

In Dublin Core, everything that is described is a resource, and a description is a list of statements about it. Each statement has a property and a value, such as "creator: Harbour Museum". All properties are optional and can be repeated, in any order.

```mermaid
classDiagram
  class Resource {
    identifier
    title
    type
    subject
    description
    created
  }
  class Agent
  class LicenseDocument
  class Location
  class LinguisticSystem
  class MediaType

  Resource --> Agent : creator, contributor, publisher
  Resource --> LicenseDocument : license
  Resource --> Location : spatial
  Resource --> LinguisticSystem : language
  Resource --> MediaType : format
  Resource --> Resource : isPartOf, isVersionOf, isFormatOf
```

The fields and relation labels are Dublin Core properties. The boxes around the resource are Dublin Core classes, which say what kind of value is expected. They have no fields, because Dublin Core doesn't describe people or places any further. "Resource" isn't a class of its own and stands for whatever is described.

### The 15 original terms

They answer three kinds of question:

- **What is it about?** `title`, `subject`, `description`, `type`, `source`, `relation`, `coverage`
- **Who is behind it?** `creator`, `contributor`, `publisher`, `rights`
- **Which one is it?** `date`, `format`, `identifier`, `language`

`type` and `format` are easy to mix up. `type` is what the thing is, such as an image or a sound. `format` is its file format or physical form, such as `image/jpeg`. `coverage` is the place or period that something is about, so a book written in Rome about ancient Egypt covers Egypt.

### More precise terms

`date` doesn't say which date. The later terms make such things clear: `created`, `issued` and `modified` are all kinds of `date`. In the same way, `license` is a kind of `rights`, and `spatial` is a kind of `coverage`. Software that only knows the general term can treat the precise one as if it were that.

There are also links between things. `isPartOf` connects a chapter to its book, and `isVersionOf` a new edition to the original. `isFormatOf` connects two forms of the same content, such as a scan and its print.

### Two sets with the same names

The 15 terms exist twice, which surprises many people. The originals are often written with the prefix `dc:`. The whole vocabulary, including a copy of those 15, has the prefix `dcterms:`. The newer set also says what kind of value some terms expect. For most uses, `dc:title` and `dcterms:title` mean the same. DCMI will keep supporting the old set but encourages the new one.

### People and organisations

`creator` is who made the thing, and `contributor` is anyone who helped to make it. `publisher` is whoever made it available. All three can be a person, an organisation or a service. A museum that puts an old photo online is the publisher of that web copy, but it didn't take the photo.

The value can be a name, but a web address that identifies the person is better, because many people share a name.

### One thing at a time

A common mistake is to mix two things in one description. A scan of an old photo isn't the photo. The photo was taken in 1932 on paper, while the scan was made in 2019 as a JPEG file. If one record covers both, its date and format contradict each other. The advice is to describe each separately and link them.

### Example

A fictional museum describes the scan of an old photograph, in XML:

```xml
<record xmlns:dcterms="http://purl.org/dc/terms/">
  <dcterms:identifier>https://museum.example/photos/417/scan</dcterms:identifier>
  <dcterms:title>Fishing boats at low tide</dcterms:title>
  <dcterms:type>http://purl.org/dc/dcmitype/StillImage</dcterms:type>
  <dcterms:creator>Harbour Museum</dcterms:creator>
  <dcterms:created>2019-05-14</dcterms:created>
  <dcterms:issued>2019-06-03</dcterms:issued>
  <dcterms:format>image/jpeg</dcterms:format>
  <dcterms:extent>4.2 MB</dcterms:extent>
  <dcterms:subject>Fishing boats</dcterms:subject>
  <dcterms:subject>Tides</dcterms:subject>
  <dcterms:spatial>North Quay</dcterms:spatial>
  <dcterms:isFormatOf>https://museum.example/photos/417</dcterms:isFormatOf>
  <dcterms:license>https://creativecommons.org/licenses/by/4.0/</dcterms:license>
</record>
```

The record is about the scan, so the creator is the museum and the dates are from 2019. The museum made the file in May and put it online in June. `isFormatOf` leads to the record of the paper photo, which has the photographer and the year 1932. There are two subjects because properties can be repeated. The value of `type` comes from Dublin Core's own short list.

The `record` element is made up. Dublin Core only defines the terms, and each format that uses them decides how to wrap them.

### What is left out

The section shows about half of the 55 properties. The documentation also has:

- **[All the properties](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/):** more dates and links, and terms for teaching material and for how a collection grows.
- **The type list:** 12 kinds of resource, such as `Text`, `Sound`, `Dataset` and `PhysicalObject`.
- **Use in linked data:** how the terms work in [RDF](../rdf/README.md), with the full addresses of the terms and the formal rules for their values.

A community usually writes down which terms it requires and how to fill them in. DCMI calls this an [application profile](https://www.dublincore.org/specifications/dublin-core/profile-guidelines/).
