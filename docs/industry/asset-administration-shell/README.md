# Asset Administration Shell

A standard structure for the digital twin of an industrial asset, such as a machine, a component or a product. Known as the AAS, it covers the data model, web APIs, access control and a file format for passing twins between companies.

- **Documentation:** [AAS specifications](https://industrialdigitaltwin.io/aas-specifications/)
- **Publisher:** [Industrial Digital Twin Association](https://industrialdigitaltwin.org/en/) (IDTA)
- **Version:** Release 26-01, with [Part 1: Metamodel](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/index.html) at 3.2, July 2026
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the specifications. IDTA members license their patents royalty-free by default, but [can opt out](https://industrialdigitaltwin.org/en/wp-content/uploads/sites/2/2026/09/IDTA_A6_IPR_Policy_V1_2_EN.pdf)

## Purpose

Information about a machine is usually scattered across its manufacturer's, integrator's and operator's systems, each with its own format. The AAS gives every asset one digital counterpart with a common structure, so partners can exchange nameplate data, manuals or operating values without building a new interface each time.

## When to use it

Use it to share data about industrial products and equipment between companies or across their life cycle. It can also carry digital product passports: the specification [maps its model](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/annex/dpp.html) to the European standard for them.

It is a heavy choice for a small system that only needs its own device records. It describes assets and gives access to their data, but doesn't replace the protocols that control machines in real time.

## Context

Most people meet the standard through **submodel templates**. The core model only says how to structure information, while a template fixes the content for one topic, such as a nameplate or a carbon footprint. The IDTA [lists them](https://industrialdigitaltwin.org/en/content-hub/submodels) and [publishes the files](https://github.com/admin-shell-io/submodel-templates) separately from the specifications.

The automotive data space Catena-X [builds its digital twins on it](https://catenax-ev.github.io/docs/standards/CX-0002-DigitalTwinsInCatenaX). Open-source tools include [Eclipse BaSyx](https://eclipse.dev/basyx/), for running twins, and the [AASX Package Explorer](https://github.com/eclipse-aaspe/package-explorer), for viewing and editing them.

Related standards:

- [IEC 63278](https://webstore.iec.ch/en/publication/65628) is the formal international standard for the same concept. It is sold separately, and this page covers the free IDTA specifications.
- [OPC 30270](https://reference.opcfoundation.org/specs/OPC-30270/1) represents the AAS in OPC UA, based on an earlier version of the model.
- ECLASS and the IEC Common Data Dictionary supply [shared definitions](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/annex/general.html) that AAS data can point to.

## Data model

An `AssetAdministrationShell` identifies one asset and refers to its `Submodel`s, each covering one aspect of it. A submodel holds `SubmodelElement`s: single values, files, operations that can be called, or collections of further elements. A `semanticId` says what an element means, for example by pointing to a `ConceptDescription`.

```mermaid
classDiagram
  class AssetAdministrationShell {
    id
    idShort
    administration
    derivedFrom
  }
  class AssetInformation {
    assetKind
    globalAssetId
    specificAssetId
    assetType
  }
  class Submodel {
    id
    idShort
    kind
    semanticId
  }
  class SubmodelElement {
    <<abstract>>
    idShort
    description
    semanticId
    qualifier
  }
  class ConceptDescription {
    id
    idShort
    isCaseOf
  }
  class Property {
    valueType
    value
    valueId
  }
  class File {
    contentType
    value
  }
  class Operation {
    inputVariable
    outputVariable
    inoutputVariable
  }
  class SubmodelElementCollection {
    value
  }

  AssetAdministrationShell --> "1" AssetInformation : assetInformation
  AssetAdministrationShell --> "0..*" Submodel : submodel
  Submodel --> "0..*" SubmodelElement : submodelElement
  SubmodelElement --> "0..1" ConceptDescription : semanticId
  SubmodelElement <|-- Property
  SubmodelElement <|-- File
  SubmodelElement <|-- Operation
  SubmodelElement <|-- SubmodelElementCollection
```

The specification sets cardinalities only for the end an arrow points to, so the other end is left blank. The diagram simplifies a few things:

- Shared fields such as `id` and `semanticId` are shown directly on each class, but come from abstract parents such as `Identifiable` and `HasSemantics`. `Property` and `File` also have an intermediate parent, `DataElement`.
- A shell refers to its submodels, while a submodel contains its elements. The `value` of a collection holds any number of further `SubmodelElement`s.
- A `semanticId` can also point to an outside dictionary such as ECLASS.

It leaves out the other element types, such as `SubmodelElementList`, `Range` and `Entity`, along with the API, security and file format parts.
