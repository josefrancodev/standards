# ActivityPub

A protocol that lets separate social networks work together, so that people on one server can follow and reply to people on another. Its messages are written in ActivityStreams 2.0, a JSON format for describing social activity.

- **Documentation:** [ActivityPub](https://www.w3.org/TR/activitypub/), with ActivityStreams 2.0 [Core](https://www.w3.org/TR/activitystreams-core/) and [Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/)
- **Publisher:** [W3C](https://www.w3.org/)
- **Version:** ActivityPub, 23 January 2018, and ActivityStreams 2.0, 23 May 2017
- **License:** [W3C document licence](https://www.w3.org/copyright/document-license/), developed under the [W3C royalty-free patent policy](https://www.w3.org/policies/patent-policy/), with [no patents disclosed](https://www.w3.org/groups/wg/social/ipr/)

## Purpose

On many social networks, you can only reach people who have an account with the same company. ActivityPub works more like [email](../../messaging/email/README.md): each person has an account on a server of their choice, and the servers pass messages to one another.

## When to use it

Use it to build a social application that should connect with others, or to let people follow your site from their existing accounts. The specification has two parts, one between servers and one between an app and its server, and you can implement either or both.

It doesn't settle everything. For example, it sets no standard way for servers to prove who they are. Read the documentation of the software you want to connect with, and test against it. If you only need to publish updates for people to read, [RSS](../../syndication/rss/README.md) is simpler.

## Context

[Mastodon](https://docs.joinmastodon.org/) uses it to connect its servers with one another and with other software that supports the protocol. The sites connected in this way are known as the fediverse.

ActivityStreams can be extended through [JSON-LD](https://www.w3.org/TR/json-ld/), but ordinary messages can be read as plain JSON. Mastodon also uses [WebFinger](https://docs.joinmastodon.org/spec/webfinger/) to find an account from an address such as `user@domain`.

## Data model

When you reply to a post, somebody did something to a thing, and other people should hear about it. ActivityPub separates those parts. The person is an actor, the reply is an object, and the act of creating it is an activity. Activities are what travels between servers. The formats come from ActivityStreams 2.0, and ActivityPub adds the inbox, the outbox and the rules for delivery.

```mermaid
classDiagram
  class Actor {
    id
    type
    name
    preferredUsername
  }
  class Activity {
    id
    type
    actor
    object
    to
    cc
  }
  class OrderedCollection {
    totalItems
    orderedItems
  }
  class Collection {
    totalItems
    items
  }
  class Object {
    id
    type
    attributedTo
    inReplyTo
    content
    published
  }

  Actor <-- Activity : actor
  Actor --> "1" OrderedCollection : inbox
  Actor --> "1" OrderedCollection : outbox
  Actor --> "0..1" Collection : followers
  Actor --> "0..1" Collection : following
  Activity --> Object : object
  OrderedCollection --> "*" Activity : orderedItems
```

The specifications treat almost everything as a kind of `Object`. Actors, activities and collections are objects too, so they also have an `id`, a `type`, a `name` and so on. The diagram draws them apart because they play different parts, and "Actor" stands for several types. The followers and following lists can also be an `OrderedCollection`.

### Actors

An actor is an account that can do things. It is usually one of five types: `Person`, `Group`, `Organization`, `Service` or `Application`. An account shared by several people is an actor, and so is an automated one.

The `id` is a web address. Another server can fetch it to get the actor's profile as JSON, which says where to send messages. `preferredUsername` is a short name for display, and isn't guaranteed to be unique.

### Objects and activities

An object is the content: a `Note` for a short post, or an `Article`, `Image`, `Video` or `Event`. `attributedTo` names its author, and `inReplyTo` points to the post that it answers, which is how conversations are linked.

An activity says what someone did. Its `actor` did it, and its `object` is the thing it was done to. These are the common types:

- `Create`, `Update` and `Delete` publish, change and remove an object.
- `Follow` asks to receive another actor's activities. `Accept` and `Reject` answer it.
- `Like` shows approval, and `Announce` shares something with your own followers, often called a repost or boost.
- `Block` stops another actor from interacting with your posts.
- `Undo` takes back an earlier activity, such as a `Like` or a `Follow`.

The object of an activity can be another activity. To accept a follower, a server sends an `Accept` whose object is the `Follow`. The relationship only counts as made after that, so an account can review each request first.

A `Delete` is a request. Other servers that hold a copy should remove it, but nothing in the protocol can force them to. A deleted object can leave a `Tombstone`, which marks the place where it was.

### Inboxes, outboxes and other collections

Every actor has two lists. The `outbox` holds the activities the actor has published, and the `inbox` holds those received from others. Both must be an `OrderedCollection`, with the newest items first.

Every actor should also have `followers` and `following`, which are lists of actors. An optional `liked` list holds the things that the actor liked. This is easy to confuse with `likes`, which belongs to an object and lists the `Like` activities it has received.

Long collections are split into pages, so a program may have to follow links to read them all.

### Addressing and delivery

Activities are addressed much like email. `to` and `cc` name the recipients, and `bto` and `bcc` do the same privately, so the server removes them before sending. A recipient can be an actor or a collection, such as the author's followers.

There is also a special address for everyone, `https://www.w3.org/ns/activitystreams#Public`. It makes a post public, but nothing is delivered to it. People receive the post because they are addressed in some other way, usually as followers.

To deliver an activity, the sender's server works out the list of actors, looks up the `inbox` of each one and sends the activity there with an [HTTP](../../web/http/README.md) `POST`. If a server hosts many followers, it can offer a `sharedInbox`, and then one copy is enough for all of them.

### Example

In this complete activity, a fictional user called Nour replies to a post by Teo, who is on another server:

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "id": "https://social.example/activities/871",
  "type": "Create",
  "actor": "https://social.example/users/nour",
  "to": ["https://www.w3.org/ns/activitystreams#Public"],
  "cc": [
    "https://social.example/users/nour/followers",
    "https://garden.example/users/teo"
  ],
  "object": {
    "id": "https://social.example/notes/871",
    "type": "Note",
    "attributedTo": "https://social.example/users/nour",
    "inReplyTo": "https://garden.example/notes/305",
    "content": "<p>Mine only flowered in their second year.</p>",
    "published": "2026-12-12T18:04:00Z",
    "to": ["https://www.w3.org/ns/activitystreams#Public"],
    "cc": [
      "https://social.example/users/nour/followers",
      "https://garden.example/users/teo"
    ]
  }
}
```

The outer part is the `Create` activity, and the `Note` inside it is the reply. `inReplyTo` links it to Teo's post. The reply is public, and `cc` sends it to Nour's followers and to Teo. Nour's server, `social.example`, delivers it to the inboxes of the followers and to Teo's inbox on `garden.example`. The addresses are repeated in the note, so that it keeps its audience when it is read on its own.

### What is left out

The diagram shows only a few of the properties, and doesn't draw the links between objects, such as replies. For more, see:

- **[Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/):** all the types of [activity](https://www.w3.org/TR/activitystreams-vocabulary/#activity-types) and [object](https://www.w3.org/TR/activitystreams-vocabulary/#object-types), including polls, places and invitations.
- **[Links and mentions](https://www.w3.org/TR/activitystreams-core/#link):** a property can hold a whole object, its address or a `Link` with extra details.
- **[Paging](https://www.w3.org/TR/activitystreams-core/#paging):** how long collections are divided.
- **[Client to server](https://www.w3.org/TR/activitypub/#client-to-server-interactions):** how an app posts to its user's `outbox`.
- **[Server to server](https://www.w3.org/TR/activitypub/#server-to-server-interactions):** what a server should do when it receives the types of activity that aren't in the message flow below.
- **[Security](https://www.w3.org/TR/activitypub/#security-considerations):** signing in, checking who sent a message and dealing with spam.

## Message flow

Two servers take part here, one for each person. Nour, on `social.example`, follows Teo, on `garden.example`. Teo then writes a post, and Nour replies to it.

```mermaid
sequenceDiagram
  participant N as social.example (Nour)
  participant T as garden.example (Teo)
  N->>T: GET Teo's actor
  T-->>N: Person, with the inbox address
  N->>T: POST Follow to Teo's inbox
  alt Teo agrees
    T->>N: POST Accept to Nour's inbox
    Note over N,T: Nour is now in Teo's followers
    T->>N: POST Create (Teo's post)
    N->>T: POST Create (Nour's reply)
  else Teo refuses
    T->>N: POST Reject to Nour's inbox
  end
```

Every arrow with a `POST` is a separate HTTP request. The answer to a `Follow` comes later, as a new activity sent to Nour's inbox, and not in the HTTP response. This gives Teo time to decide, so it can arrive seconds or days later.

### Following

Each server keeps its own lists. When Teo's server accepts, it adds Nour to Teo's `followers`. When the `Accept` arrives, Nour's server adds Teo to Nour's `following`. A server can also accept every request automatically.

Teo's server doesn't have to send a `Reject`, for example to protect Teo's privacy. Nour's server may therefore wait for an answer that never comes, and shouldn't show the request as accepted in the meantime.

### Delivering a post

Teo's server finds the inbox of each follower and posts the activity there. It should do this in the background, and try again if a server can't be reached for a while. The same activity can arrive twice, for example because Nour is both a follower and named in the post. The receiving server recognises the copy by its `id` and drops it.

The flow leaves out how each server checks who sent a request, which the standard doesn't settle. It also leaves out [forwarding](https://www.w3.org/TR/activitypub/#inbox-forwarding), with which Teo's server can pass Nour's reply on to Teo's other followers. The full rules are under [server to server](https://www.w3.org/TR/activitypub/#server-to-server-interactions).
