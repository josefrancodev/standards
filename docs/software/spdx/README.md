# SPDX

System Package Data Exchange is a format for a bill of materials: a list of what a piece of software or another system is made of, where each part came from and how it is licensed.

- **Documentation:** [SPDX specifications](https://spdx.dev/use/specifications/), with the [3.0.1 text](https://spdx.github.io/spdx-spec/v3.0.1/)
- **Publisher:** [SPDX](https://spdx.dev/learn/overview/), a Linux Foundation project
- **Version:** 3.0.1, December 2024. Version 2.2.1 is also published as ISO/IEC 5962:2021
- **License:** [Community Specification License 1.0](https://github.com/spdx/spdx-spec/blob/develop/LICENSE), with some older parts under CC BY 3.0

## Purpose

Most software is built from other people's components. SPDX gives suppliers and customers a common way to list those components, so that they can check licences, trace origins and find out whether a vulnerable part is in use.

## When to use it

Use it to publish or exchange a software bill of materials (SBOM), especially when licence compliance matters. Version 3 also covers AI models, datasets and build details.

Version 3 was a major redesign, and many tools still work with 2.2 or 2.3. Check what your tools and customers accept before choosing a version. SPDX records what is in a product, and finding the vulnerabilities in it takes a separate tool or data source.

## Context

Software suppliers, open source projects and compliance teams use it. [CycloneDX](../cyclonedx/README.md) covers much of the same ground. SPDX began with licensing and CycloneDX with security, though both now do both, so the choice often depends on your tools and customers.

The [SPDX License List](https://spdx.org/licenses/) is useful on its own. Its short identifiers, such as `MIT` and `Apache-2.0`, are widely used in source files and package managers.

## Data model

A bill of materials lists the parts of a product, where they came from and how they fit together. SPDX 3 describes this as a graph. Each thing in it is an `Element` with its own ID: a package, a file, a licence, a person. Each statement that connects things is a `Relationship`, such as "this package depends on that one".

```mermaid
classDiagram
  class SpdxDocument {
    profileConformance
    rootElement
    dataLicense
  }
  class Relationship {
    relationshipType
    completeness
  }
  class Element {
    <<abstract>>
    spdxId
    name
    verifiedUsing
    externalIdentifier
  }
  class CreationInfo {
    specVersion
    created
  }
  class Agent {
    name
  }
  class Package {
    packageVersion
    packageUrl
    downloadLocation
    suppliedBy
  }
  class File {
    contentType
    fileKind
    copyrightText
  }
  class LicenseExpression {
    licenseExpression
  }
  class Vulnerability {
    publishedTime
    modifiedTime
  }

  SpdxDocument --> "0..*" Element : element
  Relationship --> "1" Element : from
  Relationship --> "1..*" Element : to
  Element --> "1" CreationInfo : creationInfo
  CreationInfo --> "1..*" Agent : createdBy
  Element <|-- Package
  Element <|-- File
  Element <|-- LicenseExpression
  Element <|-- Vulnerability
```

The arrows with a hollow head mean "is a kind of". The diagram collapses the levels in between, so fields such as `suppliedBy` and `copyrightText` really come from a shared parent. `SpdxDocument`, `Relationship` and `Agent` are elements too, though that isn't drawn.

### Elements and who described them

The `spdxId` of an element is a URI, so it is meant to be unique everywhere, beyond the file it appears in. Another document can refer to the same element without copying it.

Every element also has a `CreationInfo`, which says who made the description and when. A bill of materials is a set of claims, so readers need to know who is making them. The creator is an `Agent`, which can be a `Person`, an `Organization` or a `SoftwareAgent`. It isn't necessarily the author of the software. A company can describe a library that somebody else wrote.

### Packages and files

A `Package` is a unit of software that is distributed, such as a library, an archive or a container image. A `File` is a single file or a directory. Suppliers often list only packages, and add files when they need more detail, for example to show which ones have a different licence.

The `packageUrl` identifies a package well enough to search for it. It is a [package URL](https://github.com/package-url/purl-spec), which combines the ecosystem, name and version, as in `pkg:npm/example@1.0.0`. `primaryPurpose` says what the thing is for, with values such as `library`, `application`, `container`, `firmware` and `operatingSystem`. `verifiedUsing` can hold a hash, to check that you have the same file.

`originatedBy` and `suppliedBy` separate the party that a package originally came from and the one that you got it from. They differ when a distributor passes on someone else's work.

### Relationships

A relationship reads as a sentence: `from`, then the `relationshipType`, then one or more `to` elements. Around sixty types exist. These are some common ones:

- `contains`: the second thing is inside the first, like a file in a package
- `dependsOn`: the first thing needs the second, which may be delivered separately
- `hasStaticLink` and `hasDynamicLink`: how a library is linked in
- `hasDeclaredLicense` and `hasConcludedLicense`: connect software to a licence
- `hasAssociatedVulnerability`: connects a package or file to a vulnerability

Because a link is an object, it can carry facts of its own. `completeness` says whether the list in `to` is `complete` or `incomplete`. A `LifecycleScopedRelationship` adds a `scope` such as `build`, `test` or `runtime`, so a testing tool isn't mistaken for something that ships to customers.

SPDX also separates "none" from "unknown". To state that a package has no dependencies, the relationship points to the special element `NoneElement`. To say that you make no claim, it points to `NoAssertionElement`.

### Declared and concluded licences

The declared licence is the one found in the software itself, for example in its `LICENSE` file. The concluded licence is the one that the author of the SPDX data decided on after looking into it. They can differ, for instance when a package says MIT but contains a file copied from a GPL project. When they do, the relationship for the concluded licence should have a `comment` that explains why.

Most licences can be written as a `LicenseExpression`, a short text such as `MIT OR Apache-2.0` that uses identifiers from the SPDX License List.

### Vulnerabilities

A `Vulnerability` is an element as well, usually with a [CVE](../../security/cve-record-format/README.md) ID as an `externalIdentifier`. Severity scores and judgements are special relationships that run from the vulnerability to the software. Four of them cover VEX (Vulnerability Exploitability eXchange), which says whether a product is really at risk: affected, not affected, fixed or under investigation. The "not affected" one needs a reason, such as `vulnerableCodeNotInExecutePath`.

### Documents and profiles

An `SpdxDocument` gathers elements so that they can be exchanged together, usually as one file. Its `rootElement` says where to start reading. That can be an `Sbom`, a collection that describes one package.

SPDX 3 is divided into profiles, each with the classes and rules for one subject: `core`, `software`, `security`, `build`, `ai`, `dataset` and others. `profileConformance` lists the ones that a document follows, so a reader knows what to expect. In JSON, fields from outside the core carry the name of their profile, as in `software_packageVersion`.

### A graph or a document

[CycloneDX](../cyclonedx/README.md) covers the same subject with one document that has a fixed section for each kind of information. There, a licence is a field of its component and IDs are normally local to the file. In SPDX 3, facts are spread over more objects, which takes more space. In return, each link can have its own author, date and degree of completeness, and different documents can point to the same element.

### Example

This is part of an SPDX document, for the same fictional app and library as on the CycloneDX page:

```json
[
  { "type": "software_Package", "spdxId": "https://example.org/spdx/app",
    "creationInfo": "_:info",
    "name": "harbour-board", "software_packageVersion": "4.1.0",
    "software_primaryPurpose": "application" },

  { "type": "software_Package", "spdxId": "https://example.org/spdx/parser",
    "creationInfo": "_:info",
    "name": "example-tide-parser", "software_packageVersion": "2.3.0",
    "software_packageUrl": "pkg:generic/example-tide-parser@2.3.0" },

  { "type": "Relationship", "spdxId": "https://example.org/spdx/rel-1",
    "creationInfo": "_:info", "relationshipType": "dependsOn", "completeness": "complete",
    "from": "https://example.org/spdx/app", "to": ["https://example.org/spdx/parser"] },

  { "type": "simplelicensing_LicenseExpression", "spdxId": "https://example.org/spdx/mit",
    "creationInfo": "_:info", "simplelicensing_licenseExpression": "MIT" },

  { "type": "Relationship", "spdxId": "https://example.org/spdx/rel-2",
    "creationInfo": "_:info", "relationshipType": "hasDeclaredLicense",
    "from": "https://example.org/spdx/parser", "to": ["https://example.org/spdx/mit"] }
]
```

There are five elements: two packages, a licence and two relationships. The first relationship says that `harbour-board` depends on `example-tide-parser`, and that this is its only dependency. The second says that the library declares the MIT licence. The packages don't mention each other, so the links can only be found by reading the relationships.

A complete file would place these in an `@graph` list, next to the `SpdxDocument`, the `CreationInfo` that `_:info` refers to and the agent who created it.

### What is left out

The tour covers the core, software, licensing and security profiles in outline. The [specification](https://spdx.github.io/spdx-spec/v3.0.1/) also describes:

- **All relationship types:** the [full list](https://spdx.github.io/spdx-spec/v3.0.1/model/Core/Vocabularies/RelationshipType/) includes tests, documentation, patches and build inputs.
- **Security assessments:** the [security profile](https://spdx.github.io/spdx-spec/v3.0.1/model/Security/Security/) has a class for each scoring system and VEX status.
- **Detailed licensing:** [expanded licensing](https://spdx.github.io/spdx-spec/v3.0.1/model/ExpandedLicensing/ExpandedLicensing/) breaks an expression into objects and describes custom licences.
- **Other subjects:** there are profiles for [builds](https://spdx.github.io/spdx-spec/v3.0.1/model/Build/Build/), [AI models](https://spdx.github.io/spdx-spec/v3.0.1/model/AI/AI/) and [datasets](https://spdx.github.io/spdx-spec/v3.0.1/model/Dataset/Dataset/).
- **Parts of files:** a [`Snippet`](https://spdx.github.io/spdx-spec/v3.0.1/model/Software/Classes/Snippet/) marks a range of lines or bytes, such as copied code.
- **Version 2:** its structure is different. The project describes [what changed from 2.3 to 3.0](https://spdx.github.io/using/diff/v2.3-v3.0/).
