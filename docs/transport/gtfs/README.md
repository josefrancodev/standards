# GTFS Schedule

The schedule part of the General Transit Feed Specification, a format for public transport timetables. A dataset is a set of files, mostly comma-separated tables, that describe stops, routes and times.

- **Documentation:** [GTFS Schedule reference](https://gtfs.org/documentation/schedule/reference/)
- **Publisher:** [MobilityData](https://mobilitydata.org/) and the GTFS community, in a [repository owned by Google](https://github.com/google/transit)
- **Version:** revised 26 November 2026. It has no version numbers
- **License:** [Apache 2.0](https://github.com/google/transit/blob/master/LICENSE) for the specification repository, which includes a royalty-free patent licence from contributors. The documentation site is under [CC BY 3.0](https://gtfs.org/about/)

## Purpose

Passengers want to plan a trip without visiting the website of every transport company. GTFS Schedule gives operators one way to publish their timetables, so that journey planners and other apps can read them all.

## When to use it

Use it to publish the planned services of a public transport network, or to build an app that uses them. Fares, station layouts and on-demand services can be included too.

It only describes what is planned. For live information, such as delays, use its companion, [GTFS Realtime](https://gtfs.org/documentation/realtime/reference/).

## Context

It began as a collaboration between Google and TriMet, the transport agency of Portland, Oregon, to bring timetables into Google Maps. The project says that [thousands of public transport providers](https://github.com/google/transit) now use it.

One of its optional files, `locations.geojson`, uses [GeoJSON](../../geography/geojson/README.md) to describe the areas served by on-demand transport.

## Data model

Each box is a file, and each field is a column. A route, such as a bus line, has many trips. A trip is one journey along the route, and `stop_times.txt` lists when it calls at each stop. The `service_id` of a trip says on which days it runs.

```mermaid
classDiagram
  class agency["agency.txt"] {
    agency_id
    agency_name
    agency_timezone
  }
  class routes["routes.txt"] {
    route_id
    route_short_name
    route_type
  }
  class trips["trips.txt"] {
    trip_id
    trip_headsign
    direction_id
  }
  class calendar["calendar.txt"] {
    service_id
    monday ... sunday
    start_date
    end_date
  }
  class shapes["shapes.txt"] {
    shape_id
    shape_pt_lat
    shape_pt_lon
    shape_pt_sequence
  }
  class stop_times["stop_times.txt"] {
    stop_sequence
    arrival_time
    departure_time
  }
  class stops["stops.txt"] {
    stop_id
    stop_name
    stop_lat
    stop_lon
  }

  agency "1" <-- "*" routes : agency_id
  routes "1" <-- "*" trips : route_id
  trips "1" <-- "*" stop_times : trip_id
  trips "*" --> "1" calendar : service_id
  trips "*" --> "0..1" shapes : shape_id
  stop_times "*" --> "0..1" stops : stop_id
```

The specification doesn't state cardinalities, so the ones shown are inferred from the keys of each file. The labels are the columns that link the files. A shape is made of several rows in `shapes.txt`, one per point. The diagram leaves out the files for fares, transfers, station paths and on-demand services, and `calendar_dates.txt`, which lists exceptions to the regular days and can also replace `calendar.txt`.
