# HTTP

The protocol of the web. A client, such as a browser, sends a request, and a server sends back a response. It defines what requests and responses mean, for web pages and for any other kind of content.

- **Documentation:** [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/info/rfc9110), with [caching](https://www.rfc-editor.org/info/rfc9111) in a separate RFC
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** June 2022. It covers what all versions of HTTP share
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/): free to copy and distribute unmodified. They grant no patent rights, and the IETF lists no patent claims against RFC 9110 to 9114

## Purpose

A browser has to work with millions of servers that it knows nothing about. HTTP gives them all the same small set of requests and answers. Because the meaning is fixed, programs in between, such as caches, can help without understanding the content.

## When to use it

Use it for websites, for APIs and for fetching files. It is supported almost everywhere, so it is a safe default when two systems have to talk.

The client always speaks first. If a server has to send news at any moment, or small devices share data over a weak connection, look at WebSocket or [MQTT](../../iot/mqtt/README.md). HTTP also says nothing about what your addresses and data should look like. To describe those, use [OpenAPI](../../api/openapi/README.md).

## Context

Three versions are in use. [HTTP/1.1](https://www.rfc-editor.org/info/rfc9112) sends messages as text. [HTTP/2](https://www.rfc-editor.org/info/rfc9113) sends them in a compact binary form, with many at once on one connection. [HTTP/3](https://www.rfc-editor.org/info/rfc9114) does the same over QUIC, where one lost packet doesn't hold up everything else. A request means the same in all three, so most developers rarely need to think about the version.

`https` is HTTP over an encrypted connection. Many standards build on HTTP, including [OAuth 2.0](../../identity/oauth-2/README.md), [ActivityPub](../../social/activitypub/README.md) and [FHIR](../../health/fhir/README.md).

## Data model

HTTP deals with things that have an address. A client never touches the thing itself. It asks the server to do something with it, and the two exchange descriptions of its state.

```mermaid
classDiagram
  class Request {
    method
    target URI
    header fields
    content
  }
  class Response {
    status code
    header fields
    content
  }
  class Resource {
    URI
  }
  class Representation {
    Content-Type
    Content-Language
    Last-Modified
    ETag
    data
  }

  Request "1" --> "1" Resource : targets
  Request "1" --> "1..*" Response : is answered by
  Resource "1" --> "*" Representation : is shown as
  Response --> Representation : may carry
```

The boxes are the standard's own terms, and the relation labels are descriptions. A request can carry a representation too. Most requests get a single response, but the server may send progress messages before the final one.

### Resources and representations

A resource is anything with an address: a document, today's weather, a person's shopping basket. A representation is a copy of its state at one moment, in one format.

The two are easy to mix up, because a web page looks like a file. But one resource can have several representations, such as the same article in English and in French, or as a web page and as JSON. The client says what it prefers with `Accept` and `Accept-Language`, and the server chooses. `Content-Type` then says what was sent. This is called content negotiation.

### Methods

The method says what the client wants. These are the common ones:

- `GET` asks for a representation, and `HEAD` asks for the header fields only.
- `POST` hands over data for the resource to process in its own way, such as a form or a new comment.
- `PUT` replaces the state of the resource with what is sent, or creates it.
- `DELETE` removes it.

`POST` and `PUT` can both create something. With `PUT`, the client chooses the address. With `POST`, it sends the data to an existing address, and the server chooses where the new thing goes.

Two properties matter more than the list itself. A method is safe if it only reads, like `GET`. That is why a search engine can follow every link on a site without breaking anything, and why a link should never delete something. A method is idempotent if sending it twice has the same effect as sending it once. All the safe methods are, and so are `PUT` and `DELETE`, but not `POST`.

### Status codes

The response starts with a three-digit code. The first digit gives the class:

- `1xx`: the request was received and work continues
- `2xx`: it worked
- `3xx`: the client has to do something more, usually look elsewhere
- `4xx`: the problem is in the request
- `5xx`: the request looked fine, but the server failed

A client that doesn't know a code can treat it as the first one in its class, so an unknown `471` counts as `400`. New codes can be added without breaking old clients.

Two codes are often confused. `401` means that the server doesn't know who is asking, or doesn't accept the proof. `403` means that it understood the request and refuses it, and signing in again with the same account won't help.

### Header fields

Header fields are named values that go with a message. Some describe the content, such as `Content-Type`. Others change the request, such as `Accept`, or guide caches, such as `Cache-Control`. Names aren't case-sensitive, and a recipient ignores the ones it doesn't know, so new ones can be added over time.

### Example

A browser asks for the opening hours of a library, and gets a small page. This is how it looks in HTTP/1.1:

```http
GET /opening-hours HTTP/1.1
Host: library.example
Accept: text/html
Accept-Language: en

HTTP/1.1 200 OK
Date: Mon, 14 Dec 2026 09:00:00 GMT
Content-Type: text/html; charset=utf-8
Content-Language: en
Content-Length: 39
Cache-Control: max-age=3600
ETag: "winter-26"

<h1>Open Monday to Friday, 9 to 17</h1>
```

The resource is the library's opening hours, at `https://library.example/opening-hours`. The method is `GET`, so the request changes nothing. The representation that came back is in HTML and English, and another visitor could get it in Welsh from the same address. `Cache-Control` lets the browser reuse the page for an hour. `ETag` is a label for this exact version of it.

### What is left out

RFC 9110 also covers [signing in](https://www.rfc-editor.org/rfc/rfc9110#section-11), [asking for part of a file](https://www.rfc-editor.org/rfc/rfc9110#section-14) and [programs in between](https://www.rfc-editor.org/rfc/rfc9110#section-3.7), such as proxies. Some well-known parts of the web have their own RFCs, including [cookies](https://www.rfc-editor.org/info/rfc6265) and the [`PATCH` method](https://www.rfc-editor.org/info/rfc5789), which changes part of a resource.

IANA keeps the full lists of [methods](https://www.iana.org/assignments/http-methods/), [status codes](https://www.iana.org/assignments/http-status-codes/) and [field names](https://www.iana.org/assignments/http-fields/).

## Message flow

Every exchange is one request and its response. The server doesn't have to remember earlier requests, so each one must make sense on its own. The flow gets more interesting when the client already has a copy of something. Here, a visitor opens the page from the [example](#example) several times:

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as library.example
  B->>S: GET /opening-hours
  S-->>B: 200 OK, ETag "winter-26", max-age=3600
  Note over B: within the hour, reuses its copy
  Note over B: later, the copy may be out of date
  B->>S: GET /opening-hours, If-None-Match "winter-26"
  S-->>B: 304 Not Modified
  Note over S: the opening hours change
  B->>S: GET /opening-hours, If-None-Match "winter-26"
  S-->>B: 200 OK, ETag "summer-27", new page
```

In the second request, the browser asks for the page only if it is no longer the version it has. `304` means that the copy is still good, so the server sends no content and the page appears faster. Both the labels and the caching are optional, and a server can use a date in `Last-Modified` instead.

### When two people change the same thing

The same labels prevent lost work. Suppose that two librarians open the opening hours to edit them, and both save with `PUT`. Without a check, the second save silently wipes out the first.

With `If-Match: "winter-26"`, the request says "only if this is still the version I edited". After the first save, the label is different, so the server must not carry out the second one. It normally answers `412 Precondition Failed`, and the second librarian can look at the new version first.

### When the answer is missing or elsewhere

If the connection breaks before the response arrives, the client can't tell whether the request was carried out. It can safely repeat an idempotent method. It shouldn't repeat a `POST` by itself, because that could place an order twice.

A `3xx` response with a `Location` field sends the client to another address. `301` and `308` mean that the move is permanent, and `302` and `307` that it is temporary. With `307` and `308`, the client must repeat the same method. With the older two, it may turn a `POST` into a `GET`.

The flow leaves out proxies and shared caches, which can answer in the server's place. [RFC 9111](https://www.rfc-editor.org/info/rfc9111) has the rules for them.
