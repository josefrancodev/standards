# CycloneDX

A format for a bill of materials, built with security in mind. It lists the components and services that make up a system, how they depend on each other and which known vulnerabilities affect them.

- **Documentation:** [CycloneDX specification](https://cyclonedx.org/specification/overview/), with the [JSON reference](https://cyclonedx.org/docs/1.7/json/)
- **Publisher:** [OWASP Foundation](https://owasp.org/www-project-cyclonedx/), and Ecma International as [ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/)
- **Version:** 1.7, 21 October 2025
- **License:** [Apache 2.0](https://github.com/CycloneDX/specification/blob/master/LICENSE)

## Purpose

When a new vulnerability is announced, the first question is where the affected component is used. CycloneDX gives every product an inventory that tools can search, and a way for suppliers to say whether a vulnerability really affects them.

## When to use it

Use it to produce a bill of materials during a build, to track components for known vulnerabilities, or to share the exploitability of a vulnerability with customers (known as VEX). Besides software, it can describe hardware, machine learning models and the cryptography a system uses.

It is a snapshot of one product, not a vulnerability database. The inventory needs to be regenerated with each release and compared with current vulnerability data.

## Context

Security teams, software suppliers and build tools use it. The project keeps a [list of tools](https://cyclonedx.org/tool-center/) that create or read it.

[SPDX](../spdx/README.md) covers much of the same ground, with roots in licensing. CycloneDX identifies licences by their SPDX identifiers, and can refer to vulnerabilities by their CVE ID.

## Data model

A `bom` is one document, and `metadata` says which product it describes. Components and services can each have a `bom-ref`, an ID that the rest of the document uses to point at them. Each `dependency` names one of them and lists what it depends on.

```mermaid
classDiagram
  class bom {
    serialNumber
    version
    specVersion
  }
  class metadata {
    timestamp
    component
    supplier
    tools
  }
  class dependency {
    ref
    dependsOn
  }
  class vulnerability {
    id
    ratings
    analysis
    affects
  }
  class component {
    bom-ref
    type
    name
    version
    purl
    licenses
  }
  class service {
    bom-ref
    name
    endpoints
    data
  }

  bom --> "0..1" metadata : metadata
  bom --> "0..*" dependency : dependencies
  bom --> "0..*" vulnerability : vulnerabilities
  bom --> "0..*" component : components
  bom --> "0..*" service : services
  dependency --> component : ref, dependsOn
  vulnerability --> component : affects
```

Dependencies and vulnerabilities can also point to a service, but only the links to `component` are drawn. Components and services can contain others of their own kind. The diagram leaves out compositions, which say how complete the inventory is, along with build steps, attestations, annotations and the details for hardware, models and cryptography.
