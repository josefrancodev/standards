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

A shell is the digital counterpart of one asset. It says which asset it stands for and refers to submodels, each describing one aspect of it, such as its nameplate or its operating data. A submodel holds the actual values, and each value can say what it means by pointing to a shared definition.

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

The specification sets cardinalities only for the end an arrow points to, so the other end is left blank. Shared fields such as `id` and `semanticId` are shown directly on each class, but come from abstract parents such as `Identifiable` and `HasSemantics`.

### The shell and its asset

An asset is anything of value to an organisation: a pump, a whole production line, a batch of steel or a piece of software. The shell and the asset are different things with different identifiers. `id` identifies the shell, and `globalAssetId` identifies the pump. `specificAssetId` holds the names that companies already use, such as a serial number or a customer's part number. An asset needs at least one of the two kinds, because a new one may not have a global identifier yet.

`assetKind` says what sort of thing is being described. The two main kinds are `Type`, a product model such as "pump P200", and `Instance`, one physical pump with its own serial number. The difference decides what information belongs where. The maximum pressure is the same for every P200, so it fits the type. The operating hours belong to one pump. The other kinds are `Batch`, `Role` and `NotApplicable`.

An instance names its model in `assetType`. Its shell can also use `derivedFrom` to point to the shell of the model, so that updates from the manufacturer can be passed on.

### Submodels

A submodel covers one aspect of the asset. A pump might have one for its nameplate, one for its documents and one for its operating data. Keeping them apart lets different people maintain them and lets a company share one without the others.

This is why a submodel has its own `id`, and why the shell holds references to submodels and doesn't contain them. The manufacturer could look after the nameplate while the operator keeps the maintenance records.

`kind` is either `Instance`, for real data, or `Template`, for a pattern that others fill in. This is a different use of "instance" from the one for assets: a product type can have submodels of kind `Instance`, with real data about the model.

### Submodel elements

The content of a submodel is made of submodel elements. Each has an `idShort`, a short name such as `FlowRate` that is unique among its neighbours. The common types are:

- `Property`: a single value, with its data type in `valueType`
- `MultiLanguageProperty`: a text in several languages
- `Range`: a minimum and a maximum (still marked as experimental)
- `File` and `Blob`: a document, as a path to the file or as the content itself
- `SubmodelElementCollection`: a group of different elements, like a form with named fields
- `SubmodelElementList`: a series of elements of the same type
- `Operation`: a function that can be called, such as "start self-test"
- `Entity`: a component, used to list the parts of a machine

Collections and lists can be nested. A document, for instance, is a collection with a title, a version and a file. All the documents of the pump form a list of such collections.

### What the values mean

One manufacturer may call a value `FlowRate` and another `Durchfluss`. A person can guess that they are the same, but software can't. The `semanticId` solves this by pointing to a definition, so two properties with the same `semanticId` mean the same thing whatever their names are.

The definition can be in an outside dictionary, such as ECLASS, or in a `ConceptDescription` sent along with the data. A concept description normally holds the preferred name, the definition and the unit of measure. A property has no unit field of its own, so a bare `12.5` can only be read correctly through its definition. `isCaseOf` links a concept description to the outside definition on which it is based.

### References

A `Reference` is a list of keys, and it comes in two types. A `ModelReference` leads to something in an AAS, such as a submodel or, with several keys, one property inside it. An `ExternalReference` leads to something outside, such as a dictionary entry. The identifiers often look like web addresses, but they don't have to open a page.

### Example

This is a small but complete file in the JSON format, for a fictional pump. JSON uses the plural for fields that hold lists, such as `submodels` for `submodel`.

