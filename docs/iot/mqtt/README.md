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

MQTT defines the packets that travel between a client and a server. Behind those packets is a small set of concepts. A client has a session on the server, the session holds its subscriptions, and each subscription picks out the messages that the client wants to receive. Publishers and subscribers never connect to each other.

```mermaid
classDiagram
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

  Client --> "1" Session : has
  Client --> "0..*" ApplicationMessage : publishes
  Session "1" --> "0..*" Subscription : contains
  Session --> "0..1" WillMessage : may store
  Subscription --> "0..*" ApplicationMessage : matches
  WillMessage --|> ApplicationMessage : is a kind of
```

The concepts and fields have the standard's own names. The relation labels are descriptions, and the cardinalities are read from its text. The server is left out because it takes part in everything: it accepts the messages and keeps the sessions.

### Clients, the server and sessions

A client is any program or device that connects, such as a sensor, a phone app or a database writer. The same client can publish and subscribe. The server, often called a broker, stands in the middle. Each client connects with a `Client Identifier` that is unique on that server. If a second connection arrives with an identifier already in use, the server closes the first one.

A session is what the server remembers about a client: its subscriptions, and the messages that still have to reach it. It is separate from the network connection because connections drop. The `Session Expiry Interval` is the number of seconds that the session survives after a disconnection. At `0` it ends with the connection. At `3600`, a device that loses its signal for ten minutes finds its subscriptions still there, along with the QoS 1 and QoS 2 messages that arrived in the meantime. A client that wants to begin afresh sets a flag called `Clean Start` when it connects.

`Keep Alive` is a promise to send something at least every so many seconds, even if it is only a ping. When the server hears nothing for one and a half times that period, it treats the connection as lost.

### Topics and subscriptions

Every message has a `Topic Name`, a piece of text such as `farm/greenhouse-7/temperature`. The slashes divide it into levels. Topics don't need to be created first: a client just publishes to one.

A subscription has a `Topic Filter`, which can be an exact topic or a pattern:

- `+` stands for one whole level, so `farm/+/temperature` matches the temperature of every greenhouse
- `#` stands for any number of levels and must come last, so `farm/greenhouse-7/#` matches everything from that greenhouse

Wildcards only work in filters, so a message always goes to one exact topic. A filter that begins with a wildcard skips topics that start with `$`, which servers may keep for their own purposes.

With `No Local`, a client doesn't receive the messages that it published itself.

### Messages and retained messages

An application message is the data being sent. The `Payload` can be any bytes, and the optional `Content Type` is a hint about their format. MQTT passes both on without checking them.

Normally, the server forgets a message once it has been delivered to the current subscribers. A client that subscribes a minute later would have to wait for the next one. With `RETAIN` set, the server keeps the last retained message for each topic, and sends it to new subscribers straight away. This suits a state, such as "the door is open". It is a single value per topic, so it can't be used as a history. Publishing a retained message with an empty payload deletes the stored one. A subscriber can use `Retain Handling` to say that it doesn't want these stored messages.

### Delivery guarantees

`QoS` (Quality of Service) says how hard each side tries to deliver a message:

- `0`, at most once: the message is sent and nobody confirms it, so it can be lost
- `1`, at least once: the receiver confirms it with a `PUBACK` packet, and the message can arrive twice
- `2`, exactly once: an exchange of four packets prevents both loss and duplicates

A temperature sent every few seconds can use `0`, since the next reading replaces a lost one. A command to open a valve by 10% more needs `2`, because it must not run twice.

The guarantee covers one hop at a time, from publisher to server or from server to subscriber. Each subscription has a `Maximum QoS`, and the server delivers with the lower of that and the message's own level. A message published with QoS 2 can therefore reach one subscriber with QoS 2 and another with QoS 0.

### The will message

A device that loses power can't announce that it has gone. To cover this, a client can leave a will message with the server when it connects. If the connection ends without a normal `DISCONNECT`, the server publishes the will on the client's behalf. The `Will Delay Interval` makes it wait, though never beyond the end of the session. If the client reconnects to its session in time, the will isn't sent, so a short interruption doesn't raise a false alarm.

## Message flow

Everything in MQTT happens between a client and the server, and most packets expect an answer. Here, a greenhouse controller reports its status and a temperature, and a dashboard follows them.

```mermaid
sequenceDiagram
  participant G as greenhouse-7
  participant S as Server
  participant D as dashboard
  G->>S: CONNECT (with a will message)
  S-->>G: CONNACK
  G->>S: PUBLISH status "online" (QoS 1, retained)
  S-->>G: PUBACK
  Note over S,D: dashboard connects in the same way
  D->>S: SUBSCRIBE farm/greenhouse-7/#35;
  S-->>D: SUBACK
  S->>D: PUBLISH status "online" (QoS 1)
  D-->>S: PUBACK
  G->>S: PUBLISH temperature (QoS 0)
  S->>D: PUBLISH temperature (QoS 0)
  Note over G: loses power
  S->>D: PUBLISH status "offline" (the will)
  D-->>S: PUBACK
```

