# GeoJSON

A JSON format for places and shapes on a map. It can describe a point, a line or an area, together with any facts about it.

- **Documentation:** [RFC 7946](https://www.rfc-editor.org/info/rfc7946)
- **Publisher:** Internet Engineering Task Force (IETF)
- **Version:** RFC 7946, August 2016. It has no separate version number
- **License:** [IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/): free to copy and distribute unmodified. They grant no patent rights, and a web search found no patent claims against RFC 7946

## Purpose

Web applications often need to pass locations and shapes around, such as a shop, a cycle route or a city boundary. GeoJSON describes them in plain JSON, so any language that reads JSON can read the data, and mapping tools that support it know how to draw it.

## When to use it

Use it to send geographic data to a web map, return it from an API, or store small datasets as readable files.

All coordinates use the same reference system, WGS 84, in decimal degrees, so it doesn't suit data that must stay in a local or national system. It also doesn't define how a shape should be drawn. Watch the order of coordinates: longitude comes first, then latitude.

## Context

Mapping tools and public data services use it. [GitHub](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files) shows GeoJSON files as maps, and the United States Geological Survey publishes [earthquake feeds](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php) in it.

Other standards build on it: [GTFS Schedule](../../transport/gtfs/README.md) uses a GeoJSON file for the areas served by on-demand transport.

## Data model

A `Feature` is a thing on the map. Its `geometry` says where it is, and its `properties` hold any other facts, under whatever names you choose. A `FeatureCollection` is a list of features.

```mermaid
classDiagram
  class FeatureCollection {
    type
    features
  }
  class Feature {
    type
    id
    geometry
    properties
  }
  class Geometry {
    type
  }
  class Point {
    coordinates
  }
  class LineString {
    coordinates
  }
  class Polygon {
    coordinates
  }
  class GeometryCollection {
    geometries
  }

  FeatureCollection --> "0..*" Feature : features
  Feature --> "0..1" Geometry : geometry
  Geometry <|-- Point
  Geometry <|-- LineString
  Geometry <|-- Polygon
  Geometry <|-- GeometryCollection
```

A feature without a location still has a `geometry`, set to `null`. The diagram leaves out `MultiPoint`, `MultiLineString` and `MultiPolygon`, which hold several shapes of one kind, and the optional `bbox`, which gives the limits of the area covered. A `GeometryCollection` holds a list of other geometries, but that link isn't drawn.
