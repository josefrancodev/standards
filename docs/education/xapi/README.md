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

Everything centres on the `Statement`: an actor did something (the verb) to an object. `Result` and `Context` add detail, such as a score or the platform used.

```mermaid
classDiagram
  class Statement {
    id
    timestamp
    stored
    authority
  }
  class Agent {
    name
    mbox
    openid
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
  class Result {
    score
    success
    completion
    duration
  }
  class Context {
    registration
    platform
    language
    contextActivities
  }
  class Attachment {
    usageType
    contentType
    length
    sha2
  }

  Statement --> "1" Agent : actor
  Statement --> "1" Verb : verb
  Statement --> "1" Activity : object
  Statement --> "0..1" Result : result
  Statement --> "0..1" Context : context
  Statement --> "0..*" Attachment : attachments
```

The diagram shows a simple case. The actor can also be a `Group`, and the object can be an `Agent`, a `Group` or another statement. An `Agent` is identified by exactly one of `mbox`, `mbox_sha1sum`, `openid` or `account`. The diagram leaves out extensions, the details of quiz questions, and the API's separate documents for activity state and profiles.
