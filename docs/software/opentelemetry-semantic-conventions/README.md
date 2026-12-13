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

The conventions have no single data model. They are a catalogue of attributes, grouped by subject and applied to OpenTelemetry's signals. The diagram shows one example: an HTTP request from one service to another, as seen by the service that receives it.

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

  ClientSpan --> ServerSpan : parent of
  Resource --> ServerSpan : produces
  Resource --> Metric : produces
```

A resource is whatever produces the data, here the receiving service. A span records one operation, and the metric measures how long all such requests take. Because both use the same attribute names, you can go from a slow route on a chart to the individual requests behind it.

The relation labels are plain descriptions. The calling service has a resource of its own, which isn't drawn. Only a selection of stable attributes is shown, and the conventions for every other area are left out.
