# xAPI

The Experience API is a standard for recording what people do when they learn. Each activity is stored as a short statement, such as "Ana completed the safety course", in a system called a Learning Record Store.

- **Documentation:** [xAPI base standard](https://opensource.ieee.org/xapi/xapi-base-standard-documentation), the free open-source text
- **Publisher:** [IEEE](https://standards.ieee.org/ieee/9274.1.1/7321/), building on work by the Advanced Distributed Learning (ADL) Initiative
- **Version:** 2.0, published as IEEE 9274.1.1-2023 on 6 October 2023
- **License:** [Apache 2.0](https://opensource.ieee.org/xapi/xapi-base-standard-documentation/-/raw/main/LICENSE), which includes a royalty-free patent licence from the contributors

IEEE also sells the official edition, which it treats as the definitive reference. It [says](https://opensource.ieee.org/xapi/about) that it has tried to keep the free text the same, although that text still carries an "unapproved draft" notice.

## Purpose

People learn in many places: courses, simulations, mobile apps and at work. Each tool tends to keep its own records in its own format. xAPI gives them one way to describe a learning experience and one web API for sending and reading it, so the records can be collected and compared.

## When to use it

Use it to gather learning records from several tools, or to track learning that happens outside a course platform.

It records what happened and doesn't package or deliver courses. Verbs and activity types are identified by web-style addresses rather than chosen from one fixed list, so systems that exchange statements need to agree on which to use. Statements can identify people, so plan for privacy.

## Context

Learning tools send statements, and a Learning Record Store keeps them for reports and analysis. ADL created xAPI, and the work moved to IEEE in 2019. ADL's own [version 1.0.3](https://github.com/adlnet/xAPI-Spec) is still online, but is marked as old and points to 2.0.

It is often described as the [successor to SCORM](https://msi.dublincore.org/standards/xapi), an older standard for online courses.

## Data model

Everything centres on the `Statement`, which reads like a sentence: someone (the actor) did something (the verb) to something (the object). "Ana passed the safety quiz" is a statement. `Result` says how it went, and `Context` says in what circumstances.

```mermaid
classDiagram
  class Agent {
    name
    mbox
    account
  }
  class Verb {
    id
    display
  }
  class Activity {
    id
    definition
  }
  class Statement {
    id
    timestamp
    stored
    authority
  }
  class Result {
    score
    success
    completion
    duration
  }
  class Context {
    registration
    contextActivities
    contextAgents
    platform
  }
  class Attachment {
    usageType
    contentType
    length
    sha2
  }

  Agent "1" <-- Statement : actor
  Verb "1" <-- Statement : verb
  Activity "1" <-- Statement : object
  Statement --> "0..1" Result : result
  Statement --> "0..1" Context : context
  Statement --> "0..*" Attachment : attachments
```

The diagram shows the usual case. The actor can also be a `Group`, and the object can be something other than an activity.

### Who: agents and groups

An `Agent` is normally a person. A `Group` is several agents, such as a team that did an exercise together.

An agent has exactly one identifier, of one of four kinds:

- `mbox`: an email address
- `mbox_sha1sum`: a hash of the email address, which avoids sending the address itself
- `openid`: an OpenID address
- `account`: a user name in a given system, with that system's `homePage`

`name` doesn't identify anyone. If one tool identifies Ana by email and another by account, nothing in their statements shows that she is the same person, so agree on one identifier before you connect several tools.

### What happened: verbs and activities

A verb is identified by a web-style address, its `id`, and the word that people see is in `display`. The address carries the meaning, so `passed` in English and `aprobó` in Spanish can be the same verb. The standard has no list of verbs to choose from. It recommends reusing an existing one when it fits.

An `Activity` is the thing that someone interacted with. It can be a course, a quiz or a single question, but also a book, a meeting or a hike. It has an `id` too, and its optional `definition` adds a name, a description and a `type`. For a quiz question, the definition can also hold the kind of question, the options and the correct answer.

The object doesn't have to be an activity. In "Ben mentored Ana", it is an agent. It can also refer to an earlier statement, as in "Ben confirmed that Ana passed". Finally, it can be a `SubStatement`, a statement inside another one, which suits plans such as "Ana plans to sit the exam".

### How it went: results

`success` and `completion` are separate, because they answer different questions. Someone can finish a quiz (`completion` is true) and fail it (`success` is false).

In a `score`, `raw` is the mark as given, between `min` and `max`. `scaled` converts it to a number between -1 and 1, so that scores from different tests can be compared. `response` is the learner's answer to a question. `duration` is a length of time in ISO 8601 form, where `PT12M30S` means 12 minutes and 30 seconds.

### In what circumstances: context

A quiz is usually part of something larger. `contextActivities` links the statement to other activities in four ways. The 2.0 text only names them, so these meanings come from [version 1.0.3](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Data.md#2462-contextactivities-property):

- `parent`: the activity that the object is directly part of, such as the course that contains the quiz
- `grouping`: one with a looser link, such as the qualification that includes the course
- `category`: a label for the statement, often the set of xAPI rules that it follows
- `other`: anything else, such as the exam that someone is reading a book for

The `registration` is an identifier that ties together the statements about one run through an activity, usually by one learner. If Ana takes the course again next year, a new registration keeps the two runs apart. `contextAgents` and `contextGroups` name other people involved, such as an instructor. They are new in 2.0, and replace the older `instructor` and `team`.

### Time, trust and corrections

`timestamp` is when the event happened, and `stored` is when the Learning Record Store received it. They can be days apart, for example if a phone was offline. `authority` says who vouches for the statement. The store normally sets it from the login that was used, so a tool can't simply claim to be someone else.

Statements shouldn't be edited or deleted. To withdraw one, you send another that points to it with the verb `http://adlnet.gov/expapi/verbs/voided`, which is reserved for this. A voiding statement can't itself be voided.

### Example

A fictional learner passes a quiz at the end of a course:

```json
{
  "id": "6f1c2a52-8d0b-4c57-9a43-2f7be0c1d9aa",
  "actor": {
    "name": "Ana Example",
    "account": { "homePage": "https://lms.example.org", "name": "ana-17" }
  },
  "verb": { "id": "http://adlnet.gov/expapi/verbs/passed", "display": { "en": "passed", "es": "aprobó" } },
  "object": {
    "objectType": "Activity",
    "id": "https://courses.example.org/forklift-safety/quiz",
    "definition": { "name": { "en": "Forklift safety quiz" } }
  },
  "result": {
    "score": { "scaled": 0.85, "raw": 17, "min": 0, "max": 20 },
    "success": true, "completion": true, "duration": "PT12M30S"
  },
  "context": {
    "registration": "0b7e4d1c-53f2-4e0a-8c36-9d1f6a2b7e45",
    "contextActivities": { "parent": [{ "id": "https://courses.example.org/forklift-safety" }] }
  },
  "timestamp": "2026-03-04T10:15:30.000Z"
}
```

The actor is account `ana-17` on one learning platform. She passed the quiz with 17 out of 20, which is 0.85 on the common scale, in twelve and a half minutes. The quiz is part of the forklift safety course. Other statements about the same run through the course would carry the same `registration`. The store adds `stored` and `authority` when it receives the statement.

### What is left out

The tour covers the statement. The free text has one part for [tools that send and read data](https://opensource.ieee.org/xapi/xapi-base-standard-documentation/-/blob/main/9274.1.1%20xAPI%20Base%20Standard%20for%20Content.md) and one for [Learning Record Stores](https://opensource.ieee.org/xapi/xapi-base-standard-documentation/-/blob/main/9274.1.1%20xAPI%20Base%20Standard%20for%20LRSs.md). Other topics that they cover are:

- **Documents:** besides statements, a store can keep free-form documents about an agent, about an activity, or about one agent's progress in an activity, such as a bookmark. Unlike statements, these can be replaced and deleted.
- **Filters:** statements can be searched by person, verb, activity, time and more.
- **Quiz questions:** there are ten interaction types, such as `choice`, `matching` and `numeric`, each with its own format for answers.
- **Attachments and signatures:** a statement can carry files, such as a certificate, and can be digitally signed.
- **Extensions:** extra data can be added to a result, a context or an activity definition.

There are also [example statements](https://opensource.ieee.org/xapi/xapi-base-standard-examples).

## Message flow

Tools talk to a Learning Record Store over a web API. The quiz tool sends Ana's result, a reporting tool reads it, and the quiz tool later withdraws it because the quiz was marked wrongly.

```mermaid
sequenceDiagram
  participant Q as Quiz tool
  participant L as Learning Record Store
  participant R as Reporting tool
  Q->>L: POST /statements (Ana passed)
  L-->>Q: 200, list of statement ids
  R->>L: GET /statements?registration=...
  L-->>R: 200, statements and a "more" address
  loop until there is no "more"
    R->>L: GET the "more" address
    L-->>R: 200, next statements
  end
  Q->>L: POST /statements (voided, refers to the first)
  L-->>Q: 200, list of statement ids
  R->>L: GET /statements?registration=...
  L-->>R: 200, without the first statement
```

The standard defines each request and its answer. The order here is an example. Every request and answer also carries the version of xAPI, in the `X-Experience-API-Version` header.

### Sending safely

A phone may lose its connection before the answer arrives, and then the tool can't tell whether the statement was stored. If the tool gave the statement an `id`, it can simply send it again. The store never changes a statement that it already has. If a different statement arrives with the same `id`, the store should answer `409`.

The store can answer before the statement is ready to be read. A report made a moment later may therefore miss it. The `X-Experience-API-Consistent-Through` header says up to what time the results should be complete.

### Withdrawing a statement

The voiding statement doesn't delete anything. The store stops returning the first statement in ordinary searches, but still gives it to anyone who asks for it by its `id` with `voidedStatementId`. The voiding statement itself still shows up, so there is a record of the correction.

The flow leaves out signing in, for which the standard sets no single method, and the requests for [documents](#what-is-left-out). Those can be overwritten, so they use version checks to stop two tools from erasing each other's changes. The part for [Learning Record Stores](https://opensource.ieee.org/xapi/xapi-base-standard-documentation/-/blob/main/9274.1.1%20xAPI%20Base%20Standard%20for%20LRSs.md) has every request.
