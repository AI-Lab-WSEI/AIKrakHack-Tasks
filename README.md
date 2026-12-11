# AI Krak Hack 2025: challenge kits

Starter kits for the two challenges of AI Krak Hack 2025, a student AI hackathon run by the AI Possibilities Lab science club at WSEI Kraków. Each kit gives teams real Kraków data, working loaders and a brief, so they can spend the hackathon on modelling instead of scraping.

AI Krak Hack 2025, 30–31 May 2025. I prepared both challenge kits: briefs, data sourcing and starter code.

## Challenges

### 1. Tram network optimisation (`tram-task/`)

Design a new tram line for Kraków: an optimisation model that maximises building density within 300 m of the new stops, keeps stops reasonably far apart, starts at an existing stop and avoids existing tracks and buildings.

- `sourcing_data.py` pulls every stop and the live departures for each stop from Kraków's public tram passenger-information service, rebuilds the tram lines as ordered stop sequences and computes the average, minimum and maximum time between trams per stop.
- The same module loads buildings and the street graph of Kraków from OpenStreetMap (osmnx, GeoPandas), so teams can relate stops to where people live and work.
- `mpk_lines_modeling.ipynb` walks through the data with maps and first analyses.
- The PDF brief (`Tram Optimisation Wyzwanie.pdf`) and prep pack (`Tram Optimisation PrepSet.pdf`) describe the task, constraints and scoring.

### 2. Kraków culture assistant (`events-task/`)

Build an assistant that recommends cultural events to residents and visitors.

- `events-data/` holds 551 real events from the City of Kraków events calendar (April 2025 snapshot) as CSV, JSON and SQLite: title, date, description, venue, category, link and image.
- `data_loader.py` loads and filters the data (by category, date range, simple text search); `main.py` is a guided tour of the data and of possible directions: content-based and hybrid recommendation, profiling, notifications, chat interfaces.
- The PDF brief (`NPL Culture Assist Wyzwanie.pdf`) and prep pack (`NLP Culture Assist PrepSet .pdf`) describe the task.

The events dataset was collected with [KrkScraper](https://github.com/AI-Lab-WSEI/KrkScraper).

## Tech stack

Python, pandas, GeoPandas, osmnx, NetworkX, folium, Jupyter, SQLite

## Run it locally

Tram task:

```bash
cd tram-task/code
pip install -r requirements.txt
python -c "from sourcing_data import TramData; d = TramData(); print(d.stops_df.head())"
```

Fetching departures for all stops takes a few minutes; the endpoints are set in `config.ini`.

Culture assistant:

```bash
cd events-task/code
pip install -r requirements.txt
python main.py
```

## Project structure

```
tram-task/
  code/            sourcing_data.py, mpk_lines_modeling.ipynb, config.ini, requirements.txt
  *.pdf            challenge brief and prep pack (Polish)
events-task/
  code/            data_loader.py, main.py, config.ini, requirements.txt
  events-data/     krakow_events_20250415.{csv,json}, krakow_events.db
  *.pdf            challenge brief and prep pack (Polish)
```

Challenge documents are in Polish; code and data field names are in English.

## Status

Archived hackathon material (2025 edition). The live tram endpoints belong to the city's public passenger-information service and may change.

More of my work: [madejski.ai](https://madejski.ai)
