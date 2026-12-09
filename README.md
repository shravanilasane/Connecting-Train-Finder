# Connecting Train Finder: Connecting Railway Route Recommendation System

*Tech stack: Python, Flask, SQLite, HTML5, CSS3, JavaScript, REST APIs*

A Flask web app that finds **connecting train routes** across the Indian rail network when no suitable direct train exists. It minimises the number of train changes and rejects any transfer a passenger could not actually catch.

> **Data warning.** The bundled dataset is **SAMPLE data**: station codes/names are real, but train numbers (`9xxxx`), names, timings and distances are invented. The UI shows a banner and a "Sample data" badge on every route. No live status or seat availability is shown anywhere.

## Project summary (resume mapping)
| Resume bullet | Where it lives |
|---|---|
| Web application that finds direct and connecting routes from timetable data | `app.py`, `services/route_finder.py`; direct trains are the zero-change case of the same search |
| Fewer train changes first, with transfer-time, schedule and operating-day validation | `RouteFinder.search` (rounds by train count, `MIN_TRANSFER_MINUTES`, `MAX_WAIT_MINUTES`, weekday check in `_departures`); tests in `tests/test_routes.py` |
| SQLite database for trains, stations, stops and operating days, with CSV import | `database/schema.sql`; `python -m services.train_service --import-csv your_trains.csv --stations your_stations.json` |
| Responsive HTML/CSS/JS interface integrated with Flask, REST APIs | `templates/`, `static/`; `/api/search`, `/api/stations`, `/api/train/<n>`, `/api/health` |

CSV format (one row per stop): `train_number,train_name,sequence,station_code,arrival,departure,arrival_day,departure_day,distance_km,operating_days` with `HH:MM` times and operating days as `DAILY` or `MON;WED;FRI`. Rows are validated on import (unknown stations, bad times). Imported data is **not** marked verified unless you pass `--verified`, so the UI keeps its sample-data warning.

Be accurate when presenting this: the bundled timetable is sample data, and no live railway API has been called (see section 8).

## 1. Problem statement
Passengers travelling between two stations often find no direct train. Finding a workable two- or three-train journey by hand means checking timetables station by station, and it is easy to pick a connection that is missed by minutes. This project automates the search and validates every transfer against real timetable arithmetic.

## 2. Objectives
1. Search direct trains first, then connecting routes (one or more interchanges).
2. Rank by **fewest train changes**, then earliest arrival, shortest duration, least waiting (configurable).
3. Validate timing: minimum transfer time, maximum wait, overnight trains, operating days, train direction.
4. Keep route-finding independent of Flask and of the data source, so real data can replace the sample data.

## 3. Features
Autocomplete by name, city or code · swap button · input validation · direct and connecting results · route timeline · sorting (recommended, fewest changes, earliest arrival, shortest journey, least waiting) · "Connections we rejected" panel (insufficient transfer time) · "train does not run on this date" notice · no-result and error states · JSON API · health endpoint · mobile layout.

## 4. Technologies
Python 3.10+, Flask, SQLite (schema is PostgreSQL-friendly), HTML/CSS/vanilla JavaScript (no Bootstrap, so it works offline), `python-dotenv`, `requests`, `unittest`.

## 5. Architecture
```
Browser ──GET /, /results──▶ app.py (validation, templates, JSON)
                                 │
                       services/train_service.py   (SQLite, import, station lookup)
                                 │ builds in-memory timetable
                       services/route_finder.py    (pure algorithm, no Flask/DB)
services/api_service.py  (optional external API client + CSV converter)
```
| File | Purpose |
|---|---|
| `app.py` | Flask routes: `/`, `/results`, `/api/stations`, `/api/search`, `/api/train/<n>`, `/api/health` |
| `config.py` | Settings from environment / `.env` (transfer buffer, limits, ranking order, API key) |
| `services/route_finder.py` | The search algorithm, ranking and JSON-ready output |
| `services/train_service.py` | DB build/import (`--rebuild`), station resolution, train detail, search facade |
| `services/api_service.py` | Optional provider client (Bearer key from env) and data.gov.in-style CSV converter |
| `database/schema.sql` | Tables, foreign keys, indexes |
| `data/` | `stations.json`, `sample_trains.csv` (source of truth for sample data), `trains.json` (generated export), `dataset_meta.json` |
| `templates/`, `static/` | UI |
| `tests/` | 24 tests |

