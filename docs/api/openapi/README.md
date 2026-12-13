# OpenAPI

A standard way to describe an HTTP API in a JSON or YAML document: its endpoints, what they accept and what they return. It was originally based on the Swagger Specification.

- **Documentation:** [OpenAPI Specification](https://spec.openapis.org/oas/latest.html), with a [learning guide](https://learn.openapis.org/)
- **Publisher:** [OpenAPI Initiative](https://www.openapis.org/about), under the Linux Foundation
- **Version:** 3.2.1, 10 September 2026
- **License:** [Apache 2.0](https://github.com/OAI/OpenAPI-Specification/blob/main/LICENSE)

## Purpose

Without a shared description, anyone who uses an API has to rely on hand-written documentation or read the code. An OpenAPI document gives people and tools the same precise definition, so documentation, client code and tests can all come from one source.

## When to use it

Use it for [HTTP](../../web/http/README.md) APIs, whether you design the description first or generate it from existing code.

It describes requests and their responses. For APIs built on events or message queues, use [AsyncAPI](../asyncapi/README.md). It also has no place in GraphQL or gRPC, which define their own schema languages.

## Context

API teams, gateways, documentation sites and code generators all use it. The initiative keeps a [list of tools](https://tools.openapis.org/), and not all of them support the newest version, so check before you upgrade.

Data is described with [JSON Schema](../../meta/json-schema/README.md). Since version 3.1, OpenAPI's schemas extend Draft 2020-12, while 3.0 uses its own variation of an older draft.

## Data model

An API is a set of actions that other programs can ask a server to do. OpenAPI arranges them by address. An API has paths, such as `/books/{bookId}`, and each path has an operation for every HTTP method it supports. An operation says what to send and what can come back.

```mermaid
classDiagram
  class OpenAPI {
    openapi
    servers
    security
    components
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
    parameters
  }
  class Operation {
    operationId
    summary
    tags
    security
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
    summary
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

The boxes are what the specification calls objects, and the labels are the fields that connect them. Parameters normally have a schema too, but that link isn't drawn.

### The API and its address

`info` holds the name of the API and a `version`. This is the version of the description itself, such as `1.4.0`. The `openapi` field is different, as it gives the version of the specification that the document follows.

`servers` lists the base URLs where the API runs, for example one for testing and one for real use. A client builds a full address by adding the path to the end of the server's URL. With the server `https://api.example.org/v1` and the path `/books`, the address is `https://api.example.org/v1/books`.

### Paths and operations

A path usually names a thing, and the HTTP method says what to do with it. On `/books`, `get` might list the books and `post` might add one. Each of these pairs is an operation, described separately because it has its own inputs and results.

Curly braces mark the part of a path that changes. `/books/{bookId}` covers every book, so the document needs one entry instead of thousands. If `/books/new` is also described, the exact path is matched first.

An `operationId` is a unique name for the operation, such as `placeHold`. A code generator can use it as the name of a function. `tags` group operations, for example into sections of the documentation.

### What the client sends

Small inputs are parameters. The `in` field says where each one goes:

- `path`: in the address itself, to say which thing is meant. These are always required.
- `query`: after the `?`, often for filters and page numbers.
- `querystring`: the whole text after the `?`, described as one value.
- `header`: in a request header.
- `cookie`: in a cookie.

A parameter is identified by its name and location together, so an `id` in the path and an `id` in the query are two parameters. Parameters shared by all the operations on a path can be listed once, on the Path Item.

Larger inputs go in the request body, such as the details of a new book. Bodies suit methods like `post` and `put`. For `get` and `delete`, HTTP gives a body no clear meaning, so the specification advises against one.

### What comes back

Responses are listed by HTTP status code. Codes that start with 2 mean success, those that start with 4 mean a problem with the request, and those that start with 5 mean that the server failed. A key can also be a range, such as `4XX`, or `default` for every code that isn't listed. A good description includes the errors that a client should expect.

A request or response can offer its content in several formats. `content` is therefore a map from media types, such as `application/json` or `text/csv`, to a Media Type with its own schema and examples.

### The shape of the data

A Schema describes a value: its type, the properties of an object and the limits on each one. It is written in [JSON Schema](../../meta/json-schema/README.md), with a few additions.

The word `required` can be confusing, because it is used in two ways. On a parameter or request body it is `true` or `false`. In a schema it is a list of the properties that must be present.

A book may appear in ten operations. Its schema can be written once under `components`, and each operation then points to it with `$ref`. `components` can also hold shared parameters, responses and other objects. Nothing in it is part of the API until something refers to it.

### Who may call it

A security scheme describes how callers identify themselves. Its `type` is `apiKey`, `http` (which includes passwords and bearer tokens), `mutualTLS`, `oauth2` (for [OAuth 2.0](../../identity/oauth-2/README.md)) or `openIdConnect` (for [OpenID Connect](../../identity/openid-connect/README.md)). Schemes are defined in `components` and then named in a `security` list, for the whole API or for one operation. An operation's own list replaces the general one.

In this list, entries are alternatives, so a caller only has to satisfy one. If a single entry names two schemes, both are needed.

### Example

This is a complete description of an API for a fictional library, with one operation:

```yaml
openapi: 3.2.1
info:
  title: Town library API
  version: 1.4.0
servers:
  - url: https://api.example.org/v1
paths:
  /books/{bookId}/holds:
    post:
      operationId: placeHold
      parameters:
        - { name: bookId, in: path, required: true, schema: { type: string } }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/Hold' }
      responses:
        '201': { description: The hold was placed }
        '404': { description: The library has no such book }
components:
  schemas:
    Hold:
      type: object
      properties:
        cardNumber: { type: string }
        pickupBranch: { type: string }
      required: [cardNumber]
```

A hold asks the library to keep a book for a reader. To place one on book `b42`, a client sends a `POST` request to `https://api.example.org/v1/books/b42/holds`. The body is JSON, and must include a `cardNumber`. The `pickupBranch` is optional. The server answers with 201 if it worked and 404 if it doesn't know the book. Neither response describes a body here.

### What is left out

The [specification](https://spec.openapis.org/oas/latest.html) also covers:

- **Calls in the other direction:** [callbacks](https://spec.openapis.org/oas/latest.html#callback-object) describe requests that the API makes to the client after an operation. `webhooks` are similar, but aren't tied to an earlier request.
- **Links:** a [Link](https://spec.openapis.org/oas/latest.html#link-object) says how a value in one response can be used in another operation.
- **How values are written:** [`style`](https://spec.openapis.org/oas/latest.html#style-values) sets how lists and objects appear in parameters, and an [Encoding](https://spec.openapis.org/oas/latest.html#encoding-object) covers the parts of forms and file uploads.
- **Streams:** a Media Type can describe each item in a [sequence](https://spec.openapis.org/oas/latest.html#sequential-media-types) that arrives over time.
- **Variants:** a [discriminator](https://spec.openapis.org/oas/latest.html#discriminator-object) names the property that shows which of several schemas applies.
- **Extensions:** [extra fields](https://spec.openapis.org/oas/latest.html#specification-extensions) that start with `x-` hold information the standard doesn't define.
