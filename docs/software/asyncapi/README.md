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

With a web API, a client asks and a server answers. In an event-driven system, an application sends a message to a named place and carries on. Any number of other applications may be listening there, and the sender may not know which. An AsyncAPI document describes one application in such a system: where it connects, which channels it uses and whether it sends or receives on them.

```mermaid
classDiagram
  class AsyncAPI {
    asyncapi
    id
    info
    defaultContentType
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
    title
    description
  }
  class Parameter {
    description
    enum
    default
  }
  class Message {
    name
    headers
    contentType
    correlationId
  }
  class Schema {
    type
    properties
    required
  }

  AsyncAPI --> "0..*" Operation : operations
  AsyncAPI --> "0..*" Server : servers
  AsyncAPI --> "0..*" Channel : channels
  Operation --> "0..1" OperationReply : reply
  Operation --> "1" Channel : channel
  Channel --> "0..*" Parameter : parameters
  Channel --> "0..*" Message : messages
  Message --> "0..1" Schema : payload
```

The boxes are what the specification calls objects, and the labels are the fields that connect them. A reply can also point to a channel, but that link isn't drawn.

### Servers

A server is what the application connects to. It is often a message broker, a program that takes in messages and passes them on to whoever wants them. It can also be a service that clients connect to directly, for example over WebSockets.

`host` is its address and `protocol` is the language it speaks, such as `mqtt`, `kafka` or `amqp`. A document can list several servers, such as one for testing and one for real use. A channel is available on all of them unless it names specific ones.

### Channels

A channel is a named place where messages of certain kinds flow. Protocols have their own words for it, such as "topic" in Kafka and MQTT. AsyncAPI uses one word for all of them.

The channel has an identifier within the document, such as `temperature`, and an `address`, which is the name used on the server. The address can contain parameters in curly braces. One description of `greenhouses/{greenhouseId}/temperature` then covers every greenhouse. An address can also be unknown, for example when it is created while the system runs.

Several applications can share a channel, and each has its own document. The channel lists every message that any application may send there, even if this one only uses some of them.

### Operations

An operation is something that the application does on a channel. Its `action` has two values:

- `send`: the application puts messages on the channel.
- `receive`: the application gets messages from the channel.

The point of view is always that of the application described. If a sensor sends readings and a monitor receives them, their documents have opposite actions on the same channel. This is a common source of mistakes with older documents. Version 2 used `publish` and `subscribe`, which said what other applications could do, so their meaning was the reverse of what many people expected.

Operations are separate from channels, so an application can do both on one channel. An operation can handle all the channel's messages or list only some of them.

### Messages

A message is one piece of information sent through a channel. It can be a fact ("the temperature was 31 degrees"), a command ("open the vents"), a question or an answer.

Its data is the `payload`, described by a schema. The default schema language is based on [JSON Schema](../../meta/json-schema/README.md), but a message can use another one, such as Avro, by naming it in `schemaFormat`. `contentType` is a separate matter. It says how the data is written when it is sent, for example as `application/json`.

`headers` describe extra details that the application sends alongside the payload. Headers that belong to the protocol itself don't go here. `correlationId` says where in the message to find an identifier that connects related messages, such as an answer and its question.

### Requests and replies

Some messages do need an answer. An operation can then have a `reply`, which names the channel where the answer travels and the messages it can contain. If each requester wants its answers in its own place, that address is only known when the request arrives. The `address` of the reply says where to find it in the request, for example in a header called `replyTo`.

For an operation that sends, the reply is the answer that the application waits for. For one that receives, it is the answer that the application gives.

### Example

This is a complete description of a fictional application that watches the temperature in greenhouses:

```yaml
asyncapi: 3.1.0
info:
  title: Greenhouse monitor
  version: 1.0.0
defaultContentType: application/json
servers:
  farm:
    host: broker.example.org:1883
    protocol: mqtt
channels:
  temperature:
    address: greenhouses/{greenhouseId}/temperature
    parameters:
      greenhouseId: { description: The greenhouse where the sensor is }
    messages:
      reading:
        payload:
          type: object
          properties:
            celsius: { type: number }
            measuredAt: { type: string, format: date-time }
          required: [celsius, measuredAt]
operations:
  checkTemperature:
    action: receive
    channel: { $ref: '#/channels/temperature' }
```

The monitor connects to an MQTT broker and receives readings. A sensor in greenhouse `north` would send to the address `greenhouses/north/temperature`, with a payload such as `{"celsius": 31.5, "measuredAt": "2027-06-03T14:20:00Z"}`. The document says nothing about the sensors, because it only describes the monitor. `checkTemperature` is the identifier of the operation, and it points to its channel with `$ref`.

### What is left out

The [specification](https://www.asyncapi.com/docs/reference/specification/latest) also covers:

- **Protocol details:** [bindings](https://github.com/asyncapi/bindings) add settings that only exist in one protocol, such as a Kafka partition count. They can be attached to servers, channels, operations and messages.
- **Security:** a [Security Scheme](https://www.asyncapi.com/docs/reference/specification/latest#security-scheme-object) describes how to sign in to a server or get permission for an operation.
- **Reuse:** [`components`](https://www.asyncapi.com/docs/reference/specification/latest#components-object) holds shared definitions that other parts refer to. [Traits](https://www.asyncapi.com/docs/reference/specification/latest#operation-trait-object) are sets of common fields that can be added to many operations or messages.
- **Other schema languages:** the [Multi Format Schema](https://www.asyncapi.com/docs/reference/specification/latest#multi-format-schema-object) section lists the supported formats.
- **Finding values in a message:** [runtime expressions](https://www.asyncapi.com/docs/reference/specification/latest#runtime-expression) are the notation used for correlation identifiers and reply addresses.