`CONNECT` must be the first packet on a connection, and can only be sent once. The server answers with `CONNACK`, which says whether it accepts the client. After that, the two sides don't take turns. A client can publish and subscribe at any time, and the server can send it messages at any time.

The controller and the dashboard never see each other's answers. The `PUBACK` that the controller gets only means that the server has taken over the message.

### Exactly once

With QoS 1, the sender can't tell whether the message or its `PUBACK` was lost, so sending again may create a duplicate. QoS 2 solves this in two rounds:

```mermaid
sequenceDiagram
  participant A as Sender
  participant B as Receiver
  A->>B: PUBLISH (QoS 2, Packet Identifier 7)
  Note over B: remembers 7
  B-->>A: PUBREC 7
  A->>B: PUBREL 7
  Note over B: forgets 7
  B-->>A: PUBCOMP 7
```

In the first round, the receiver takes the message and remembers its `Packet Identifier`. If the same packet arrives again, the receiver confirms it but doesn't pass it on twice. In the second round, the sender promises not to send that message again, so the receiver can forget the number. The sender can then use it for another message.

### After a lost connection

Nobody resends a packet just because an answer is slow. It only happens when the client reconnects and its session still exists. Both sides then send again any `PUBLISH` (QoS 1 or 2) or `PUBREL` that wasn't confirmed, with the original identifiers. If the session has ended, unfinished messages may be lost, whatever their QoS.

### Example

This is the same exchange with the main fields of each packet. MQTT is a binary protocol, so the plain-text notation is our own.

```text
greenhouse-7 -> server   CONNECT    Client Identifier=greenhouse-7  Clean Start=1  Keep Alive=60
                                    Will Topic=farm/greenhouse-7/status  Will Payload=offline  Will QoS=1  Will Retain=1
greenhouse-7 <- server   CONNACK    Reason Code=0x00 (Success)
greenhouse-7 -> server   PUBLISH    Topic Name=farm/greenhouse-7/status  QoS=1  RETAIN=1  Packet Identifier=1  Payload=online
greenhouse-7 <- server   PUBACK     Packet Identifier=1

dashboard    -> server   CONNECT    Client Identifier=dashboard  Clean Start=1  Keep Alive=60
dashboard    <- server   CONNACK    Reason Code=0x00 (Success)
dashboard    -> server   SUBSCRIBE  Packet Identifier=1  Topic Filter=farm/greenhouse-7/#  Maximum QoS=1
dashboard    <- server   SUBACK     Packet Identifier=1  Reason Code=0x01 (Granted QoS 1)
dashboard    <- server   PUBLISH    Topic Name=farm/greenhouse-7/status  QoS=1  RETAIN=1  Packet Identifier=1  Payload=online
dashboard    -> server   PUBACK     Packet Identifier=1

greenhouse-7 -> server   PUBLISH    Topic Name=farm/greenhouse-7/temperature  QoS=0  RETAIN=0  Payload=21.5
dashboard    <- server   PUBLISH    Topic Name=farm/greenhouse-7/temperature  QoS=0  RETAIN=0  Payload=21.5

             (greenhouse-7 loses power and its connection ends)
dashboard    <- server   PUBLISH    Topic Name=farm/greenhouse-7/status  QoS=1  RETAIN=0  Packet Identifier=2  Payload=offline
dashboard    -> server   PUBACK     Packet Identifier=2
```

The greenhouse controller leaves its will as it connects, then publishes `online` as a retained message. The dashboard connects later and still learns the status at once. `RETAIN=1` tells it that this is a stored message. The temperature uses QoS 0, so it has no `Packet Identifier` and no `PUBACK`. When the controller loses power, it can't close the connection, so the server may only notice when the 60 seconds of `Keep Alive` have passed one and a half times. It then publishes the will. This copy reaches the dashboard with `RETAIN=0` because it is new, while the server also stores it for anyone who subscribes later.

### What is left out

The flow uses 9 of the 15 [packet types](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901022). The specification also describes:

- **[Shared subscriptions](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901250):** several sessions divide the matching messages between them, to share the work.
- **[Properties](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901027):** optional extras on packets, such as an expiry time for a message or your own name and value pairs.
- **[Request and response](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901252):** a message can name the topic on which it expects an answer.
- **[Flow control](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901251):** a limit on how many unconfirmed messages can be under way.
- **[Enhanced authentication](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901256) and [security](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html#_Toc3901261):** ways to log in beyond a user name and password, and advice on protecting the traffic.
