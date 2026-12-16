# AuthZEN Authorization API

An API that lets an application ask an authorisation service whether someone may do something. The application sends who, what and on which thing. The service answers yes or no.

- **Documentation:** [Authorization API 1.0](https://openid.net/specs/authorization-api-1_0.html), with the [working group page](https://openid.net/wg/authzen/)
- **Publisher:** [OpenID Foundation](https://openid.net/)
- **Version:** 1.0, Final Specification, approved 12 January 2026
- **License:** [OpenID Foundation copyright licence](https://openid.net/specs/authorization-api-1_0.html) (Appendix C): free to copy and implement. Under the [IPR Policy](https://openid.net/openid-foundation-contribution-agreements/), contributors promise not to assert their patents against implementations of a Final Specification

## Purpose

Many applications keep their access rules in a separate service, so that the rules can change without changing the code. Each of those services had its own API, so an application written for one couldn't move to another. AuthZEN gives them one shared way to ask the question and read the answer.

## When to use it

Use it when an application, an API gateway or an identity provider needs to ask an outside service for access decisions. It suits rules written as roles (RBAC), attributes (ABAC), policies (PBAC) or relationships (ReBAC), because the API doesn't care how the service reaches its answer.

AuthZEN is not a policy language and doesn't store any rules. You still need a decision service, such as [OPA](../opa/README.md) or [OpenFGA](../openfga/README.md), and a way to write its rules. It also doesn't sign anyone in. That is the job of [OpenID Connect](../openid-connect/README.md).

## Context

The working group includes vendors of authorisation products, and its [interoperability tests](https://authzen-interop.net/) cover many of them, including OPA, OpenFGA and Amazon Verified Permissions. OpenFGA offers the API as an experimental feature.

The roles come from the older [XACML](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) standard and from NIST's guide to attribute-based access control, [SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final). The application that asks is the Policy Enforcement Point (PEP). The service that answers is the Policy Decision Point (PDP). The API runs over [HTTP](../../web/http/README.md) with JSON, and the specification recommends [OAuth 2.0](../oauth-2/README.md) to protect it.

## Data model

Every question has the same four parts: a subject, an action, a resource and an optional context. The answer is a decision. Requests for several decisions, and for searches, reuse the same parts.

```mermaid
classDiagram
  class Evaluation["Access Evaluation request"] {
    subject
    action
    resource
    context
  }
  class Subject {
    type
    id
    properties
  }
  class Action {
    name
    properties
  }
  class Resource {
    type
    id
    properties
  }
  class Context {
    any attributes
  }
  class Decision {
    decision
    context
  }
  class Metadata["PDP metadata"] {
    policy_decision_point
    access_evaluation_endpoint
    access_evaluations_endpoint
    search_subject_endpoint
  }

  Evaluation --> "1" Subject : who
  Evaluation --> "1" Action : does what
  Evaluation --> "1" Resource : to what
  Evaluation --> "0..1" Context : in which situation
  Evaluation ..> "1" Decision : is answered by
  Metadata ..> Evaluation : says where to send
```

The entity and field names are the specification's own. "Access Evaluation request" and "PDP metadata" are plain labels for the request body and the metadata document. The relation labels are descriptions.

### Subjects, resources and actions

A subject is whoever is asking for access, usually a person but also a service or a device. A resource is the thing they want to use, such as a document, a bank account or a printer. Both have a `type` and an `id`, and the `id` only has to be unique within its type. So `user` `alice@example.org` and `document` `budget-2027` can be told apart from `group` `alice`.

The specification doesn't define a list of types. The application and the decision service agree on them, and the examples use plain words such as `user`, `account` and `document`.

An action has a `name`, such as `can_read` or `edit`. Again, the names are up to you.

All three can carry `properties`, an open set of attributes. A subject might say which department the person is in or which device they use. A resource might say who owns it. This is how the API supports attribute-based rules: the application passes the facts it knows, and the service can look up the rest itself.

### Context

The context describes the situation rather than the parties: the time, the network the request came from, or how strongly the person signed in. It is optional and has no fixed fields.

### Decisions

The answer is a `decision` that is `true` (permit) or `false` (deny). The application must not let the action go ahead on `false`. A decision can also carry a `context`, whose content the specification leaves open. Services use it for a reason that can be shown to the person or logged for an administrator, or to ask for a stronger sign-in before they will permit the action.

A deny is a normal answer, so it comes back as a successful HTTP response. HTTP error codes are kept for broken requests and server failures.

### Several decisions at once, and searches

A page often needs many answers at once, for example to decide which buttons to show. The Access Evaluations API takes a list of questions in one request. A subject, action, resource or context at the top of the request applies to every item that leaves it out.

Its `options` can set `evaluations_semantic`:

- `execute_all`, the default: answer every question
- `deny_on_first_deny`: stop at the first deny, like a logical AND
- `permit_on_first_permit`: stop at the first permit, like a logical OR

The Search APIs turn the question round. You leave out the `id` of the subject, resource or action, and the service lists the ones that would get a permit, such as all the documents that Alice can edit. Results come in pages, with a token for the next page.

### Discovery

A decision service can publish a metadata document at `/.well-known/authzen-configuration`. It names the service in `policy_decision_point` and lists the address of each API it offers. Only the single evaluation endpoint is required.

### Example

Alice works in finance. The document app at `example.org` asks whether she may edit the 2027 budget.

```http
POST /access/v1/evaluation HTTP/1.1
Host: pdp.example.org
Authorization: Bearer <token for the document app>
Content-Type: application/json

{
  "subject": {
    "type": "user",
    "id": "alice@example.org",
    "properties": { "department": "finance" }
  },
  "action": { "name": "edit" },
  "resource": { "type": "document", "id": "budget-2027" },
  "context": { "time": "2026-12-16T09:30:00Z" }
}
```

```json
{ "decision": true }
```

The app has already signed Alice in, so it acts as the PEP and asks the PDP at `pdp.example.org`. It passes her department as a property, because the PDP may not know it. The PDP's rules are hidden from the app. They might say that the finance department edits budgets, or that Alice is in a group of editors. The app only sees the permit.

### What is left out

This section leaves out:

- the [search APIs](https://openid.net/specs/authorization-api-1_0.html#name-search-apis) in detail, including paging
- [signed metadata and capabilities](https://openid.net/specs/authorization-api-1_0.html#name-policy-decision-point-metad), which let a service vouch for its metadata and say what extras it supports
- the [HTTPS binding](https://openid.net/specs/authorization-api-1_0.html#name-transport) in detail, such as error codes and the `X-Request-ID` header
- newer [draft profiles](https://openid.net/wg/authzen/specifications/), such as obligations and access requests. They are not final, so the patent promise doesn't cover them yet

## Message flow

Three parties take part: the person, the application that acts as the PEP, and the decision service, the PDP. The person never talks to the PDP. Only the request from the PEP and the PDP's answer are defined by the specification. How the person reaches the app is up to the app.

```mermaid
sequenceDiagram
  participant A as Alice
  participant P as Document app (PEP)
  participant D as Decision service (PDP)
  P->>D: GET /.well-known/authzen-configuration
  D-->>P: endpoints
  A->>P: open budget-2027
  P->>D: POST evaluations (read, edit, delete)
  D-->>P: true, true, false
  P-->>A: document with Edit button, no Delete
  A->>P: save changes
  P->>D: POST evaluation (edit)
  D-->>P: decision true
  P-->>A: saved
```

The app reads the metadata once to learn the addresses. When Alice opens the budget, it asks three questions in one request to decide what to show. When she saves, it asks again before it writes anything.

### Why ask twice

The first answers only shape the screen. A person can still send a save request directly, and permissions can change while the page is open. So the decision that counts is the one asked at the moment of the action, and the specification requires the app to refuse it on a deny.

### When the service fails

If the PDP is unreachable or returns an error, the app has no permit, so it should treat the action as denied. In a list of questions, an item that fails comes back as a deny with the error in its `context`, and the other items are still answered. With `deny_on_first_deny`, the list stops early, so the response can be shorter than the request.

The flow leaves out how the app proves who it is to the PDP. The specification recommends OAuth 2.0, mutual TLS or an API key, as described in its [security section](https://openid.net/specs/authorization-api-1_0.html).
