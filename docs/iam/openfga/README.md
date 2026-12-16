# OpenFGA

An authorisation service that decides access from relationships, such as "Alice is a member of this group" and "this group can edit that document". You describe the kinds of relationship in a model, store the facts as tuples, and ask whether a given person has a given relation to an object.

- **Documentation:** [OpenFGA documentation](https://openfga.dev/docs), with the [modelling language](https://openfga.dev/docs/configuration-language) and the [API reference](https://openfga.dev/api/service)
- **Publisher:** [OpenFGA project](https://openfga.dev/), an incubating project of the [Cloud Native Computing Foundation](https://www.cncf.io/projects/openfga/) (CNCF)
- **Version:** server 1.23.1, 10 December 2026, with model schema 1.1 (1.2 for models split into modules)
- **License:** [Apache License 2.0](https://github.com/openfga/openfga/blob/main/LICENSE), which includes a patent licence from contributors. The [language grammar](https://github.com/openfga/language) and [API definitions](https://github.com/openfga/api) are published under the same licence

## Purpose

In apps where people share things, access depends on how people and things are connected. You can edit a document because you own it, because it was shared with your team, or because it sits in a folder you can edit. Writing that logic by hand gets complex and slow. OpenFGA (Fine-Grained Authorization) follows these connections for you, and answers quickly even with millions of them.

## When to use it

Use it when access follows relationships between people, groups and resources, as in document editors, project tools and multi-tenant business apps. This is relationship-based access control (ReBAC). Roles (RBAC) fit as relations too, and conditions cover some attribute-based (ABAC) rules, such as access that expires.

It is a less natural fit for rules that mostly compare attributes, such as "only during office hours from the company network", which suit a policy engine like [OPA](../opa/README.md). Like OPA, OpenFGA is a project rather than a standards body's specification, though its language and API are published. It doesn't sign anyone in or manage accounts.

## Context

OpenFGA is inspired by [Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/), the system Google described in 2019 for sharing in products such as Drive and YouTube. It was started by a team at Okta, and Okta's hosted Auth0 FGA service is built on it. The [adopters list](https://github.com/openfga/community/blob/main/ADOPTERS.md) includes Canonical, Docker and Sourcegraph.

Its API works over [HTTP](../../web/http/README.md) with JSON, or over gRPC. It also offers the [AuthZEN](../authzen/README.md) API as an experimental feature. Group memberships often come from an identity provider, which may send them to the app with [SCIM](../scim/README.md).

## Data model

A store holds an authorisation model and a set of relationship tuples. The model says which types of object exist and how each relation is defined. The tuples are the facts. A check asks whether a user has a relation to an object, and OpenFGA answers by following the tuples through the model.

```mermaid
classDiagram
  class Store {
    id
    name
  }
  class AuthorizationModel["Authorization model"] {
    id
    schema_version
  }
  class TypeDefinition["Type definition"] {
    type
    relations
  }
  class Relation {
    name
    directly related types
    rewrite
  }
  class Condition {
    name
    parameters
    expression
  }
  class Tuple["Relationship tuple"] {
    user
    relation
    object
    condition
  }
  class Check["Check request"] {
    tuple_key
    authorization_model_id
    contextual_tuples
    context
  }

  Store "1" --> "*" AuthorizationModel : keeps versions of
  Store "1" --> "*" Tuple : holds
  AuthorizationModel "1" --> "*" TypeDefinition : defines
  AuthorizationModel "1" --> "*" Condition : defines
  TypeDefinition "1" --> "*" Relation : has
  Tuple ..> Relation : is an instance of
  Tuple ..> "0..1" Condition : may require
  Check ..> AuthorizationModel : is evaluated against
```

The field names come from OpenFGA's API. "Directly related types" and "rewrite" are the documentation's terms for the two parts of a relation's definition. The relation labels are descriptions.

### Objects, users and tuples

An object is anything you protect, written as `type:id`, such as `document:budget-2027`. A user is whoever gets access. That can be one object, such as `user:alice@example.org`, every object of a type, written `user:*`, or a set of users, such as `group:finance-editors#member`, meaning "every member of that group".

A relationship tuple is one fact: a user, a relation and an object. "`user:alice@example.org` is `member` of `group:finance-editors`" is a tuple. Tuples are the only data OpenFGA stores. The app writes them as things happen, such as when a document is created or shared.

### Types and relations

The model lists types, such as `user`, `group` and `document`, and the relations each type has. Each relation has two parts, and either can be missing:

- the directly related types, in square brackets: who can be given the relation with a tuple. `[user, group#member]` allows single users and whole groups
- a rewrite: how the relation follows from other relations

Rewrites combine relations with `or` (either), `and` (both) and `but not` (one without the other). `X from Y` follows a relation to another object: `define editor: editor from parent` means that whoever can edit a document's parent folder can edit the document. With this form, access can pass down through folders, organisations and teams.

Roles fit the same pattern. A relation such as `editor` that people are given acts as a role. A relation that nobody is given directly, such as `can_delete`, acts as a permission that follows from roles, and apps check those. The [roles and permissions guide](https://openfga.dev/docs/modeling/roles-and-permissions) shows this.

### Model versions

A model can't be changed. Writing a new one creates a new version with its own `id`, and the store keeps the old versions. Requests can name the model they expect in `authorization_model_id`. Without it, OpenFGA uses the latest, and the documentation advises naming it so that a model change doesn't surprise a running app.

### Conditions and contextual tuples

A condition is a named rule written in [CEL](https://cel.dev/), Google's Common Expression Language, with typed parameters. A tuple can require one, such as "Alice is a viewer while `current_time` is before the grant's expiry". Some parameter values are stored with the tuple and others come with each request in `context`.

Contextual tuples are facts sent with a single request and never stored, such as "this user is on the company network". Together, conditions and contextual tuples cover the attribute-based cases that relationships alone can't.

### Example

The document app at `example.org` uses this model, in OpenFGA's modelling language:

```text
model
  schema 1.1

type user

type group
  relations
    define member: [user]

type document
  relations
    define owner: [user]
    define editor: [user, group#member] or owner
    define viewer: [user, user:*, group#member] or editor
```

It stores three tuples:

```text
user:alice@example.org         member  group:finance-editors
group:finance-editors#member   editor  document:budget-2027
user:bob@example.org           owner   document:budget-2027
```

To ask whether Alice can edit the budget, the app sends `POST /stores/{store_id}/check`:

```json
{
  "authorization_model_id": "01JFX6Q8C3V4B7N2M5K9H0G1RT",
  "tuple_key": {
    "user": "user:alice@example.org",
    "relation": "editor",
    "object": "document:budget-2027"
  }
}
```

OpenFGA answers `{"allowed": true}`. No tuple names Alice as an editor. But the document's editors include every member of `finance-editors`, and a tuple says she is one. Bob is an editor through `or owner`. Anyone who can edit can also view, and `user:*` would let the document be shared with everyone. The tuple format above is our own shorthand.

### What is left out

This section leaves out:

- [modular models](https://openfga.dev/docs/modeling/modular-models), which split a large model across files with schema 1.2
- the [JSON form](https://openfga.dev/docs/configuration-language) of models, which the modelling language is turned into before it is sent to the API
- [consistency options](https://openfga.dev/docs/interacting/consistency), which trade speed for freshness when caching is on
- [testing models](https://openfga.dev/docs/modeling/testing) with assertions and test files

## Message flow

Three parties take part: the app, OpenFGA, and often a sync job that writes tuples from another source, such as group memberships from an identity provider. Everyone calls OpenFGA, and OpenFGA calls no one.

```mermaid
sequenceDiagram
  participant A as Document app
  participant F as OpenFGA
  participant S as Sync job
  A->>F: WriteAuthorizationModel
  F-->>A: authorization_model_id
  S->>F: Write (alice member finance-editors)
  F-->>S: 200 OK
  A->>F: Write (finance-editors#35;member editor budget-2027)
  F-->>A: 200 OK
  A->>F: Check (alice editor budget-2027)
  F-->>A: allowed true
  A->>F: ListObjects (alice editor document)
  F-->>A: document:budget-2027
```

The model must exist before tuples that use it can be written, and tuples before checks can find them. Apart from that, each call stands alone.

### Writing and checking

`Write` takes tuples to add and tuples to delete in one call, and applies them all or none. Writing a tuple that already exists is an error unless the request asks to ignore duplicates. Because a check follows the stored tuples, access changes as soon as a write succeeds. Removing Alice from the group removes her access to every document the group can edit.

`Check` answers one question. `ListObjects` turns it round and lists every object of a type that the user has a relation to, which is how an app shows "documents you can edit". `ListUsers` lists the users with a relation to one object.

### When data is late or a call fails

A check is only as current as the tuples. If the sync job is behind, OpenFGA answers from what it has. Contextual tuples can fill a gap for a single request. If OpenFGA can't be reached, the app has no answer and should refuse the action.

The flow leaves out [BatchCheck](https://openfga.dev/api/service), [Expand](https://openfga.dev/docs/interacting/relationship-queries), which shows why a user has access, and [ReadChanges](https://openfga.dev/api/service), which streams tuple changes to other systems.
