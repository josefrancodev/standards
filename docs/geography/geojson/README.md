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

GeoJSON separates a thing from its shape. A `Feature` is the thing, such as a park or a bus stop, and its `geometry` says where it is. A `FeatureCollection` is a list of features. Every object has a `type` that says which of the nine kinds it is.

```mermaid
classDiagram
  direction LR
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
    coordinates: one position
  }
  class LineString {
    coordinates: list of positions
  }
  class Polygon {
    coordinates: list of rings
  }
  class MultiPoint {
    coordinates: list of points
  }
  class MultiLineString {
    coordinates: list of lines
  }
  class MultiPolygon {
    coordinates: list of polygons
  }
  class GeometryCollection {
    geometries
  }

  FeatureCollection --> "0..*" Feature : features
  Feature --> "0..1" Geometry : geometry
  Geometry <|-- Point
  Geometry <|-- LineString
  Geometry <|-- Polygon
  Geometry <|-- MultiPoint
  Geometry <|-- MultiLineString
  Geometry <|-- MultiPolygon
  Geometry <|-- GeometryCollection
```

`Geometry` is the name of the group. The `type` in a file is always one of the seven on the right.

### Features and their properties

A feature must have both `geometry` and `properties`, but either can be `null`. A null geometry means that the thing has no known place, such as a shop whose address hasn't been looked up yet.

`properties` holds the facts about the thing, under any names you choose. The standard doesn't define any, so two files can use `name` and `title` for the same fact. If the thing has an identifier, it goes in `id`, next to `properties` and not inside it.

### Positions

A position is an array of numbers: longitude, latitude and, optionally, height in metres. The height is measured from the WGS 84 ellipsoid, a smooth model of the Earth, so it isn't quite the height above sea level.

Longitude comes first, which is the opposite of the usual spoken order. If the two are swapped, the file often still looks valid, but the shape lands somewhere else. A latitude can't be above 90 or below -90, so a second number outside that range points to a swap.

The number of decimals says nothing about accuracy. Six decimals are already about 10 centimetres, and more of them only make the file larger.

### Shapes

A `Point` is one position. A `LineString` is a path with two or more.

A `Polygon` is a list of rings. A ring is a closed line, so its last position repeats the first, and a triangle needs four positions. The first ring is the outside edge, and any others are holes. This is why even a simple polygon has three levels of brackets.

The direction of a ring matters too. Seen with north at the top, the outside edge runs anticlockwise and holes run clockwise. The 2008 version of GeoJSON didn't mention this, so older files may differ, and the standard asks readers not to reject them.

The `Multi` types describe one thing made of several separate parts, such as a country with islands. Several things, each with its own facts, need a `FeatureCollection` instead. A `GeometryCollection` mixes different kinds of shape in one geometry. The standard recommends using it only when a `Multi` type won't do, and not nesting one in another.

### Example

This is a complete file, for a fictional park with a pond and a gate:

```json
{
  "type": "FeatureCollection",
  "bbox": [10.0, 50.0, 10.004, 50.002],
  "features": [
    {
      "type": "Feature",
      "id": "park-1",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [[10.0, 50.0], [10.004, 50.0], [10.004, 50.002], [10.0, 50.002], [10.0, 50.0]],
          [[10.001, 50.0005], [10.001, 50.001], [10.002, 50.001], [10.002, 50.0005], [10.001, 50.0005]]
        ]
      },
      "properties": { "name": "Linden Park", "opens": "08:00" }
    },
    {
      "type": "Feature",
      "id": "gate-1",
      "geometry": { "type": "Point", "coordinates": [10.0, 50.001] },
      "properties": { "name": "West gate", "park": "park-1" }
    }
  ]
}
```

The park is a polygon with two rings. The first starts at the south-west corner and goes east, so it runs anticlockwise. The second is the pond, cut out as a hole, and it starts by going north, so it runs clockwise. The gate is a point on the western edge. Its `park` property refers to the park, but this is our own convention, because GeoJSON has no way to link features.

The optional `bbox` gives the limits of the area: west, south, east and north.

### What is left out

The tour mentions all nine types, but not every rule. These parts of [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946.html) are worth reading before you write software:

- **The 180th meridian:** shapes that cross it should be [cut in two](https://www.rfc-editor.org/rfc/rfc7946.html#section-3.1.9), and a [`bbox`](https://www.rfc-editor.org/rfc/rfc7946.html#section-5.2) that crosses it has a west value larger than its east value.
- **Extra members:** a file can carry [members of its own](https://www.rfc-editor.org/rfc/rfc7946.html#section-6.1), but other software may ignore them. New values of `type` aren't allowed.
- **Changes since 2008:** an [appendix](https://www.rfc-editor.org/rfc/rfc7946.html#appendix-B) lists them. The main one is that the `crs` member, which chose another coordinate system, is gone.
