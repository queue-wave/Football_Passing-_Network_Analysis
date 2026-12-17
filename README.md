# Football_Passing-_Network_Analysis# Football Passing Network Analysis

**Individual Player Performance Evaluation in Football Using Passing Network Analysis and Centrality Measures**

An interactive Streamlit dashboard that turns [StatsBomb open data](https://github.com/statsbomb/open-data) into passing networks and evaluates individual players with graph-theory centrality measures.

Each team's completed passes are modelled as a directed, weighted graph: players are nodes and passes between teammates are edges. Centrality measures computed on that graph describe each player's role and influence in the team's build-up.

## Research principles

This project is deliberately limited to **graph theory and descriptive statistics**.

- No machine learning, deep learning or prediction.
- No fabricated, simulated or estimated data. Everything shown comes from the StatsBomb files, and the synthetic data in the tests is used for testing only.
- Players with zero passes are kept in the network, not dropped.
- Disconnected graphs are handled explicitly.
- Every metric definition and normalization is documented on the dashboard's **Methodology** page.

## Features

The dashboard has seven pages:

| Page | Purpose |
| --- | --- |
| Overview | Dataset summary for the selected competition and season |
| Dataset Explorer | Browse competitions, matches and raw events |
| Passing Network | Network for one match, or one team aggregated across matches |
| Individual Player Analysis | Centrality profile of a single player |
| Player Comparison | Compare players side by side |
| Research Results | Season-wide batch analysis across many matches |
| Methodology | Metric definitions, normalization and data handling rules |

Tables can be exported as CSV from the pages that show them. Analysis settings include pass-type filters (for example excluding set pieces), match periods, inclusion of unused substitutes as isolated nodes, and the closeness direction (`in` or `out`).

## Tech stack

Python, Streamlit, Pandas, NumPy, NetworkX, SciPy, Plotly, Pytest.

## Project structure

```
football-passing-network/
├── dashboard/
│   ├── app.py              # entry point: sidebar, page routing, data-folder selection
│   ├── common.py           # cached loaders, scope selection, shared widgets
│   └── views/              # one module per dashboard page
├── src/passnet/
│   ├── config.py           # constants and default data folder
│   ├── data_loader.py      # StatsBombRepository: reads competitions/matches/events/lineups
│   ├── preprocessing.py    # raw events and lineups -> tidy pandas tables
│   ├── service.py          # per-team analysis and match data loading
│   ├── research.py         # season-wide batch analysis
│   ├── export.py           # CSV export helpers
│   └── exceptions.py       # PassnetError, DataFormatError, DataNotFoundError
├── tests/                  # pytest suite with synthetic fixtures
└── data/statsbomb/         # local copy of the StatsBomb open-data "data" folder
```

## Setup

### 1. Create the environment

```bash
cd football-passing-network
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

If there is no `requirements.txt`, install the stack directly:

```bash
pip install streamlit pandas numpy networkx scipy plotly pytest
```

### 2. Get the data

The dashboard reads a local copy of the StatsBomb open-data `data` folder. Place its contents in `data/statsbomb/`, so that this file exists:

```
data/statsbomb/competitions.json
```

and the folder also contains `matches/`, `events/` and `lineups/`.

**Option A: full repository**

```bash
git clone --depth 1 https://github.com/statsbomb/open-data.git /tmp/open-data
mv /tmp/open-data/data/* data/statsbomb/
```

**Option B: one competition-season only (small, resumable)**

If the full clone fails or is too large, use the downloader script. It fetches `competitions.json`, the matches list, and the events and lineups of every match in one season. It skips files that already exist, so re-running it after an interrupted connection only fetches what is missing.

```bash
python download_statsbomb.py            # FIFA World Cup 2018 (competition 43, season 3)
python download_statsbomb.py 11 90      # any other competition_id season_id
```

The IDs for every competition are listed in `competitions.json`.

The dashboard also accepts a different folder in the sidebar field **StatsBomb data folder**. Either the repository root or its `data` folder works. The default folder is set by `DEFAULT_DATA_DIR` in `src/passnet/config.py`.

### 3. Run the dashboard

```bash
streamlit run dashboard/app.py
```

Open http://localhost:8501. Pick a competition and season in the sidebar. Only seasons with local match files are offered.

### 4. Run the tests

```bash
pytest -v
```

The tests use small synthetic StatsBomb-format files written to temporary folders. They need no downloaded data.

## Troubleshooting

**`KeyError: 'has_matches'`**
The app is running an older loader or a cached table from before that column existed. Check that `src/passnet/data_loader.py` contains `has_matches`, then stop Streamlit completely (Ctrl+C) and start it again. Streamlit's caches survive file edits while the server is running.

**`No 'competitions.json' found in ...`**
The data folder is empty or points to the wrong place. Follow "Get the data" above, then check that `ls data/statsbomb` shows `competitions.json`, `events`, `lineups` and `matches`.

**The season list is empty**
No season in `competitions.json` has a matching file under `matches/<competition_id>/<season_id>.json`. Download at least one season.

**A match is missing from the Passing Network page**
Matches need both an events file and a lineups file locally. Matches missing either one are excluded from analysis.

## Data attribution

Data is provided by StatsBomb under their open-data terms. If you publish work that uses it, credit StatsBomb as the source and follow the licence and user agreement in the [open-data repository](https://github.com/statsbomb/open-data).