## 6. Database design
`stations(station_id, station_code UNIQUE, station_name, city, state)` ·
`trains(train_id, train_number UNIQUE, train_name, source_station FK, destination_station FK, is_sample, data_source)` ·
`train_stops(stop_id, train_id FK, station_id FK, sequence_number, arrival_time, departure_time, arrival_day_offset, departure_day_offset, distance)` with `UNIQUE(train_id, sequence_number)` and `UNIQUE(train_id, station_id)` ·
`train_operating_days(train_id FK, day_of_week 0=Mon..6)` · `meta(key, value)`.
Indexes on `train_stops(station_id)` and `(train_id, sequence_number)`. Times are `HH:MM` text plus a day offset, so overnight trains are exact.
*Operating days mean the weekday the train **starts** its journey* (as on Indian Railways).

## 7. Algorithm
Ordinary BFS over stations cannot count changes correctly, because riding through ten stations on one train is **zero** changes. So the search is **round-based, one round per train ridden** (RAPTOR-style, which is the BFS idea applied to trains instead of stations):

1. Round 1: every train leaving the source on the journey date, and every station it reaches. Reaching the destination = a **direct** route.
2. Round k+1: from each label (station + exact arrival time) board any other train that departs within `[arrival + MIN_TRANSFER, arrival + MAX_WAIT]` and ride to any later stop.
3. The first round that reaches the destination has the fewest changes; later rounds add alternatives up to `MAX_CHANGES`.

Validation and pruning built in:
* **Time-dependent**: every time is absolute minutes from midnight of the journey date. A train that started yesterday, or crosses midnight, is handled by iterating its possible start dates and checking the weekday of each.
* **Direction**: stops are an ordered list; you can only alight at later stops.
* **No circular routes**: a route may not revisit any station, including stations a train merely passes through.
* **Pointless-change pruning**: if the previous train already reaches a station no later, changing there is dropped.
* **Hop lower bound**: a reverse search from the destination gives the minimum trains still needed from any station; labels that cannot finish within the limit are discarded.
* **Beam**: at most `BEAM_WIDTH` best labels per station per round; duplicate routes removed.

**Complexity.** With `k = MAX_CHANGES + 1` rounds, `B` beam width, `N` stations with labels, `D` departures inside a wait window at a station and `S` average stops per train: about **O(k · N · B · D · S)** time and O(N · B · k) labels. The beam and the hop bound keep this small; without them the search is exponential in `k`. Because the beam is a heuristic, a very unusual route can in principle be dropped on very large networks; raise `BEAM_WIDTH` to trade speed for completeness.

**Ranking.** Primary key is always changes, then `RANKING_ORDER` (default: earliest arrival, shortest duration, least waiting). Change it in `.env`.

## 8. API integration (verified vs. not verified)
I checked public documentation only. No live calls were made, because no API key is available in this environment.

| Source | What the documentation says | Status for this project |
|---|---|---|
| **RailRadar** (`railradar.in/docs`) | REST base `https://api.railradar.in/v1`; `Authorization: Bearer <key>`; `GET /trains/{number}` returns a schedule; keys generated from an account. | Client written in `api_service.py` (disabled by default). Response field mapping is **not** implemented because I did not see a full response. Check their docs for rate limits and permitted use. |
| **Indian Rail API** (`indianrailapi.com`) | Needs a registered API key. | Not integrated: I found no authoritative endpoint documentation to rely on. |
| **data.gov.in** "Indian Railways Train Time Table" | Open dataset; CSV columns described as train no, name, stop number (ISL), station code/name, arrival, departure, distance. | `convert_isl_csv()` converts that layout. **Gaps:** no operating days (you must pass `--days`), no day offsets (inferred from time rollover), no city/state. Check the dataset's licence and **age** on the portal; the catalogue page is old and may be outdated. |
| **Kaggle** railway datasets | Several community scrapes exist (one describes an IRCTC scrape from Oct 2023). | Not integrated. Check each dataset's licence and freshness; scraped IRCTC data may have terms-of-use limits. |
| **Indian Railways / NTES** | Official source; a 2015 community thread says access needs a licence. | Not integrated. |

