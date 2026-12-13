# OAuth 2.0

A framework that lets an app use someone's data on another service without learning their password. The person agrees to specific access, and the app receives a token that stands for that permission.

- **Documentation:** [RFC 6749](https://www.rfc-editor.org/info/rfc6749), to be read with the security advice in [RFC 9700](https://www.rfc-editor.org/info/rfc9700)
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** October 2012, updated by RFC 8252, RFC 8996 and RFC 9700. [OAuth 2.1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) is meant to replace it, but is still a draft
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/): free to copy and distribute unmodified. They grant no patent rights. See the note on patents below

## Purpose

Suppose a printing service needs the photos you keep somewhere else. Without OAuth, you would have to give it your password, and it could then do anything you can. With OAuth, you sign in to the photo service itself and allow the printing service to see your photos. You can take that permission back later without changing your password.

## When to use it

Use it when an app needs to call an API on behalf of a person, or when a program needs access in its own name. It suits both large platforms and a single company's own apps.

OAuth says what an app may do, but not who the person is. To let people sign in to your app, use [OpenID Connect](../openid-connect/README.md), which is built on OAuth. The framework also leaves many choices open, so use a well-tested library and follow the instructions of the service you connect to.

**Patents:** companies and individuals can tell the IETF about patents that they believe a standard needs. The IETF publishes these claims without judging them. There are three for RFC 6749. [Nokia](https://datatracker.ietf.org/ipr/2336/) (2014) offers a licence on "fair, reasonable and non-discriminatory" terms, which can include a fee. Kirsten Aldrich ([2015](https://datatracker.ietf.org/ipr/2561/) and [2020](https://datatracker.ietf.org/ipr/3987/)) lists several US patents and makes no commitment to license them. Take advice if this matters to you.

## Context

Many public APIs use it, such as those of [GitHub](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) and [Google](https://developers.google.com/identity/protocols/oauth2).

OAuth works over [HTTP](../../web/http/README.md) and is spread over several documents. [RFC 6750](https://www.rfc-editor.org/info/rfc6750) says how to send a token to an API, and [RFC 7636](https://www.rfc-editor.org/info/rfc7636) adds a protection called PKCE. [OpenAPI](../../api/openapi/README.md) can describe which permissions an API asks for.

## Data model

OAuth has no records to store. Its model is a set of small messages, with which an app turns a person's consent into a token. The boxes below are the messages of the most common case, called the authorisation code grant, and the app that takes part in it.

```mermaid
classDiagram
  class Client {
    client_id
    client_secret
    redirect_uri
  }
  class AuthorizationRequest["Authorization Request"] {
    response_type
    client_id
    redirect_uri
    scope
    state
    code_challenge
  }
  class AuthorizationResponse["Authorization Response"] {
    code
    state
  }
  class TokenRequest["Access Token Request"] {
    grant_type
    code
    redirect_uri
    code_verifier
  }
  class TokenResponse["Access Token Response"] {
    access_token
    token_type
    expires_in
    refresh_token
    scope
  }

  Client --> AuthorizationRequest : sends, through the browser
  AuthorizationRequest --> AuthorizationResponse : if the person agrees
  AuthorizationResponse --> TokenRequest : code
  Client --> TokenRequest : sends directly
  TokenRequest --> TokenResponse : if all is correct
```

The fields have the standard's own names. `code_challenge` and `code_verifier` come from RFC 7636. The relation labels are descriptions.

### The four roles

- The resource owner is whoever can give access, usually a person.
- The client is the app that wants access.
- The resource server is the API that holds the data.
- The authorisation server asks the person for consent and issues the tokens.

"Client" is easy to misread. It means the app, even when that app runs on a server, and never the person. The last two roles often belong to the same company, but a single authorisation server can serve many APIs.

### Registering an app

Before anything else, the app's developer registers it with the authorisation server. The app gets a `client_id`, which is public, and the developer gives the `redirect_uri` to which people are sent back.

An app that runs on a server can also keep a secret, such as a `client_secret`, to prove which app it is. OAuth calls it a confidential client. A phone app or a page that runs in the browser is a public client. Anyone can take it apart and read what is inside, so a secret in it wouldn't stay secret.

### Scopes

A `scope` is a list of permissions, separated by spaces. OAuth doesn't define any values. Each service invents its own, such as `photos.read`. The server may grant less than the app asked for, and then has to say so in the response. An app should ask for as little as it needs.

### Codes and tokens

Three values pass through an app's hands, and each has a different use:

- The authorisation code proves that the person agreed. It works once, should last 10 minutes at most, and can only be exchanged for tokens.
- The access token opens the API. `expires_in` says for how many seconds.
- The refresh token is optional, and gets a new access token when the old one expires. It only ever goes to the authorisation server, never to the API.

An access token is usually a bearer token, which works for whoever holds it, like cash. It must therefore travel over an encrypted connection and stay out of web addresses. To the app, it is a meaningless piece of text. Only the API and the authorisation server need to understand it.

### Example

Alice wants the printing service `print.example` to print her photos from `photos.example`. These are the four messages, with line breaks added and some headers left out:

```http
GET /authorize?response_type=code&client_id=print-app
  &redirect_uri=https%3A%2F%2Fprint.example%2Fcallback
  &scope=photos.read&state=k3V9sQ
  &code_challenge=Pi9BakpOB_S-K90Jo4zW0CRrQqmBY_lu0aRlbTgPjI0
  &code_challenge_method=S256 HTTP/1.1
Host: auth.photos.example

HTTP/1.1 302 Found
Location: https://print.example/callback?code=Xb71Lq&state=k3V9sQ

POST /token HTTP/1.1
Host: auth.photos.example
Authorization: Basic cHJpbnQtYXBwOmV4YW1wbGUtc2VjcmV0
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=Xb71Lq
  &redirect_uri=https%3A%2F%2Fprint.example%2Fcallback
  &code_verifier=q7Tn2VxLw9KpR4sYc1HmZ8dBfJ6uGaE3oNiXtQ5yWkM

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{ "access_token": "at-5Jw0", "token_type": "Bearer", "expires_in": 3600, "refresh_token": "rt-81Zc" }
```

The app asks to read photos. Alice agrees, so a code comes back, with `state` unchanged. In the `POST`, the `Authorization` header holds the app's `client_id` and secret, so this is a confidential client. The server hashes the `code_verifier` and compares it with the `code_challenge` from the first message. The response has no `scope`, which means that the app got what it asked for. The token lasts an hour. Real codes and tokens are much longer.

### What is left out

RFC 6749 has three other ways to get a token, and later RFCs add more:

- **[Client credentials](https://www.rfc-editor.org/rfc/rfc6749#section-4.4):** a program asks for access in its own name, with no person involved.
- **[Device authorisation](https://www.rfc-editor.org/info/rfc8628):** for televisions and other devices on which typing is hard.
- **Implicit and password grants:** older methods that you will still find in tutorials. [RFC 9700](https://www.rfc-editor.org/info/rfc9700) advises against the first and forbids the second.

OAuth doesn't say what is inside an access token or how the API checks it. [RFC 7662](https://www.rfc-editor.org/info/rfc7662) gives APIs one way to ask the authorisation server.

## Message flow

This is the whole exchange from the [example](#example), from Alice's click to the photos. The browser is drawn separately because it carries messages between the app and the authorisation server.

```mermaid
sequenceDiagram
  participant B as Alice's browser
  participant C as print.example (client)
  participant A as Authorisation server
  participant R as Photo API
  B->>C: print my photos
  C-->>B: redirect to the authorisation server
  B->>A: Authorization Request (state, code_challenge)
  Note over B,A: Alice signs in and agrees
  A-->>B: redirect to print.example (code, state)
  B->>C: code, state
  C->>A: Access Token Request (code, code_verifier)
  A-->>C: access_token, refresh_token
  C->>R: GET /photos (access_token)
  R-->>C: the photos
```

The standard fixes the order from the Authorization Request to the tokens. It leaves the sign-in page, the photo API and the first click to each service.

Alice only types her password on the authorisation server's own page, so `print.example` never sees it.

If she says no, the browser still goes back to `print.example`, with `error=access_denied` in place of a code. If the `redirect_uri` isn't the registered one, the server must not send the browser anywhere, because the address could belong to an attacker.

### Why there are two steps

The browser could bring back the token itself, but addresses end up in the browser's history and in logs. So it only carries a code, and the app exchanges it for the tokens over a direct connection.

Two values protect this exchange:

- `state` is a random value that the app sends and gets back. If it doesn't match, the answer belongs to a request that this browser never made.
- PKCE protects the code. The app invents a secret, the `code_verifier`, and first sends only a hash of it, the `code_challenge`. It shows the secret itself when it exchanges the code. Someone who steals the code can't use it without the secret.

PKCE came after OAuth 2.0. RFC 9700 now requires it for public clients and recommends it for the others. Where the server supports it, it can also do the job of `state`.

### When the token expires

```mermaid
sequenceDiagram
  participant C as print.example
  participant A as Authorisation server
  participant R as Photo API
  C->>R: GET /photos (old access_token)
  R-->>C: 401, invalid_token
  C->>A: refresh_token
  A-->>C: new access_token
  C->>R: GET /photos (new access_token)
  R-->>C: the photos
```

Alice doesn't notice any of this. The server may send a new refresh token too, and the app must then use that one. If the refresh token has itself expired or been withdrawn, the server answers `invalid_grant`, and the app has to ask Alice again.

The flow leaves out how an app [finds the server's addresses](https://www.rfc-editor.org/info/rfc8414) and how a person [withdraws a token](https://www.rfc-editor.org/info/rfc7009). RFC 6749 lists the [other errors](https://www.rfc-editor.org/rfc/rfc6749#section-4.1.2.1).
