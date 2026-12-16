# OpenID Connect

A standard for signing in to an app with an account from somewhere else. It adds a layer to OAuth 2.0 that tells the app who the person is.

- **Documentation:** [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html), with [Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) and the [other specifications](https://openid.net/developers/specs/)
- **Publisher:** [OpenID Foundation](https://openid.net/)
- **Version:** 1.0 with errata set 2, 15 December 2023
- **License:** a [royalty-free copyright licence](https://openid.net/specs/openid-connect-core-1_0.html#Notices) to implement it, with credit to the foundation. Contributors [agree not to assert their patents](https://openid.net/intellectual-property/) against implementers. The patent claims filed against [OAuth 2.0](../oauth-2/README.md#when-to-use-it) may matter here too

## Purpose

Every app with its own accounts gives people one more password and has to store it safely. With OpenID Connect, the app leaves the sign-in to a provider that the person already uses, such as their employer or a large website. The provider checks who they are and sends the app a signed statement about it.

## When to use it

Use it to offer "Sign in with..." buttons, or to let staff use one account for all of a company's apps.

It only covers the sign-in. Your app still decides what each person may do, and still needs its own record of them. If you only need access to someone's data and not their identity, [OAuth 2.0](../oauth-2/README.md) is enough.

## Context

[Google](https://developers.google.com/identity/openid-connect/openid-connect) and many other providers support it, and the foundation [certifies](https://openid.net/certification/) software that follows it. A provider can use [WebAuthn](../webauthn/README.md) to check who is signing in.

The specifications are also published as ISO/IEC standards, such as ISO/IEC 26131:2024 for Core. You don't need to buy those, because the foundation's own are free. [OpenID 2.0](https://openid.net/specs/openid-authentication-2_0.html) is an older standard that works differently, despite the name.

## Data model

Everything about the person is expressed in claims. A claim is one statement by the provider, such as "her email address is this". The most important claims come in the ID token, which is the proof of the sign-in. The app can ask for the rest at an address called the UserInfo endpoint.

```mermaid
classDiagram
  class ProviderMetadata["OpenID Provider Metadata"] {
    issuer
    authorization_endpoint
    token_endpoint
    userinfo_endpoint
    jwks_uri
  }
  class JWK["JSON Web Key"] {
    kid
    kty
    alg
  }
  class AuthenticationRequest["Authentication Request"] {
    client_id
    scope
    nonce
  }
  class IDToken["ID Token"] {
    iss
    sub
    aud
    exp
    iat
    nonce
  }
  class UserInfo["UserInfo Response"] {
    sub
    name
    email
    email_verified
    picture
  }

  ProviderMetadata --> JWK : jwks_uri
  JWK --> IDToken : proves the signature of
  ProviderMetadata --> IDToken : issuer equals iss
  AuthenticationRequest --> IDToken : leads to, same nonce
  IDToken --> UserInfo : same sub
```

The fields have the standard's own names, and the relation labels are descriptions. The request also has the fields from [OAuth 2.0](../oauth-2/README.md#data-model), which aren't repeated here.

### Who is who

OpenID Connect renames two of OAuth's roles. The authorisation server is the OpenID Provider, and the client is the Relying Party, because it relies on what the provider says. The person is the End-User.

### The ID token

The ID token is a [JSON Web Token](https://www.rfc-editor.org/info/rfc7519): a small piece of JSON, signed so that nobody can change it unnoticed. Five claims are always there:

- `iss`: the provider that issued it
- `sub`: the person, as an identifier at that provider
- `aud`: the app it was made for
- `exp` and `iat`: when it expires and when it was issued, in seconds since 1970

The ID token is easy to confuse with the access token. The ID token is for the app, which reads it to find out who signed in. The access token is for an API, and the app shouldn't try to read it. An API shouldn't accept an ID token as permission.

### The provider's settings and keys

A provider can publish its settings in a JSON file at a fixed address. `issuer` is its name, in the form of a web address, and the fields that end in `_endpoint` say where to send each request.

`jwks_uri` points to its public keys, which the app uses to check signatures. A provider can have several keys and replace them over time, so the token's header can name the one it was signed with. That name is the key's `kid`.

### Recognising the same person

Use `iss` and `sub` together to recognise someone who comes back. `sub` alone isn't enough, because two providers could use the same value. An email address is worse: people change theirs, and a provider may later give an old address to someone else. `email_verified` only says whether the provider checked that the address belonged to the person.

### Asking for details

The app says what it wants with `scope`. The value `openid` is required, and turns an ordinary OAuth request into a sign-in. The others ask for groups of claims: `profile` for the name, picture and similar details, then `email`, `address` and `phone`. The provider may leave out some of what was asked for, so an app must cope with missing claims.

### Example

Alice signs in to the printing service `print.example` with her account at `accounts.example`. This is the content of the ID token that the service receives. On its way, it is encoded and signed:

```json
{
  "iss": "https://accounts.example",
  "sub": "u-48213",
  "aud": "print-app",
  "iat": 1797240600,
  "exp": 1797244200,
  "auth_time": 1797240590,
  "nonce": "n-7Yd2Rk"
}
```

The provider `accounts.example` says that its user `u-48213` signed in, and that the statement is meant for `print-app`. It was issued on 14 December 2026 at 09:30 UTC and is valid for an hour. `auth_time` is optional, and shows that Alice had signed in 10 seconds earlier. The token doesn't have her name, so the app gets it from UserInfo:

```json
{ "sub": "u-48213", "name": "Alice Example", "email": "alice@example.org", "email_verified": true }
```

The `sub` is the same in both, so the details belong to the person who signed in.

### What is left out

The specifications also describe:

- **[All the standard claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims):** 20 in total, including birth date, language and time zone.
- **[Registration](https://openid.net/specs/openid-connect-registration-1_0.html):** how an app can register itself with a provider automatically.
- **[Signing out](https://openid.net/specs/openid-connect-rpinitiated-1_0.html):** how an app can ask the provider to end the person's session there.

## Message flow

This is how Alice's sign-in from the [example](#example) happens. It is the OAuth [authorisation code flow](../oauth-2/README.md#message-flow) with a few additions:

```mermaid
sequenceDiagram
  participant B as Alice's browser
  participant C as print.example
  participant P as accounts.example
  C->>P: GET /.well-known/openid-configuration
  P-->>C: addresses and the location of the keys
  B->>C: sign in
  C-->>B: redirect to the provider
  B->>P: Authentication Request (scope openid, nonce)
  Note over B,P: Alice signs in and agrees
  P-->>B: redirect to print.example (code)
  B->>C: code
  C->>P: Token Request (code)
  P-->>C: ID Token and access_token
  Note over C: checks the ID Token
  C->>P: UserInfo Request (access_token)
  P-->>C: sub, name, email
```

The first exchange is called discovery, and is optional. The app reads the provider's settings from a fixed address, so a developer only has to enter the address of the provider. The app can keep the settings and doesn't need to fetch them for every sign-in.

If Alice is already signed in at the provider, she may not have to type anything. That is how one sign-in can work for many apps.

### Checking the ID token

The app must check the token before it trusts it:

1. `iss` is exactly the provider it expected.
2. `aud` contains its own `client_id`. Otherwise, a token made for another app could be used to get in.
3. `exp` is still in the future.
4. `nonce` is the value that it sent, if it sent one. This ties the token to this sign-in, so an old one can't be used again.

The signature shows that the token really comes from the provider. The app checks it with the provider's public keys, found at `jwks_uri`. In the flow above, the token comes straight from the provider over an encrypted connection, so the standard lets the app rely on that instead. A token that arrives any other way must have its signature checked.

### After the sign-in

The UserInfo response must have the same `sub` as the ID token. If it doesn't, the app must not use it. An app that needs nothing beyond the ID token can skip this request.

From here on, the app keeps its own session with Alice, usually with a cookie. The expiry of the ID token doesn't end that session, and signing out of the app doesn't sign her out of the provider.

The diagram leaves out `state` and PKCE, which work as they do in [OAuth 2.0](../oauth-2/README.md#why-there-are-two-steps). The specification also has [implicit and hybrid flows](https://openid.net/specs/openid-connect-core-1_0.html#Authentication), which return some tokens through the browser.
