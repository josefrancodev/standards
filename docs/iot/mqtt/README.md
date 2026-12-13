# MQTT

A lightweight messaging protocol for connecting devices and applications. Senders publish messages to named topics, and a server passes each message on to everyone who has subscribed to that topic.

- **Documentation:** [MQTT 5.0 specification](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html), with an [introduction at mqtt.org](https://mqtt.org/)
- **Publisher:** [OASIS](https://www.oasis-open.org/)
- **Version:** 5.0, 7 March 2019
- **License:** [OASIS terms](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html): free to copy, but not to modify. Under the [Non-Assertion Mode of the IPR policy](https://www.oasis-open.org/policies-guidelines/ipr/), the members who developed it promise not to enforce their essential patents against implementers

## Purpose

Small devices often have little memory and an unreliable connection, and they can't keep track of every system that wants their data. With MQTT, a device only needs to know the server and the name of a topic. The server handles the delivery to everyone else.

## When to use it

Use it to collect readings from many devices, to send commands to them, or to share events between applications that shouldn't depend on each other. The sender can choose how hard MQTT tries to deliver each message: at most once, at least once or exactly once.

MQTT doesn't say what a message contains. The content can be in any format, so the sender and receiver need to agree on one separately.

## Context

According to [mqtt.org](https://mqtt.org/), it is used in industries such as automotive, manufacturing, telecommunications, and oil and gas. The older version 3.1.1 is also an [ISO and OASIS standard](https://mqtt.org/mqtt-specification/), so check which version your devices and server support.

[AsyncAPI](../../software/asyncapi/README.md) can describe the topics and messages of an application that uses MQTT.

## Data model

MQTT defines the packets that travel over a connection. The boxes below are the concepts behind those packets, and their fields come from the packets that clients send. A client connects to the server, which keeps a session for it. The session holds the client's subscriptions, and each one has a topic filter, which can use wildcards to match several topics.

```mermaid
classDiagram
  direction LR
  class Client {
    Client Identifier
    User Name
    Password
    Keep Alive
  }
  class Session {
    Session Expiry Interval
  }
  class Subscription {
    Topic Filter
    Maximum QoS
    No Local
    Retain Handling
  }
  class ApplicationMessage["Application Message"] {
    Topic Name
    QoS
    RETAIN
    Payload
    Content Type
  }
  class WillMessage["Will Message"] {
    Will Topic
    Will Payload
    Will Delay Interval
  }

  Client --> Session : has
  Session "1" --> "0..*" Subscription : contains
  Session --> WillMessage : may store
  Subscription --> ApplicationMessage : matches
  WillMessage --|> ApplicationMessage : is a kind of
```

The will message is one that the server publishes on the client's behalf if the connection ends unexpectedly. `RETAIN` asks the server to keep a message for future subscribers.

The relation labels are descriptions, not names from the standard. The diagram leaves out the server itself, the packets that confirm delivery, and shared subscriptions, which let several sessions divide the messages between them.
