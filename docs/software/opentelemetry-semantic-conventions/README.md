# OpenTelemetry semantic conventions

A shared set of names for the data that software reports about itself, such as traces, metrics and logs. For example, the method of an HTTP request is always recorded as `http.request.method`.

- **Documentation:** [Semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- **Publisher:** [OpenTelemetry](https://www.cncf.io/projects/opentelemetry/), a Cloud Native Computing Foundation project
- **Version:** 1.45.0, 2 November 2026
- **License:** [Apache 2.0](https://github.com/open-telemetry/semantic-conventions/blob/main/LICENSE)

## Purpose

If one service reports `status`, another `http_code` and a third `responseStatus`, nobody can search or chart them together. The conventions settle the names, units and meanings in advance, so data from different libraries, languages and teams fits together, and dashboards can be reused.

## When to use it

Use them whenever you add tracing, metrics or logs to software, even for your own custom data: check for an existing name before you invent one. Many OpenTelemetry libraries already apply them for you.

They only cover names and meanings. Sending the data is the job of [OTLP](https://opentelemetry.io/docs/specs/otlp/), OpenTelemetry's protocol, and storing or displaying it is up to your monitoring tools.

## Context

Library authors, development teams and monitoring suppliers use them. There are conventions for many areas, including HTTP, databases, messaging, cloud providers and feature flags.

Each part has its own [status](https://opentelemetry.io/docs/specs/otel/document-status/). Stable names are safe to build on, while those still in development can change between releases. The main HTTP conventions are stable.

## Data model

The conventions are a catalogue of names, so there is no single data model. The names are for attributes, which are key and value pairs such as `http.request.method` = `GET`. Attributes are attached to the traces, metrics and logs that software produces. The diagram shows one example, an HTTP request from one service to another, mostly as seen by the service that receives it.

```mermaid
classDiagram
  class Resource {
    service.name
    service.version
    service.instance.id
    telemetry.sdk.language
  }
  class ClientSpan["HTTP client span"] {
    http.request.method
    url.full
    server.address
    server.port
  }
  class ServerSpan["HTTP server span"] {
    http.request.method
    http.route
    http.response.status_code
    url.path
    error.type
  }
  class Metric["http.server.request.duration"] {
    http.request.method
    http.route
    http.response.status_code
    url.scheme
    error.type
  }
  class LogRecord["http.server.request.exception"] {
    exception.type
    exception.message
    exception.stacktrace
  }

  Resource --> Metric : produces
  Resource --> ServerSpan : produces
  Resource --> LogRecord : produces
  ClientSpan --> ServerSpan : parent of
  ServerSpan <-- LogRecord : recorded during
```

The box with `duration` in its name is a metric, and the one with `exception` is a log record. The relation labels are plain descriptions. The calling service has a resource of its own, which isn't drawn.

### Traces, metrics and logs

OpenTelemetry calls each type of data a signal. The three main ones are:

- A **trace** follows one request through all the services it touches. It is made of spans. A span is one operation with a name, a start and an end, and it can have a parent. The parent links form a tree, which shows where the time went.
- A **metric** is a measurement that is summed up over many events, such as the number of requests or how long they take. It is cheap to store and good for charts and alerts, but it can't show a single request.
- A **log** is a record of something at one moment. A log record with an event name is called an event, and has a defined set of attributes.

They are used together. A chart may show that a service became slow, a trace which call was slow, and a log what went wrong. Because the span and the metric use the same attribute names, you can go from a slow route on a chart to the requests behind it. A log record can carry the ID of the span it belongs to.

### Where the data comes from

A resource is whatever produces the data, such as one running copy of a service. Its attributes are the same for everything it sends, so they are recorded once instead of on every span.

`service.name` is the most important one, as tools use it to tell services apart. All copies of a service share the name, and `service.instance.id` separates them. Other resource attributes describe the surroundings, such as the host, container or cloud region.

### One request, two spans

When a shop's website calls its stock service over HTTP, both sides record a span. The caller's has the kind `CLIENT` and the receiver's has `SERVER`. They are two views of one request, and the difference in their durations is roughly the time spent on the network and waiting.

The two sides know different things, so their attributes differ. The client records `url.full`, the address it called. The server splits this into `url.scheme` and `url.path`, and adds `http.route`, the pattern that matched, such as `/items/{id}`.

`/items/1` and `/items/2` are different paths, but the same route. If a metric had an attribute with a different value for each item, it would be split into thousands of separate series, which is slow and costly. The number of distinct values is called cardinality. That is why the metric uses `http.route` and leaves out `url.path`, and why the route is also part of the span's name.

The two sides can also disagree about errors. A `404` marks the client's span as an error, because the caller didn't get what it asked for. The server's span isn't marked, because the server worked as it should. A `500` counts as an error on both.

### How an attribute is defined

Names are in lowercase and divided by dots into namespaces, from general to specific. In `http.response.status_code`, the namespace is `http.response`. Attributes that make sense in many areas have their own namespace, so `server.address` and `error.type` are used for databases as well as HTTP.

Each attribute has a type, a meaning and often a list of known values. A convention for a span, metric or event then picks the attributes it needs and gives each one a [requirement level](https://opentelemetry.io/docs/specs/semconv/general/attribute-requirement-level/):

- `Required`: always there, like `http.request.method`
- `Conditionally Required`: there when a condition is met, like `error.type` when the request failed
- `Recommended`: there by default, but can be turned off
- `Opt-In`: only there if you ask for it, often because it is costly or sensitive, like the request headers

The same attribute can have different levels in different places. For example, `url.scheme` is required on the server span and opt-in on the client span.

Attributes also have a stability of their own, separate from the level. In the diagram, every attribute is stable, but the exception event that uses three of them is still in development.

### Example

The conventions don't define a file format. This is how a server span looks in the JSON form of [OTLP](https://opentelemetry.io/docs/specs/otlp/), for a fictional service that failed to answer:

```json
{ "resourceSpans": [{
  "resource": { "attributes": [
    { "key": "service.name", "value": { "stringValue": "tides-api" } },
    { "key": "service.version", "value": { "stringValue": "4.1.0" } }
  ] },
  "scopeSpans": [{
    "scope": { "name": "org.example.http-server" },
    "spans": [{
      "traceId": "8f2c61d0a94b4e7fb3d5e6a7c8091b2d",
      "spanId": "51e0c7a2b94d3f68",
      "parentSpanId": "a7d3390fc2e84b15",
      "name": "GET /harbours/{id}/tides",
      "kind": 2,
      "startTimeUnixNano": "1796292000000000000",
      "endTimeUnixNano": "1796292002150000000",
      "attributes": [
        { "key": "http.request.method", "value": { "stringValue": "GET" } },
        { "key": "http.route", "value": { "stringValue": "/harbours/{id}/tides" } },
        { "key": "url.scheme", "value": { "stringValue": "https" } },
        { "key": "url.path", "value": { "stringValue": "/harbours/42/tides" } },
        { "key": "http.response.status_code", "value": { "intValue": "503" } },
        { "key": "error.type", "value": { "stringValue": "503" } }
      ],
      "status": { "code": 2 }
    }]
  }]
}] }
```

The resource says that this comes from version 4.1.0 of `tides-api`. `kind` 2 means a server span, and `status` code 2 means an error. The request for harbour 42 took 2.15 seconds and ended with a `503`. The caller's span has the ID in `parentSpanId`, and both share the `traceId`. The name uses the route, so requests for all harbours can be grouped.

The scope is the library that recorded the span. The names inside `attributes` and `resource` come from the semantic conventions. The structure around them comes from OTLP.

### What is left out

Only the main attributes for HTTP are shown. The pages for [HTTP spans](https://opentelemetry.io/docs/specs/semconv/http/http-spans/) and [HTTP metrics](https://opentelemetry.io/docs/specs/semconv/http/http-metrics/) have the rest, and the [attribute registry](https://opentelemetry.io/docs/specs/semconv/registry/attributes/) lists every attribute. The other areas follow the same approach:

- **[Databases](https://opentelemetry.io/docs/specs/semconv/db/):** queries and other calls, with extra pages for products such as PostgreSQL and MongoDB.
- **[Messaging](https://opentelemetry.io/docs/specs/semconv/messaging/):** sending and processing messages through systems such as Kafka and RabbitMQ.
- **[Remote procedure calls](https://opentelemetry.io/docs/specs/semconv/rpc/):** calls through gRPC and similar systems.
- **[Resources](https://opentelemetry.io/docs/specs/semconv/resource/):** services, hosts, containers, Kubernetes, cloud providers and devices.
- **[System](https://opentelemetry.io/docs/specs/semconv/system/) and [runtime](https://opentelemetry.io/docs/specs/semconv/runtime/) metrics:** processor and memory use, and figures from runtimes such as the JVM and Node.js.
- **[Functions](https://opentelemetry.io/docs/specs/semconv/faas/) and [cloud services](https://opentelemetry.io/docs/specs/semconv/cloud-providers/):** serverless functions, and calls made through the AWS SDK.
- **[CI/CD](https://opentelemetry.io/docs/specs/semconv/cicd/):** build and deployment pipelines.
- **[Feature flags](https://opentelemetry.io/docs/specs/semconv/feature-flags/):** which variant of a feature was used.
- **Generative AI:** these conventions have moved to [a separate repository](https://github.com/open-telemetry/semantic-conventions-genai).

There is a further signal for [profiles](https://opentelemetry.io/docs/specs/semconv/general/profiles/), which record where a program spends its processing time. It is still in development.
