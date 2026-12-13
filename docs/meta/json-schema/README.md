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

There are always two documents: the data, which the specification calls an instance, and the schema that describes it. A schema is a set of keywords, all of them optional, and each keyword adds a rule or a note. The specification groups keywords into vocabularies. The diagram shows the main four, with a few keywords from each.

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
  Schema --> Applicator : nests and combines
  Applicator --> "0..*" Schema : contains
```

The relation labels are plain descriptions, not names from the specification. The loop on the right is there because some keywords contain further schemas, so a schema can describe data of any depth.

### Types and limits

JSON has six types: `object`, `array`, `string`, `number`, `boolean` and `null`. The `type` keyword says which are allowed, and it also accepts `integer` for numbers without a fraction. It can be a list, so `["string", "null"]` allows a text or nothing.

Other keywords set limits within a type. `minimum` and `maximum` apply to numbers, `maxLength` and `pattern` to strings, and `minItems` to arrays. `enum` lists the exact values allowed, and `const` allows only one.

An empty schema accepts everything, and each limit you add rules something out. A limit for one type ignores values of the others. A schema with only `maxLength: 10` limits strings, but it accepts the number 5 or a whole object. To demand a string, add `type` as well.

### Objects and arrays

`properties` gives a schema for each named property of an object. It doesn't make any of them mandatory. That is the job of `required`, a list of the names that must be present.

Properties that the schema doesn't mention are accepted by default. This lets data grow without breaking older schemas, but it also hides spelling mistakes. Set `additionalProperties` to `false` to reject them.

For an array, `items` is one schema that every item must match. When the position matters, as in a pair of latitude and longitude, `prefixItems` gives a schema for each of the first places. `items` then covers the rest.

### Combining schemas

Some rules involve a choice. These keywords each take a list of schemas and differ in how many must match:

- `allOf`: all of them
- `anyOf`: one or more
- `oneOf`: exactly one

A payment, for example, might be either a card or a bank transfer, each with its own schema. With `oneOf`, data that fits both is rejected, so the options must not overlap.

`not` takes one schema, which must not match. `if`, `then` and `else` express a condition: if the country is Canada, then the postcode must follow the Canadian pattern.

These keywords add checks, and don't work like inheritance in a programming language. A schema inside `allOf` can't relax or replace a rule from another. This often causes trouble with `additionalProperties: false`, which only knows the properties listed beside it and rejects those described in the other schemas. `unevaluatedProperties` was designed to take them into account.

### Reusing schemas

The same shape often appears in several places, such as a billing address and a delivery address. `$defs` is a place to keep such schemas under a name, and `$ref` points to one. A definition in `$defs` has no effect until something refers to it.

`$id` gives a schema its own address, which is a URI. Other schemas can then refer to it, even from another file. The address is a name, and there may be nothing to download there.

`$schema` says which version of JSON Schema is used. Without it, each tool decides for itself.

### Notes that don't check anything

`title`, `description` and `examples` are for people and for tools such as form builders. `default` is in the same group. It records a suggested value, and the specification doesn't ask validators to fill it in. The specification calls these annotations, as opposed to assertions, which can fail.

`format` says that a string is, for example, a `date`, an `email` or a `uri`. It sounds like a check, but in this version it is an annotation by default. A validator may have a setting to enforce it.

### Example

This is a complete schema for a booking at a fictional campsite:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/booking",
  "title": "Campsite booking",
  "type": "object",
  "properties": {
    "arrival": { "type": "string", "format": "date" },
    "nights": { "type": "integer", "minimum": 1, "maximum": 28 },
    "guests": {
      "type": "array",
      "items": { "$ref": "#/$defs/guest" },
      "minItems": 1
    }
  },
  "required": ["arrival", "nights", "guests"],
  "$defs": {
    "guest": {
      "type": "object",
      "properties": { "name": { "type": "string" } },
      "required": ["name"]
    }
  }
}
```

And this is an instance that a validator rejects:

```json
{
  "arrival": "2027-07-10",
  "nights": 0,
  "guests": [{ "name": "Guest One" }, { "age": 9 }],
  "dog": true
}
```

There are two errors. `nights` is below the minimum of 1. The second guest has no `name`, which the schema in `$defs` requires for every item in the list. The `dog` and `age` properties are not errors, because nothing in the schema forbids extra ones.

### What is left out

The tour covers the most common keywords. The [guide](https://json-schema.org/understanding-json-schema) and the [specification](https://json-schema.org/specification) also describe:

- **The rest of the keywords:** the [keyword reference](https://json-schema.org/understanding-json-schema/keywords) lists them all, with their meaning.
- **More rules for objects:** [`patternProperties` and `propertyNames`](https://json-schema.org/understanding-json-schema/reference/object) apply to names that follow a pattern. [`dependentRequired` and `dependentSchemas`](https://json-schema.org/understanding-json-schema/reference/conditionals) apply when a certain property is present.
- **Data inside strings:** [`contentEncoding` and `contentMediaType`](https://json-schema.org/understanding-json-schema/reference/non_json_data) describe a string that holds something else, such as an image in Base64.
- **Schemas that others can extend:** [`$dynamicRef`](https://json-schema.org/draft/2020-12/json-schema-core#name-dynamic-references-with-dyn) is a reference that another schema can redirect.
- **New keywords:** a [vocabulary](https://json-schema.org/draft/2020-12/json-schema-core#name-meta-schemas-and-vocabulari) can define its own, which is how OpenAPI adds to the standard ones.

A schema can also be simply `true` or `false`, to accept or reject everything.
