# CycloneDX

A format for a bill of materials, built with security in mind. It lists the components and services that make up a system, how they depend on each other and which known vulnerabilities affect them.

- **Documentation:** [CycloneDX specification](https://cyclonedx.org/specification/overview/), with the [JSON reference](https://cyclonedx.org/docs/1.7/json/)
- **Publisher:** [OWASP Foundation](https://owasp.org/www-project-cyclonedx/), and Ecma International as [ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/)
- **Version:** 1.7, 21 October 2025. The latest patch, [1.7.2](https://github.com/CycloneDX/specification/releases/tag/1.7.2) of 17 September 2026, only corrects the XML schema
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

A bill of materials, or BOM, works like the parts list of a machine. It says which parts are inside, how they depend on each other and which of them have known faults. In CycloneDX each BOM is one document with a fixed section for each of these: `components` and `services` for the parts, `dependencies` for the links and `vulnerabilities` for the faults. The sections refer to each other through short IDs.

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
  class composition {
    aggregate
    assemblies
    dependencies
  }
  class service {
    bom-ref
    name
    endpoints
    data
  }
  class component {
    bom-ref
    type
    name
    version
    purl
    licenses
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

  bom --> "0..1" metadata : metadata
  bom --> "0..*" composition : compositions
  bom --> "0..*" service : services
  bom --> "0..*" component : components
  bom --> "0..*" dependency : dependencies
  bom --> "0..*" vulnerability : vulnerabilities
  component "1..*" <-- dependency : ref, dependsOn
  component "0..*" <-- vulnerability : affects
```

Dependencies, compositions and vulnerabilities can all point to services as well as components. Only the main links are drawn.

### The product and its parts

`metadata.component` is the product that the BOM describes, such as version 4.1.0 of an app. The `components` list holds what it is made of. Both use the same structure, because one supplier's product is often another's part.

The `type` says what kind of thing a component is. Most entries in a software BOM are `library`, `framework` or `application`. Other values include `container`, `operating-system`, `firmware`, `device`, `machine-learning-model` and `cryptographic-asset`, which is how one format can describe more than software.

A name and version are too vague to search with, since two ecosystems can each have a package with the same name. The `purl`, or [package URL](https://github.com/package-url/purl-spec), solves this by adding where the package comes from, as in `pkg:npm/example@1.0.0`. Scanners can use it to match a component with vulnerability data. `hashes` can identify the exact file.

A `service` is something the product calls over a network or from another process, such as a payment API. It isn't shipped with the product, but it receives or returns data. `endpoints` says where it is, and `data` says which kinds of data flow in or out.

### Dependencies

A `bom-ref` is an ID that is unique within the BOM. Each entry in `dependencies` takes the `bom-ref` of one part in `ref`, and lists the parts it needs directly in `dependsOn`. If an app uses library A, and A uses library B, there is one entry for the app and one for A. By following the entries, you can find out why B is there at all.

It is easy to confuse this with nesting. A component can hold its own `components` list, which says that the inner parts are physically included in it, like files in a container image. The two are recorded separately because a product can need something that it doesn't contain.

A part with no dependencies should still have an entry, with nothing in `dependsOn`. A part with no entry means that its dependencies are unknown. A `composition` can make this explicit for a group of parts, with an `aggregate` such as `complete`, `incomplete` or `unknown`.

### Licences

`licenses` can hold a licence `id` from the [SPDX License List](https://spdx.org/licenses/), the name of any other licence, or an `expression` such as `MIT OR Apache-2.0`. The `acknowledgement` tells two situations apart. A `declared` licence is what the authors say they intended. A `concluded` one is the result of someone checking.

### Vulnerabilities and whether they matter

Each `vulnerability` has an `id`, often a [CVE](../../security/cve-record-format/README.md) ID, and `affects` points to the parts concerned. `ratings` can hold several severity scores, because sources don't always agree.

A product with a vulnerable part isn't always at risk. The faulty function may never be called, for example. Suppliers use `analysis` to say what they found, and this kind of statement is known as VEX (Vulnerability Exploitability eXchange). Its `state` is one of:

- `in_triage`: still being investigated
- `exploitable`: the problem may be usable against this product
- `not_affected`: it isn't, and `justification` should say why, for example `code_not_reachable`
- `resolved` or `resolved_with_pedigree`: fixed, the second with evidence of the change
- `false_positive`: the vulnerability was matched to this part by mistake

The parts of a release stay the same, but new vulnerabilities in them keep being found. A supplier can therefore publish the analysis in a separate BOM that points back to the first one.

### A document or a graph

[SPDX](../spdx/README.md) describes the same subject in a different way. In CycloneDX, a licence is a field of its component and a dependency is an entry in a list. In SPDX 3, licences and vulnerabilities are elements with their own global IDs, and each link between elements is an object too. A CycloneDX file is usually shorter for the same content. In SPDX, a link can carry facts of its own, and many documents can refer to the same element.

### Example

This is a complete BOM for a fictional app with one library:

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.7",
  "serialNumber": "urn:uuid:7c1f0c52-3a53-4a0e-9d6b-2f1f5f0b9a11",
  "version": 1,
  "metadata": {
    "component": { "bom-ref": "app", "type": "application", "name": "harbour-board", "version": "4.1.0" }
  },
  "components": [{
    "bom-ref": "parser",
    "type": "library",
    "name": "example-tide-parser",
    "version": "2.3.0",
    "purl": "pkg:generic/example-tide-parser@2.3.0",
    "licenses": [{ "license": { "id": "MIT", "acknowledgement": "declared" } }]
  }],
  "dependencies": [
    { "ref": "app", "dependsOn": ["parser"] },
    { "ref": "parser" }
  ],
  "vulnerabilities": [{
    "id": "CVE-1900-10001",
    "affects": [{ "ref": "parser" }],
    "analysis": { "state": "not_affected", "justification": "code_not_reachable" }
  }]
}
```

The product is `harbour-board` 4.1.0, and it needs `example-tide-parser` 2.3.0. The empty entry for `parser` says that the library has no dependencies of its own. The library has a known vulnerability, with a made-up CVE ID. A scanner would report it, but the supplier states that the app never runs the faulty code. The [CVE Record Format page](../../security/cve-record-format/README.md#example) shows the record for this vulnerability, and the [SPDX page](../spdx/README.md#example) describes the same app and library.

### What is left out

The [JSON reference](https://cyclonedx.org/docs/1.7/json/) lists every field, and the format can also be written as XML or Protocol Buffers. These are the main areas not covered here:

- **History of a component:** `pedigree` records what a modified component was based on, and `evidence` records how a tool identified it.
- **Other kinds of parts:** there are extra details for [cryptography](https://cyclonedx.org/capabilities/cbom/), [machine learning models](https://cyclonedx.org/capabilities/mlbom/) and [hardware](https://cyclonedx.org/capabilities/hbom/).
- **How it was made:** [`formulation`](https://cyclonedx.org/docs/1.7/json/#formulation) describes build steps and workflows.
- **Compliance:** [attestations](https://cyclonedx.org/capabilities/attestations/) link claims and evidence to the requirements of a standard.
- **Links between BOMs:** [BOM-Link](https://cyclonedx.org/capabilities/bomlink/) is an address for a BOM, or for one part inside it.
- **Comments and sources:** [`annotations`](https://cyclonedx.org/docs/1.7/json/#annotations) hold remarks, and [`citations`](https://cyclonedx.org/docs/1.7/json/#citations) say who supplied which information.
