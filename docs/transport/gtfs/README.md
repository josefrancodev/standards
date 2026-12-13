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

A timetable on a bus stop answers one question: when does the next bus leave? GTFS stores the pieces behind that answer in separate tables: the lines, the journeys made along them, the places served and the days of operation. Each box below is a file, and each field is a column.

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
    block_id
  }
  class calendar["calendar.txt"] {
    service_id
    monday ... sunday
    start_date
    end_date
  }
  class calendar_dates["calendar_dates.txt"] {
    date
    exception_type
  }
  class shapes["shapes.txt"] {
    shape_id
    shape_pt_lat
    shape_pt_lon
    shape_pt_sequence
  }
  class frequencies["frequencies.txt"] {
    start_time
    end_time
    headway_secs
  }
  class stop_times["stop_times.txt"] {
    stop_sequence
    arrival_time
    departure_time
    pickup_type
  }
  class stops["stops.txt"] {
    stop_id
    stop_name
    location_type
    parent_station
  }

  agency "1" <-- "*" routes : agency_id
  routes "1" <-- "*" trips : route_id
  trips "*" --> "0..1" calendar : service_id
  calendar "0..1" <-- "*" calendar_dates : service_id
  trips "*" --> "0..1" shapes : shape_id
  trips "1" <-- "*" frequencies : trip_id
  trips "1" <-- "*" stop_times : trip_id
  stop_times "*" --> "0..1" stops : stop_id
```

The labels are the columns that link the files. The specification doesn't state cardinalities, so the ones shown are inferred from the keys of each file.

### Agencies and routes

An agency is the operator or brand that passengers know. Its `agency_timezone` matters more than it seems, because every time in the timetable is in that time zone, even for a stop in another one.

A route is a service presented to the public under one name, such as bus 7 or the Green line. It needs a `route_short_name`, a `route_long_name` or both. The `route_type` is a number for the kind of vehicle, for example `0` for tram, `1` for metro, `2` for rail, `3` for bus and `4` for ferry.

A route says nothing about where the vehicle goes. "Bus 7" may have short runs, detours and two directions, so the stops and times belong to its trips.

### Trips and stop times

A trip is one journey by one vehicle along a route, such as the 08:15 bus 7 to the harbour. The 08:30 bus is another trip. `trip_headsign` is the destination shown on the front of the vehicle, and `direction_id` separates the two directions when a timetable is printed. Trips that share a `block_id` are run by the same vehicle, one after another.

`stop_times.txt` is usually the largest file, with one row for each call at a stop. `stop_sequence` puts the calls in order. The numbers must increase, but they can have gaps. `pickup_type` and `drop_off_type` cover special cases, such as a stop where passengers can only get off, or one where they must phone ahead.

Times can go past 24:00. A trip that leaves at 23:50 on Friday and arrives after midnight gets an arrival of `24:05:00`, because it still belongs to Friday's service day. Without this rule, its times would appear to run backwards.

Some services run "every 10 minutes" instead of at published times. For these, `frequencies.txt` gives the gap between departures (`headway_secs`) during part of the day. The trip's stop times then only show how long it takes to get from one stop to the next.

### Days of service

Many trips run on the same days, so the days are described once and given a `service_id`. In `calendar.txt`, a service has a yes or no for each weekday and a period in which it applies. A typical feed has one service for weekdays and others for Saturdays and Sundays.

`calendar_dates.txt` holds the exceptions. An `exception_type` of `1` adds a date and `2` removes it. On a public holiday, for example, the weekday service is removed and the Sunday service is added. A feed can also leave out `calendar.txt` and list every date here, which suits services with no weekly pattern. This is why the diagram allows a trip with no row in `calendar.txt`.

### Stops and stations

`stops.txt` describes more than stops. The `location_type` says what each row is:

- `0` or empty: a stop or platform, where passengers board
- `1`: a station, which groups platforms
- `2`: an entrance or exit
- `3`: a generic node, which is a point inside a station used to describe walking routes
- `4`: a boarding area, which is a specific spot on a platform

The `parent_station` column links these rows into a tree, with platforms and entrances under their station. Vehicles call at platforms, so `stop_times.txt` can't refer to a station. Two sides of a street are normally two stops, each with its own coordinates.

### Paths on the map

A shape is the line that a vehicle follows, stored as one row per point and ordered by `shape_pt_sequence`. It is used to draw the route on a map. Without one, an app can only join the stops with straight lines. Many trips can share a shape.

### Example

These are parts of four files for a fictional bus that crosses midnight:

```csv
# routes.txt
route_id,agency_id,route_short_name,route_type
R7,CITY,7,3

# trips.txt
route_id,service_id,trip_id,trip_headsign,direction_id
R7,WEEKDAY,R7-2350,Harbour,0

# stop_times.txt
trip_id,arrival_time,departure_time,stop_id,stop_sequence
R7-2350,23:50:00,23:50:00,OLD-TOWN,1
R7-2350,23:58:00,23:59:00,STATION-B,2
R7-2350,24:05:00,24:05:00,HARBOUR,3

# calendar_dates.txt
service_id,date,exception_type
WEEKDAY,20261225,2
```

The lines that start with `#` only mark where each file begins, and aren't part of the format. Trip `R7-2350` is one late journey on bus 7 (`route_type` 3). It waits a minute at platform B of the station, and reaches the harbour at five past midnight. It runs on the days of the `WEEKDAY` service, which would be defined in `calendar.txt`. Christmas Day 2026 is a Friday, so the last file takes that date out.

### What is left out

The diagram and tour cover the basic timetable. The [reference](https://gtfs.org/documentation/schedule/reference/) also describes:

- **Fares:** there are two separate systems. The older one uses [`fare_attributes.txt`](https://gtfs.org/documentation/schedule/reference/#fare_attributestxt) and `fare_rules.txt`. The newer one starts with [`fare_products.txt`](https://gtfs.org/documentation/schedule/reference/#fare_productstxt) and prices each leg of a journey.
- **Connections:** [`transfers.txt`](https://gtfs.org/documentation/schedule/reference/#transferstxt) sets rules for changing between services, such as a minimum time or a vehicle that waits.
- **Inside stations:** [`pathways.txt`](https://gtfs.org/documentation/schedule/reference/#pathwaystxt) and `levels.txt` describe stairs, lifts and floors.
- **On-demand services:** [`booking_rules.txt`](https://gtfs.org/documentation/schedule/reference/#booking_rulestxt), `location_groups.txt` and `locations.geojson` describe transport that passengers request. A stop time can then refer to a zone or a group of stops, which is why its link to `stops.txt` is optional.
- **About the dataset:** there are files for translations, credits, licences and the publisher.
