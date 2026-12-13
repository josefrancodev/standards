# ActivityPub

A protocol that lets separate social networks work together, so that people on one server can follow and reply to people on another. Its messages are written in ActivityStreams 2.0, a JSON format for describing social activity.

- **Documentation:** [ActivityPub](https://www.w3.org/TR/activitypub/), with ActivityStreams 2.0 [Core](https://www.w3.org/TR/activitystreams-core/) and [Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/)
- **Publisher:** [W3C](https://www.w3.org/)
- **Version:** ActivityPub, 23 January 2018, and ActivityStreams 2.0, 23 May 2017
- **License:** [W3C document licence](https://www.w3.org/copyright/document-license/), developed under the [W3C royalty-free patent policy](https://www.w3.org/policies/patent-policy/), with [no patents disclosed](https://www.w3.org/groups/wg/social/ipr/)

## Purpose

On many social networks, you can only reach people who have an account with the same company. ActivityPub works more like email: each person has an account on a server of their choice, and the servers pass messages to one another.

## When to use it

Use it to build a social application that should connect with others, or to let people follow your site from their existing accounts. The specification has two parts, one between servers and one between an app and its server, and you can implement either or both.

It doesn't settle everything. For example, it sets no standard way for servers to prove who they are. Read the documentation of the software you want to connect with, and test against it. If you only need to publish updates for people to read, [RSS](../../syndication/rss/README.md) is simpler.

## Context

[Mastodon](https://docs.joinmastodon.org/) uses it to connect its servers with one another and with other software that supports the protocol. The sites connected in this way are known as the fediverse.

ActivityStreams can be extended through [JSON-LD](https://www.w3.org/TR/json-ld/), but ordinary messages can be read as plain JSON. Mastodon also uses [WebFinger](https://docs.joinmastodon.org/spec/webfinger/) to find an account from an address such as `user@domain`.

## Data model

The data model comes from ActivityStreams 2.0, and ActivityPub adds the inbox and outbox. Almost everything is an `Object`, such as a note or an image. An `Activity` is something that is done, such as `Create`, `Like` or `Follow`. "Actor" is ActivityPub's term for whoever does it: in ActivityStreams this is a `Person`, `Group`, `Organization`, `Service` or `Application`.

```mermaid
classDiagram
  class Object {
    id
    type
    name
    content
    published
    to
  }
  class Activity {
    actor
    object
    target
    result
  }
  class Actor {
    preferredUsername
    inbox
    outbox
    followers
    following
  }
  class Collection {
    totalItems
    items
    first
  }
  class OrderedCollection {
    orderedItems
  }

  Object <|-- Activity
  Object <|-- Actor
  Object <|-- Collection
  Collection <|-- OrderedCollection
  Activity --> Actor : actor
  Actor --> "1" OrderedCollection : inbox
  Actor --> "1" OrderedCollection : outbox
```

Messages sent by an actor appear in its `outbox`, and those it receives in its `inbox`. Most properties can be repeated, so only the inbox and outbox have cardinalities. The diagram doesn't draw the link from an activity to its `object`, or from an actor to its `followers` and `following` collections. It also leaves out the specific types of object and activity, and the paging of long collections.
