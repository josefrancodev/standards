# SCIM

A standard way to create, update and remove user accounts and groups in other applications. A company's identity provider uses it to keep the accounts in each of its apps in step with its own staff list.

- **Documentation:** [RFC 7643](https://www.rfc-editor.org/info/rfc7643) (core schema) and [RFC 7644](https://www.rfc-editor.org/info/rfc7644) (protocol), with an overview in [RFC 7642](https://www.rfc-editor.org/info/rfc7642) and a community site at [scim.cloud](https://scim.cloud/)
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** 2.0, September 2015, updated by [RFC 9865](https://www.rfc-editor.org/info/rfc9865) (October 2025) and [RFC 9967](https://www.rfc-editor.org/info/rfc9967) (May 2026)
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/license-info): free to copy and distribute unmodified. They grant no patent rights, but nobody has told the IETF of a patent claim on SCIM

## Purpose

When someone joins a company, they need accounts in many apps, and when they leave, every account should go. Done by hand, this is slow, and forgotten accounts are a security risk. SCIM (System for Cross-domain Identity Management) lets the company's identity provider make these changes in every app through the same API.

## When to use it

Use it to provision accounts: to create users and groups in an app, keep their details current and deactivate them. Many business apps offer a SCIM endpoint so that identity providers can manage their users.

SCIM carries the facts that access rules use, such as group memberships and roles, but it doesn't decide anything. The app, or a decision service reached through [AuthZEN](../authzen/README.md), still applies the rules. SCIM doesn't sign anyone in either. That is done with [OpenID Connect](../openid-connect/README.md) or SAML.

## Context

Identity providers such as [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups) and [Okta](https://developer.okta.com/docs/concepts/scim/) send changes to apps over SCIM, and [scim.cloud](https://scim.cloud/) lists over a hundred implementations.

SCIM works over [HTTP](../../web/http/README.md) with JSON, and its requests are usually protected with [OAuth 2.0](../oauth-2/README.md) tokens. Its user attributes are similar to those of [vCard](../../people/vcard/README.md). Later RFCs add [cursor-based paging](https://www.rfc-editor.org/info/rfc9865), [devices](https://www.rfc-editor.org/info/rfc9944) and [change events](https://www.rfc-editor.org/info/rfc9967).

## Data model

SCIM stores resources, and the two that matter most are users and groups. Every resource lists the schemas it follows, so a provider can extend a user with attributes of its own. A provider also describes itself through three resources that clients can read.

```mermaid
classDiagram
  class Resource {
    schemas
    id
    externalId
    meta
  }
  class User {
    userName
    name
    displayName
    active
    emails
    roles
  }
  class EnterpriseUser["Enterprise User extension"] {
    employeeNumber
    department
    manager
  }
  class Group {
    displayName
    members
  }
  class ServiceProviderConfig {
    patch
    bulk
    filter
    authenticationSchemes
  }
  class ResourceType {
    name
    endpoint
    schema
  }
  class Schema {
    id
    attributes
  }

  User --|> Resource : is a
  Group --|> Resource : is a
  User --> "0..1" EnterpriseUser : extended by
  Group "*" --> "*" User : has as members
  Group "*" --> "*" Group : has as members
  ResourceType --> "1" Schema : uses
```

The resource and attribute names are the standard's own. "Resource" stands for the attributes that every resource shares. The relation labels are descriptions, and the cardinalities are read from RFC 7643.

### Common attributes

Every resource has `schemas`, a list of URNs that says which definitions it follows, such as `urn:ietf:params:scim:schemas:core:2.0:User`. The app that stores the resource, called the service provider, gives it an `id`. The `id` never changes and the client can't choose it. The client can keep its own identifier in `externalId`, which is how an identity provider matches its records to the app's.

`meta` is filled in by the provider. It says what kind of resource this is, when it was created and last changed, where it lives (`location`) and which `version` it is. The version is used to avoid overwriting someone else's change.

### Users

A user is an account in the app. `userName` is the only required attribute and must be unique. The rest are optional: a structured `name`, a `displayName`, contact details such as `emails`, and `active`, which switches the account off without deleting it. What "inactive" means is up to the app, but usually the person can no longer sign in.

Attributes that can hold several values, such as `emails`, are lists of small objects. Each has a `value`, a `type` such as `work` or `home`, and an optional `primary` flag, which at most one item can have.

`roles` and `entitlements` describe what the person may do. The RFC gives them no list of values, so their meaning has to be agreed with each app. A [draft](https://datatracker.ietf.org/doc/draft-ietf-scim-roles-entitlements/) to tidy this up has expired. A user's `groups` attribute is read-only: it reflects memberships that are set on the groups themselves.

The Enterprise User extension adds work details, such as an `employeeNumber`, a `department`, a cost centre and a `manager`.

### Groups

A group has a `displayName` and a list of `members`. Each member gives the `id` of a user or another group, so groups can be nested. Apps often give each group a set of permissions, which makes groups the usual way to carry RBAC: the identity provider decides who belongs to "Finance editors", and the app decides what that group may do.

### What the provider supports

Clients can read three resources to learn about a provider before they send anything. `ServiceProviderConfig` says which optional features it supports, such as patching, bulk requests and filtering, and how to authenticate. `ResourceType` lists the kinds of resource it offers, with their endpoints and schemas. `Schema` describes each attribute: its type, whether it is required, and whether it can be changed.

### Example

The document app at `example.org` stores this user, created by the company's identity provider.

```json
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User",
    "urn:ietf:params:scim:schemas:extension:enterprise:2.0:User"
  ],
  "id": "2819c223-7f76-453a-919d-413861904646",
  "externalId": "E1042",
  "userName": "alice@example.org",
  "name": { "givenName": "Alice", "familyName": "Example" },
  "emails": [{ "value": "alice@example.org", "type": "work", "primary": true }],
  "active": true,
  "groups": [{ "value": "e9e30dba-f08f-4109-8486-d5c6a331660a", "display": "Finance editors" }],
  "urn:ietf:params:scim:schemas:extension:enterprise:2.0:User": {
    "employeeNumber": "1042",
    "department": "Finance"
  },
  "meta": {
    "resourceType": "User",
    "created": "2026-12-01T08:00:00Z",
    "lastModified": "2026-12-01T08:05:00Z",
    "location": "https://docs.example.org/scim/v2/Users/2819c223-7f76-453a-919d-413861904646",
    "version": "W/\"3\""
  }
}
```

The app chose the `id`, and the identity provider's own number for Alice is in `externalId`. The extension's attributes sit under its URN, which is also listed in `schemas`. `groups` shows that she is in "Finance editors", but it was set by adding her to that group, not by changing her user record. `meta.version` changes with every update.

### What is left out

This section leaves out:

- the full list of [user attributes](https://www.rfc-editor.org/rfc/rfc7643#section-4.1), such as phone numbers, addresses, photos and certificates
- how [schemas describe attributes](https://www.rfc-editor.org/rfc/rfc7643#section-7), such as whether an attribute is case-sensitive or returned by default
- [extensions](https://www.rfc-editor.org/rfc/rfc7643#section-3.3) in general, and the newer [device schema](https://www.rfc-editor.org/info/rfc9944)

## Message flow

The identity provider is the SCIM client, and the app is the service provider. The client starts every exchange. The app answers but never calls the client back, except with the optional [change events](https://www.rfc-editor.org/info/rfc9967).

```mermaid
sequenceDiagram
  participant I as Identity provider (client)
  participant A as Document app (service provider)
  I->>A: GET /Users?filter=userName eq "alice@example.org"
  A-->>I: 200 ListResponse, totalResults 0
  I->>A: POST /Users
  A-->>I: 201 Created, with id and Location
  I->>A: PATCH /Groups/{id} add member
  A-->>I: 200 OK
  Note over I,A: weeks later, Alice leaves
  I->>A: PATCH /Users/{id} replace active false
  A-->>I: 200 OK
```

This is a typical case, not an order the standard requires. Each request stands alone, so a client can make them in any order that makes sense.

### Create, change and deactivate

The client first searches with a filter to check that the account doesn't exist, because creating a duplicate `userName` fails with a conflict. A `POST` creates the user and the app returns its new `id`, which the client keeps for later calls.

Changes use `PATCH` with a list of operations, each of which is `add`, `remove` or `replace`. To add Alice to a group, the client patches the group, not the user. `PUT` replaces a whole resource instead, and can't be used to create one. When Alice leaves, many identity providers set `active` to `false` first and only `DELETE` the account later, so that her documents keep an owner in the meantime.

### When two changes collide

If the provider supports versions, each response carries an ETag. A client can send it back in an `If-Match` header. If the resource has changed in the meantime, the app refuses with `412 Precondition Failed`, and the client reads it again before retrying. Lost requests are safe to repeat for `PUT`, `PATCH` with `replace` and `DELETE`. A repeated `POST` fails with a conflict rather than creating a second account.

The flow leaves out [bulk requests](https://www.rfc-editor.org/rfc/rfc7644#section-3.7), [paging](https://www.rfc-editor.org/rfc/rfc7644#section-3.4.2.4), the [`/Me` endpoint](https://www.rfc-editor.org/rfc/rfc7644#section-3.11) and [asynchronous requests](https://www.rfc-editor.org/info/rfc9967).
