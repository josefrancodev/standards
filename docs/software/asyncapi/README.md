# AsyncAPI

A standard way to describe APIs that work by sending and receiving messages, in a JSON or YAML document. It does for event-driven systems what OpenAPI does for HTTP APIs.

- **Documentation:** [AsyncAPI Specification](https://www.asyncapi.com/docs/reference/specification/latest)
- **Publisher:** [AsyncAPI Initiative](https://www.asyncapi.com/)
- **Version:** 3.1.0, 31 January 2026
- **License:** [Apache 2.0](https://github.com/asyncapi/spec/blob/master/LICENSE)

## Purpose

In an event-driven system, services often don't know who reads their messages, so it is easy to lose track of what flows where. An AsyncAPI document records which channels exist, which messages they carry and what an application does with them.

## When to use it

Use it for applications that communicate through a message broker or a lasting connection, for example with Kafka, AMQP, MQTT or WebSockets. The core is the same for every protocol, and [bindings](https://github.com/asyncapi/bindings) add the protocol-specific settings.

For ordinary HTTP requests and responses, [OpenAPI](../openapi/README.md) is the better fit. A system that does both can use both.

## Context

Teams use it to document events, generate code and check messages, with a range of [tools](https://www.asyncapi.com/tools). Its structure grew out of OpenAPI, and the two share many ideas.

Message contents are described with [JSON Schema](../../meta/json-schema/README.md) by default. AsyncAPI extends the older Draft 7, while recent OpenAPI versions extend Draft 2020-12, so a schema may need changes before both can use it. Other formats, such as Avro, are also allowed. [CloudEvents](https://cloudevents.io/) is complementary: it standardises the details that wrap each event, such as its source and type.

## Data model

A document describes one application. A `Channel` is a place where messages flow, such as a topic or queue. An `Operation` says what the application does there: its `action` is either `send` or `receive`. An operation can also expect a reply.

```mermaid
classDiagram
  class AsyncAPI {
    asyncapi
    id
    defaultContentType
  }
  class Info {
    title
    version
    description
  }
  class Server {
    host
    protocol
    security
  }
  class Operation {
    action
    summary
    security
  }
  class OperationReply["Operation Reply"] {
    address
    channel
    messages
  }
  class Channel {
    address
    parameters
    description
  }
  class Message {
    name
    headers
    payload
    contentType
  }

  AsyncAPI --> "1" Info : info
  AsyncAPI --> "0..*" Server : servers
  AsyncAPI --> "0..*" Operation : operations
  AsyncAPI --> "0..*" Channel : channels
  Operation --> "1" Channel : channel
  Operation --> "0..1" OperationReply : reply
  Channel --> "0..*" Message : messages
```

An operation uses all of its channel's messages unless it lists specific ones. A channel can likewise be limited to certain servers, and a reply can name its own channel and messages. Those links are not drawn. The diagram also leaves out bindings, traits, tags, security schemes and `components`, which holds shared definitions.
