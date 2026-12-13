# JSON Schema

A language for describing what JSON data should look like. A schema is itself a JSON document, and a validator uses it to check whether other JSON documents match.

- **Documentation:** [JSON Schema specification](https://json-schema.org/specification), with the guide [Understanding JSON Schema](https://json-schema.org/understanding-json-schema)
- **Publisher:** [JSON Schema](https://json-schema.org/), an open source project
- **Version:** Draft 2020-12
- **License:** [BSD 3-Clause or Academic Free License 3.0](https://github.com/json-schema-org/json-schema-spec/blob/main/LICENSE), at your choice

## Purpose

JSON says how data is written, but not which fields to expect or what they may contain. JSON Schema lets you state those rules once, in a form that people can read and software can enforce, whatever programming language each side uses.

## When to use it

Use it to validate API requests, configuration files and messages, or to generate forms, documentation and code from a single definition.

It checks the structure of one document. It is a poor fit for rules that depend on outside data, such as whether a customer exists, and it doesn't describe an API's endpoints.

## Context

Validators and other [tools](https://json-schema.org/tools) exist for most programming languages. [OpenAPI](../../software/openapi/README.md) and [AsyncAPI](../../software/asyncapi/README.md) both use it to describe the data in an API, with their own extensions.

Despite the name "draft", it is in wide production use. It has been published as a series of IETF Internet-Drafts, but is not a finished IETF standard. Versions differ, and older ones such as Draft 7 are still common, so state yours with `$schema`.

## Data model

A schema is a set of keywords, all of them optional. The specification groups them into vocabularies, and the diagram shows the main four with a few keywords from each. Applicator keywords contain further schemas, which is how a schema describes nested data: each entry in `properties` is a schema of its own.

```mermaid
classDiagram
  class Schema
  class Core {
    $schema
    $id
    $ref
    $defs
  }
  class MetaData["Meta-Data"] {
    title
    description
    default
    examples
  }
  class Validation {
    type
    enum
    required
    minimum
    maxLength
    pattern
  }
  class Applicator {
    properties
    items
    allOf
    anyOf
    oneOf
    if / then / else
  }

  Schema --> Core : identifies and reuses
  Schema --> MetaData : documents
  Schema --> Validation : checks values
  Schema --> Applicator : describes nested data
  Applicator --> "0..*" Schema : contains
```

The relation labels are plain descriptions, not names from the specification. `$defs` also contains schemas, kept there for reuse through `$ref`. The diagram leaves out the vocabularies for formats, encoded content and unevaluated fields, and most individual keywords. A schema can also be simply `true` or `false`, to accept or reject everything.
