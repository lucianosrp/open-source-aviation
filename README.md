# Open-source Aviation ✈️📈

A curated list of open-source aviation projects, tools and datasets.

[![Update Metadata](https://github.com/lucianosrp/open-source-aviation/actions/workflows/update-metadata.yaml/badge.svg)](https://github.com/lucianosrp/open-source-aviation/actions/workflows/update-metadata.yaml)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> [!NOTE]
> Still work-in-progress, feel free to fork and contribute!
> See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add an entry.

## Contents

* [Data](#data)
  * [ADS-B Data](#ads-b-data)
  * [Airport Data](#airport-data)
  * [Airport Ground Access](#airport-ground-access)
  * [Weather Data](#weather-data)
  * [AIXM](#aixm)
* [Software](#software)
  * [Tools and Libraries](#tools-and-libraries)
  * [OSINT](#osint)
  * [Sims](#sims)
* [Learning](#learning)
  * [Guide](#guide)
* [Other Lists](#other-lists)
* [Data Metadata](#data-metadata)

## Data

Datasets and data sources. Every `.csv` and `.dat` file linked below is tracked
in the [Data Metadata](#data-metadata) table, refreshed daily, so you can check
how current a file is before downloading it.

### ADS-B Data

* [ADS-B Exchange](https://www.adsbexchange.com/) - Community-driven ADS-B network, offers free sample data and freemium Rest APIs

### Airport Data

Airport, runway and navigation reference data. Five independent sources, listed
newest-maintained first.

#### [OurAirports.com](https://ourairports.com/)

Actively maintained and the most complete of the five. Updated daily.

* [ourairports.com](https://ourairports.com/) - Community-driven airport database which includes geo coordinates, airport names and more.
* [airports.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/airports.csv) - Raw CSV file of OurAirports.com, 78K+ airports
* [runways.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/runways.csv) - Runways information. Including length, width, altitude and more.
* [airport-frequencies.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/airport-frequencies.csv) - MHZ Airport Frequencies.
* [countries.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/countries.csv) - Additional Country data
* [regions.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/regions.csv) - Additional Region Data
* [navaids.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/navaids.csv) - Radio navigation aids, with frequency, type and associated airport.
* [airport-comments.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/airport-comments.csv) - Community comments

#### [logibook](https://logibook.dataint.net/en/countries)

* [logibook airports](https://logibook.dataint.net/en/countries) - Browsable reference over OurAirports data: per-airport runway & taxiway layout diagrams (rendered from OpenStreetMap), radio frequencies, runway dimensions/surface/heading, plus cross-links to the nearest ports, cities and trade zones by distance. Per-country roll-ups (e.g. [Cyprus](https://logibook.dataint.net/en/countries/cyprus/airports)) add World Bank air-transport indicators. 25 languages, no registration.

#### [aviowiki](https://aviowiki.com/)

* [free_airports.json.zip](https://exports.aviowiki.com/free_airports.json.zip) - 32K structured airport data

#### [WhatFliesWhere](https://whatflieswhere.com/data)

Flight counts for each airport with scheduled passenger flights, with locations
from OurAirports. A new version every quarter, each archived on
[Zenodo](https://doi.org/10.5281/zenodo.24569008) with a DOI.

* [airports.csv](https://raw.githubusercontent.com/whatflieswhere/airport-data/main/airports.csv) - 3,000+ airports with IATA and ICAO codes, coordinates, and each airport's destinations, countries served, airlines and weekly flights, counted from the flights airlines have on sale. CC BY 4.0.

#### [openflights.org](https://openflights.org/)

Wider coverage of airlines and routes than the others, but unmaintained.

* [airports.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/airports.dat) - Airport data, might be outdated
* [airports-extended.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/airports-extended.dat) - Airports, train stations and ferry terminals, including user contributions
* [airlines.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/airlines.dat) - Airline records with IATA/ICAO codes, callsigns and country.
* [routes.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/routes.dat) - Airline route pairs, including stops and equipment.

> [!IMPORTANT]
> The OpenFlights `.dat` exports have no header row and have not been updated
> upstream since 2019. Read them with explicit column names.

### Airport Ground Access

* [Airport-to-City-Centre Access Index](https://mubboo.flights/research/airport-city-access-index) - CC BY 4.0 [CSV data]
* (https://mubboo.flights/research/airport-city-access-index/data/mubboo-airport-city-access-index-2026.csv) for 60 cities in 39 countries, with public-transport times/fares, taxi figures, field-level sources and a data dictionary. Official material retrieved 26–27 September 2026; scheduled or stated times, not measured journeys or live schedules. Missing values remain explicit.

* [small-airports.csv](https://raw.githubusercontent.com/kova-media/small-airports/main/small-airports.csv) - Parking prices, terminal food, ticket counter cutoffs, airlines, routes and rental cars at 100 small U.S. airports, checked against each airport's own website in December 2026. CC BY 4.0; JSON also in the [repository](https://github.com/kova-media/small-airports).  



### Weather Data

* [NOAA's METAR](https://tgftp.nws.noaa.gov/data/observations/metar/stations/) - Up-to-date METARs, for a specific station you can add the {ICAO}.TXT at the end of the url (e.g. [EGLL](https://tgftp.nws.noaa.gov/data/observations/metar/stations/EGLL.TXT))
* [AVWX-Engine](https://github.com/avwx-rest/avwx-engine) - Aviation Weather parsing engine. METAR & TAF

### AIXM

[AIXM](https://aixm.aero/) is the ICAO/EUROCONTROL XML standard for exchanging
aeronautical information (airspaces, routes, procedures).

#### [delorean-aixm.io](https://delorean-aixm.io/)

* [delorean-aixm](https://github.com/3l-gee/delorean-aixm) - ETL tool to manage AIXM dataset with postgresql

## Software

### Tools and Libraries

* [traffic-viz](https://github.com/xoolive/traffic) - A toolbox for processing and analysing air traffic data
* [pitot](https://github.com/open-aviation/pitot) - A toolbox for aeronautic calculations
* [openap-top](https://github.com/junzis/openap-top) - Open flight trajectory optimizer built with non-linear optimal control method
* [aeronautical_charting](https://github.com/antoniolocandro/aeronautical_charting) - Stylesheets for aeronautical charting
* [qOLS](https://github.com/FLYGHT7/qOLS) - Qgis extension to create Obstacle Limitation Surfaces
* [jetway](https://github.com/adamf/jetway) - Open-source airline and GDS reservation messaging gateway

### OSINT

* [skytrack](https://github.com/ANG13T/skytrack) - A planespotting and aircraft OSINT tool made using Python
* [Tail Number Report](https://tailnumberreport.com/) - Free FAA registration + accident-count lookup by tail number, with a paid ($79) full report. Cross-matches NTSB records by manufacturer serial number, so an accident filed under a prior N-number still surfaces after a re-registration.

### Sims

* [FlightGear](https://www.flightgear.org/) - Open-source flight simulator
* [AirTrafficSim](https://github.com/HKUST-OCTAD-LAB/AirTrafficSim) - Web-based air traffic simulation and visualization platform for ATM research.

## Learning

### Guide

* [How to take Aerial Photographs of Hong Kong Disneyland](https://github.com/lincolnlychan/How-to-take-Aerial-Photographs-of-Hong-Kong-Disneyland) - Tutorial/Guide on How to take Aerial Photographs of Hong Kong Disneyland
* [Aircraft Flight Mechanics](https://www.aircraftflightmechanics.com/) - Guide on Aircraft Flight Mechanics

## Other Lists

* [awesome-air-traffic-control](https://github.com/arquicanedo/awesome-air-traffic-control) - Air traffic control simulators, radar clients, research platforms, data tools, and training material.
* [awesome-flying](https://github.com/bauidch/awesome-flying) - A curated list of flying/aviation tools

## Data Metadata

Generated table, **do not edit by hand**. Every `raw.githubusercontent.com` link
above ending in `.csv` or `.dat` is picked up automatically, so adding a dataset
to the lists above is all it takes to get it tracked here.

| column | meaning |
|:---|:---|
| `last_modified` | Author date (UTC) of the most recent upstream commit touching the file. |
| `row_count` | Data records, excluding the header row where the format has one. |
| `size` | Uncompressed size of the download. |

Refreshed daily by [`update-metadata.yaml`](.github/workflows/update-metadata.yaml);
to reproduce it locally see
[CONTRIBUTING.md](CONTRIBUTING.md#refreshing-the-metadata-table).

<!-- data-metadata:start -->
| name                                                                                                                      | last_modified       | row_count |     size |
|:--------------------------------------------------------------------------------------------------------------------------|:--------------------|----------:|---------:|
| [airport-comments.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/airport-comments.csv)       | 2026-12-31 02:53:16 |    16,485 |   4.5 MB |
| [airports.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/airports.csv)                       | 2026-12-31 02:53:16 |    86,638 |  12.2 MB |
| [runways.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/runways.csv)                         | 2026-12-31 02:53:16 |    49,971 |   3.9 MB |
| [airport-frequencies.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/airport-frequencies.csv) | 2026-12-29 02:53:15 |    30,428 |   1.2 MB |
| [regions.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/regions.csv)                         | 2026-12-16 02:53:15 |     3,989 | 474.1 KB |
| [airports.csv](https://raw.githubusercontent.com/whatflieswhere/airport-data/main/airports.csv)                           | 2026-11-26 18:51:46 |     3,095 | 408.7 KB |
| [navaids.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/navaids.csv)                         | 2026-10-16 01:53:13 |    11,008 |   1.5 MB |
| [countries.csv](https://raw.githubusercontent.com/davidmegginson/ourairports-data/main/countries.csv)                     | 2025-02-28 02:53:11 |       249 |  24.0 KB |
| [airports-extended.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/airports-extended.dat)         | 2019-05-13 11:54:02 |    12,668 |   1.6 MB |
| [airports.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/airports.dat)                           | 2019-05-13 11:54:02 |     7,698 |   1.1 MB |
| [airlines.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/airlines.dat)                           | 2017-02-02 11:32:12 |     6,162 | 387.6 KB |
| [routes.dat](https://raw.githubusercontent.com/jpatokal/openflights/master/data/routes.dat)                               | 2017-02-02 11:32:12 |    67,663 |   2.3 MB |
<!-- data-metadata:end -->

## License

Everything in this repository -- the curated list and the tooling under
`scripts/`, `tests/` and `.github/` -- is released under
[CC0-1.0](LICENSE), a public domain dedication. No attribution required.

Note that CC0 waives copyright but expressly does not license patent or
trademark rights, and is not OSI-approved.

Linked projects and datasets carry their own licences, check each before use.
