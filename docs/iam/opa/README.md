# OPA

Open Policy Agent (OPA) is a general-purpose policy engine with its own policy language, Rego. Software sends it a question as JSON, and it answers by applying rules written in Rego to that question and to data it has loaded.

- **Documentation:** [OPA documentation](https://www.openpolicyagent.org/docs), with the [Rego policy reference](https://www.openpolicyagent.org/docs/policy-reference) and the [REST API](https://www.openpolicyagent.org/docs/rest-api)
- **Publisher:** [Open Policy Agent project](https://www.openpolicyagent.org/), a graduated project of the [Cloud Native Computing Foundation](https://www.cncf.io/projects/open-policy-agent-opa/) (CNCF)
- **Version:** 1.23.2, 9 December 2026. Rego v1 syntax has been the default since OPA 1.0 (December 2024)
- **License:** [Apache License 2.0](https://github.com/open-policy-agent/opa/blob/main/LICENSE), which includes a patent licence from contributors

## Purpose

Access rules are often scattered through an application's code, so they are hard to read, test and change. OPA moves them into separate policy files. The software asks OPA for a decision and enforces the answer, while the rules can be reviewed and updated on their own. The same engine works for many kinds of software, so a company can write all its rules in one language.

## When to use it

Use it for authorisation in services and APIs, for admission control in Kubernetes, and for checking configuration such as Terraform plans before it is applied. It suits rules based on attributes (ABAC) and policies (PBAC), and it can express roles (RBAC) as data.

OPA is a project with one main implementation. Rego is defined in OPA's documentation, not by a standards body, though other engines such as Microsoft's [Regorus](https://github.com/microsoft/regorus) also run it. Rules based on long chains of relationships, such as "can edit anything in a folder shared with a team I belong to", are easier to model with [OpenFGA](../openfga/README.md). OPA doesn't sign anyone in or manage accounts.

## Context

The [adopters list](https://github.com/open-policy-agent/opa/blob/main/ADOPTERS.md) includes Netflix, Atlassian, Capital One and Pinterest. [Gatekeeper](https://github.com/open-policy-agent/gatekeeper) runs OPA policies in Kubernetes, and an [Envoy plugin](https://www.openpolicyagent.org/docs/envoy) checks requests at the edge of a service. In August 2025 its creators and many staff of Styra, the company behind it, [joined Apple](https://openpolicyagent.org/blog/note-from-teemu-tim-and-torin-to-the-open-policy-agent-community-2dbbfe494371). The project stayed with the CNCF, with no change to its governance or licence.

OPA's documentation doesn't use the terms, but in the language of [XACML](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) and NIST [SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final), OPA is the policy decision point and the software that asks is the enforcement point. Its REST API works over [HTTP](../../web/http/README.md) and JSON. OPA can also act as a decision service behind the [AuthZEN](../authzen/README.md) API, and takes part in its interoperability tests.

## Data model

OPA works on JSON documents. Some it is given: the `input` that comes with each question, and the `data` it has loaded beforehand. Others it computes with rules, and they appear under `data` too. A decision is the value of one of these computed documents.

```mermaid
classDiagram
  class Query["Query"] {
    path
    input
  }
  class Input["input"] {
    any JSON
  }
  class BaseDocument["data (base document)"] {
    path
    any JSON
  }
  class Module["Policy module"] {
    package
    import
  }
  class Rule {
    name
    default
    head value
    body
  }
  class Bundle {
    .manifest revision
    .manifest roots
    .signatures.json
  }
  class DecisionLog["Decision log event"] {
    decision_id
    path
    input
    result
  }

  Query --> Input : brings
  Query --> "1" Rule : asks for the value of
  Module "1" --> "*" Rule : defines
  Rule ..> Input : reads
  Rule ..> BaseDocument : reads
  Bundle "1" --> "*" Module : delivers
  Bundle "1" --> "*" BaseDocument : delivers
  Query ..> "0..1" DecisionLog : is recorded as
```

`input`, `data`, `package`, `import`, `default`, the manifest fields and the decision log fields are OPA's own names. "Query", "Policy module", "Rule", "Bundle" and "Decision log event" are the documentation's terms for the other boxes. The relation labels are descriptions.

### Input and data

`input` is what the software sends with each question: who is asking, what they want to do and to what. It is gone once the answer is sent. `data` is what OPA knows in advance, such as which groups exist and what they may do. OPA keeps it in memory, so decisions are fast and don't depend on another service being up.

The documentation calls these base documents. Rules produce virtual documents, which are read with the same syntax. A policy can't tell whether `data.groups` was loaded from a file or computed by another rule, so data can later be replaced by a rule without changing the policies that use it.

### Policies and rules

A policy module is a Rego file. Its `package` gives the path where its rules appear, so the rules of `package docs.authz` live under `data.docs.authz`. Each rule has a head, which names a value, and a body, a list of conditions after `if`. The value is defined when every condition in the body holds.

There are a few kinds of rule:

- a complete rule gives one value, such as `allow := true`
- a partial set rule collects values with `contains`, such as a set of reasons for a deny
- a partial object rule builds an object one key at a time
- a function takes arguments, like a function in other languages

Several rules with the same name act as alternatives: the value is defined if any of them succeeds. `default` gives the value to use when no rule succeeds. Without it, the result is undefined, and OPA returns no `result` at all. Undefined isn't the same as `false`, so a policy that answers yes or no should declare a default.

`some x in xs` loops over a collection, and `every` requires a condition to hold for all items. Hundreds of built-in functions handle text, dates, networks and tokens.

### Decisions

A decision can be any JSON value. Besides `true` or `false`, a rule can return a list of reasons, the fields a person may see, or a whole object. The software decides which path to ask for and how to act on the answer.

### Bundles and decision logs

In production, OPA usually downloads its policies and data as a bundle: a compressed archive of Rego files and `data.json` files, with a `.manifest` that gives its `revision` and the `roots` of `data` it owns. A bundle can be signed. If the signature doesn't match, OPA keeps the bundle it already has.

OPA can also record each decision with its input, result, a `decision_id` and the bundle revision, and upload the records to a log service. This shows later why someone was allowed or refused, and which version of the rules decided.

### Example

The document app at `example.org` keeps group permissions in `data`, and lets owners do anything with their own documents.

```rego
package docs.authz

default allow := false

# Role-based: a group grants actions
allow if {
	some group in data.users[input.user].groups
	input.action in data.groups[group].actions
}

# Attribute-based: owners can do anything with their documents
allow if {
	data.documents[input.resource].owner == input.user
}
```

With this data loaded:

```json
{
  "users": { "alice@example.org": { "groups": ["finance-editors"] } },
  "groups": { "finance-editors": { "actions": ["read", "edit"] } },
  "documents": { "budget-2027": { "owner": "bob@example.org" } }
}
```

The app asks at `POST /v1/data/docs/authz/allow` with this body:

```json
{ "input": { "user": "alice@example.org", "action": "edit", "resource": "budget-2027" } }
```

OPA answers `{"result": true}`. The first rule succeeds: Alice is in `finance-editors`, and that group may edit. The second rule fails, because Bob owns the document, but one success is enough. If she asked to `delete`, neither rule would succeed and the default would give `false`.

### What is left out

This section leaves out:

- most of the [Rego language](https://www.openpolicyagent.org/docs/policy-language), such as comprehensions, `else` and `with`
- [policy testing](https://www.openpolicyagent.org/docs/policy-testing), which runs Rego tests with `opa test`
- [partial evaluation](https://www.openpolicyagent.org/docs/rest-api#compile-api), which turns a policy into conditions for a database query
- [examples for RBAC, ABAC and other models](https://www.openpolicyagent.org/docs/comparisons/access-control-systems)
- [status reports](https://www.openpolicyagent.org/docs/management-status) and [discovery](https://www.openpolicyagent.org/docs/management-discovery), which let a control plane monitor and configure many OPAs

## Message flow

OPA usually runs next to the software that asks it, often as a sidecar. Two other services can take part: a bundle server that holds the policies and data, and a log service that collects decisions. OPA starts every exchange with them.

```mermaid
sequenceDiagram
  participant A as Document app
  participant O as OPA
  participant B as Bundle server
  participant L as Log service
  O->>B: GET bundle
  B-->>O: 200 bundle (revision 42)
  A->>O: POST /v1/data/docs/authz/allow
  O-->>A: 200 result true
  loop every few seconds
    O->>B: GET bundle, If-None-Match (ETag)
    B-->>O: 304 Not Modified
  end
  O->>L: POST /logs (gzipped decisions)
  L-->>O: 200 OK
```

The app's question and OPA's answer use the Data API. The bundle and log exchanges follow OPA's [management APIs](https://www.openpolicyagent.org/docs/management-bundles). The order shown is typical: OPA polls for bundles and uploads logs on its own timers, independently of the questions it answers.

### Before the first bundle arrives

Until a bundle has loaded, OPA has no rules, so questions may come back undefined. OPA's health endpoint can report whether bundles are ready, and it is common to wait for that before sending traffic. After that, OPA keeps working from memory if the bundle server goes down. It only misses updates.

### Keeping up to date

OPA asks for the bundle again on a schedule, sending the ETag of the version it has. If nothing has changed, the server answers `304` and nothing is downloaded. The server can also hold a request open until a new bundle exists, so changes arrive sooner. A new bundle replaces the old one all at once, so no decision sees half of each.

The flow leaves out the [Policy API](https://www.openpolicyagent.org/docs/rest-api#policy-api), which pushes rules directly instead of through bundles, and the [Query API](https://www.openpolicyagent.org/docs/rest-api#query-api) for ad hoc questions.
