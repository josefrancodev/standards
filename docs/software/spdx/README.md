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

Nearly everything in SPDX 3 is an `Element` with its own ID, and a `Relationship` is an element that connects others. For example, one can say that a package `contains` a file or `dependsOn` another package. An `SpdxDocument` gathers elements together, and `CreationInfo` records who described them and when.

```mermaid
classDiagram
  class SpdxDocument {
    profileConformance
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
    description
    verifiedUsing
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
    copyrightText
  }
  class File {
    contentType
    fileKind
    copyrightText
  }

  SpdxDocument --> "0..*" Element : element
  Relationship --> "1" Element : from
  Relationship --> "1..*" Element : to
  Element --> "1" CreationInfo : creationInfo
  CreationInfo --> "1..*" Agent : createdBy
  Element <|-- Package
  Element <|-- File
```

The diagram collapses the levels between `Element` and `Package` or `File`, so fields such as `copyrightText` really come from a shared parent. `SpdxDocument`, `Relationship` and `Agent` are elements too, though that isn't drawn. Licences are attached through relationships such as `hasDeclaredLicense`. Snippets, vulnerabilities, AI models, datasets and builds are left out.