```json
{
  "assetAdministrationShells": [{
    "modelType": "AssetAdministrationShell",
    "id": "https://example.org/aas/pump-0042",
    "assetInformation": {
      "assetKind": "Instance",
      "globalAssetId": "https://example.org/assets/pump-0042",
      "assetType": "https://example.org/assets/pump-model-p200"
    },
    "submodels": [{ "type": "ModelReference", "keys": [{ "type": "Submodel", "value": "https://example.org/submodels/pump-0042/operation" }] }]
  }],
  "submodels": [{
    "modelType": "Submodel",
    "id": "https://example.org/submodels/pump-0042/operation",
    "idShort": "OperatingData",
    "submodelElements": [
      { "modelType": "Property", "idShort": "FlowRate", "valueType": "xs:decimal", "value": "12.5",
        "semanticId": { "type": "ExternalReference", "keys": [{ "type": "GlobalReference", "value": "https://example.org/dictionary/volume-flow-rate" }] } },
      { "modelType": "File", "idShort": "Manual", "contentType": "application/pdf", "value": "https://example.org/docs/p200-manual.pdf" }
    ]
  }]
}
```

The shell represents `pump-0042`, one physical pump of the model `pump-model-p200`. Its only submodel is linked by a reference whose key repeats the submodel's `id`. The submodel has two elements: a flow rate of 12.5 and the address of the manual. The `semanticId` points to an entry in an outside dictionary, where a reader would find the definition and the unit. The dictionary here is invented. Real data would use an existing one or include a concept description.

### What is left out

The diagram omits `DataElement`, the parent that `Property` and `File` share, and most of the element types. The [metamodel](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/index.html) and its companion parts also cover:

- **[Other submodel elements](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/spec-metamodel/submodel-elements.html):** relationships between elements, capabilities, and events, which are still experimental.
- **[Qualifiers and versions](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/spec-metamodel/common.html):** extra statements about an element, and administrative details such as a version number.
- **[Definitions based on IEC 61360](https://industrialdigitaltwin.io/aas-specifications/IDTA-01003-a/v3.1.1/index.html):** the fields used to describe a concept, including its unit.
- **[API](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2.1/index.html):** the requests for changing and searching shells and submodels. The message flow below shows how to find and read them.
- **[Security](https://industrialdigitaltwin.io/aas-specifications/IDTA-01004/v3.1/index.html):** rules for who can see or change what.
- **[AASX file format](https://industrialdigitaltwin.io/aas-specifications/IDTA-01005/v3.2/index.html):** a package that carries shells together with their documents.

## Message flow

Shells and submodels can be spread over the servers of many companies. The [API part](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2.1/index.html) of the standard therefore describes how to get from an asset to its data in three steps. Here, a maintenance app has scanned the code on the pump and wants its operating data.

```mermaid
sequenceDiagram
  participant A as Maintenance app
  participant D as Discovery service
  participant R as AAS registry
  participant S as Submodel repository
  A->>D: GET /lookup/shells?assetIds=...
  D-->>A: ids of the shells for this asset
  A->>R: GET /shell-descriptors/{shell id}
  R-->>A: descriptor with the submodels' addresses
  Note over A: picks the operating data
  A->>S: GET /submodels/{submodel id}
  S-->>A: Submodel OperatingData
```

Each service answers one question. Discovery says which shells belong to an asset, the registry says where they are, and the repository holds the content. A company can then move its data to another server by updating the registry, without changing the code on the pump.

### What the registry knows

The registry doesn't hold the data. It returns a descriptor, a short entry with the addresses to use. The app looks at the `semanticId` of each submodel to find the one it needs, and calls the address that it was given.

In the diagram, the registry lists the submodels directly. It can also give only the address of the shell. The app then reads the shell, gets the `id`s of its submodels, and looks up their addresses in a separate submodel registry. The specification advises against mixing the two approaches in one registry.

### Putting ids in addresses

The identifiers often look like web addresses, with slashes and colons that would break a request. They are therefore encoded as base64url, a form that only uses characters that are safe in an address. If a request fails, check this first.

The flow leaves out access rights, registering new shells, and changing data. The specification shows this sequence and others, such as finding recent changes, under [interactions](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2.1/http-rest-api/interactions.html).