Configure a provider key: copy `.env.example` to `.env`, set `USE_EXTERNAL_API=true`, `RAIL_API_BASE_URL`, `RAIL_API_KEY`. Never commit `.env`. `/api/health` reports whether the client is configured.

To switch to real data: convert to `data/sample_trains.csv` + `data/stations.json`, set `"is_sample": false` in `data/dataset_meta.json` **only for data you verified**, then `python -m services.train_service --rebuild`.

## 9. Installation (VS Code terminal)
Windows (PowerShell):
```
cd connecting-train-finder
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python -m services.train_service --rebuild
python app.py
```
macOS / Linux:
```
cd connecting-train-finder
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m services.train_service --rebuild
python app.py
```
Open http://127.0.0.1:5000. Run tests: `python -m unittest discover -s tests -v`.
Git: `git init`, `git add .`, `git commit -m "Connecting Train Finder"`, then push to a new GitHub repo.

## 10. Sample searches and expected results
Dates below: 2026-11-16 is a Monday, 2026-11-17 a Tuesday (the sample train 90007 runs Mon/Wed/Fri). The home page also links ready-made searches for the next Monday.

| # | Scenario | Search | Expected |
|---|---|---|---|
| 1 | Direct | Pune → Solapur | 5 direct trains (90002/3/4/8/14) |
| 2,3 | One change, several routes | Mumbai → Solapur | Best: 90001 + 90002 via Pune, 45 min wait, 7h30; 5 more 1-change routes; one 3-change route (Route B) last |
| 4 | Two changes | Mumbai → Chennai | 90001 + 90008 + 90007, arrives 09:20 next day |
| 5 | Insufficient time | Mumbai → Solapur | 90001→90003 rejected (10 min < 15) |
| 6 | Departs before arrival | Mumbai → Solapur | 90001→90004 rejected (leaves 20 min before arrival) |
| 7 | No route | Chennai → Mumbai | "No route found" (network is one-way here) |
| 8 | Bad station | "Atlantis" | HTTP 404 `station_not_found` with suggestions |
| 9 | Same stations | Pune → Pune Junction | HTTP 400 |
| 10 | Overnight | Mumbai → Pune | 90005, arrives 02:10 next day, duration 4h10 |
| 11 | Not running | Hyderabad → Chennai on Tue | No route; notice "runs Mon, Wed, Fri" |
| 12 | Circular | all station pairs | no route repeats a station (tested exhaustively) |
| 13 | Shared interchange | Mumbai → Solapur | several routes all changing at Pune |
| – | Exact buffer | Solapur → Chennai | 90006 + 90007 with exactly 15 min is **accepted** |

## 11. Screenshots
Add your own here after running the app (home page, results with timeline, rejected-connections panel, mobile view).

## 12. Limitations
Timetable only (no delays, cancellations, fares or seat availability) · sample dataset is tiny and invented · one source→destination station pair (no "any Mumbai station") · same-station transfers only (no walking between nearby stations) · one fixed transfer time for every station · beam search is a heuristic · the whole timetable is held in memory.

## 13. Future enhancements
Real dataset import and refresh job · per-station transfer times · multi-station cities · PostgreSQL · caching · maximum-total-duration filter · fare estimates · PNR-independent live delay overlay from a licensed provider.

## 14. Demonstrating in a college viva (about 8 minutes)
1. **Problem** (1 min): show Mumbai → Solapur has no direct train in the data.
2. **Run the search** (2 min): point at the Recommended card, the 45-minute wait and the "catchable (min. 15)" label.
3. **Show validation** (2 min): scroll to "Connections we rejected": the 10-minute link and the train that leaves before arrival.
4. **Hard cases** (1 min): Mumbai → Chennai (2 changes, overnight, "+1 day"); Hyderabad → Chennai on a Tuesday (operating days).
5. **Algorithm** (1 min): explain why BFS over stations fails (riding through stations is not a change) and why you search in rounds of trains.
6. **Architecture and tests** (1 min): `route_finder.py` has no Flask or DB code; run `python -m unittest discover -s tests -v` live; show `/api/health` and `/api/search` in the browser or with `curl`.
7. **Be honest about data**: say the dataset is sample data and how real data would plug in.
Likely questions: complexity, why a beam, why transfer time is configurable, how overnight trains are modelled (day offsets), how you avoided fabricating data.
