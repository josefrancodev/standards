# OpenAPI

A standard way to describe an HTTP API in a JSON or YAML document: its endpoints, what they accept and what they return. It was originally based on the Swagger Specification.

- **Documentation:** [OpenAPI Specification](https://spec.openapis.org/oas/latest.html), with a [learning guide](https://learn.openapis.org/)
- **Publisher:** [OpenAPI Initiative](https://www.openapis.org/about), under the Linux Foundation
- **Version:** 3.2.1, 10 September 2026
- **License:** [Apache 2.0](https://github.com/OAI/OpenAPI-Specification/blob/main/LICENSE)

## Purpose

Without a shared description, anyone who uses an API has to rely on hand-written documentation or read the code. An OpenAPI document gives people and tools the same precise definition, so documentation, client code and tests can all come from one source.

## When to use it

Use it for HTTP APIs, whether you design the description first or generate it from existing code.

It describes requests and their responses. For APIs built on events or message queues, use [AsyncAPI](../asyncapi/README.md). It also has no place in GraphQL or gRPC, which define their own schema languages.

## Context

API teams, gateways, documentation sites and code generators all use it. The initiative keeps a [list of tools](https://tools.openapis.org/), and not all of them support the newest version, so check before you upgrade.

Data is described with [JSON Schema](../../meta/json-schema/README.md). Since version 3.1, OpenAPI's schemas extend Draft 2020-12, while 3.0 uses its own variation of an older draft.

## Data model

An API has paths, such as `/orders/{id}`, and each path has an operation for every HTTP method it supports. An operation lists its parameters, an optional request body and its possible responses by status code. The body of a request or response can come in several media types, such as JSON or XML, each with its own schema.

```mermaid
classDiagram
  class OpenAPI {
    openapi
    servers
    security
    tags
  }
  class Info {
    title
    version
    description
    license
  }
  class PathItem["Path Item"] {
    summary
    servers
  }
  class Operation {
    operationId
    summary
    tags
    deprecated
  }
  class Parameter {
    name
    in
    required
  }
  class RequestBody["Request Body"] {
    description
    required
  }
  class Response {
    description
    headers
  }
  class MediaType["Media Type"] {
    examples
    encoding
  }
  class Schema {
    type
    properties
    required
  }

  OpenAPI --> "1" Info : info
  OpenAPI --> "0..*" PathItem : paths
  PathItem --> "0..*" Operation : get, post, ...
  Operation --> "0..*" Parameter : parameters
  Operation --> "0..1" RequestBody : requestBody
  Operation --> "0..*" Response : responses
  RequestBody --> "0..*" MediaType : content
  Response --> "0..*" MediaType : content
  MediaType --> "0..1" Schema : schema
```

Parameters have a schema too, but that link isn't drawn. The diagram leaves out webhooks, callbacks, links and security schemes. It also omits `components`, which holds shared definitions that other parts of the document refer to with `$ref`.
