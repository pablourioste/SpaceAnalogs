# Installation and data pipeline

How to install and run the app step by step, how to rebuild its data, and where everything is in the repository. For a one-minute start, see the [README](../README.md#quick-start).

## Installation, step by step

The app runs **locally**: nothing to deploy and no account needed. Everything it needs is in this
repository (~170 MB with the data); only the map imagery is loaded from the internet while you use it.
The same commands work on Windows (PowerShell), macOS and Linux.

**1. Install two programs** (once):

| Program | Where | Check it in a terminal |
|---|---|---|
| **Git** | [git-scm.com/downloads](https://git-scm.com/downloads) | `git --version` |
| **Node.js 20 or newer** (LTS) | [nodejs.org](https://nodejs.org) | `node --version` |

Default options in both installers are fine. On Windows, open a **new** terminal (PowerShell) after
installing so the commands are found. You also need a recent Chrome, Edge or Firefox.

**2. Download the project:**

```bash
git clone https://github.com/pablourioste/SpaceAnalogs.git
cd SpaceAnalogs/app
```

(No Git? On the GitHub page: **Code → Download ZIP**, unzip it, and open a terminal in the `app` folder.)

**3. Install the app's libraries** (once, ~1 minute; again after every `git pull`):

```bash
npm install
```

**4. Start it:**

```bash
npm run dev
```

**5. Open [http://localhost:5173](http://localhost:5173)**, press Enter on the opening screen and follow
[How to use it](../README.md#how-to-use-it).

To stop it: `Ctrl + C` in the terminal. Next time, only steps 4 and 5.

**Optional:** `npm run build` writes a static copy of the site to `app/dist/` (any static web server can
host it) and `npm run preview` serves it at <http://localhost:4173>. `npm test` runs the app's tests.

**If something goes wrong:**

| Problem | Fix |
|---|---|
| `npm` or `node` "not recognized" | Close the terminal and open a new one; if it persists, reinstall Node.js |
| A red error about a missing import (`d3-geo`, `three`…) | Run `npm install` again (do it after every `git pull`) |
| Port 5173 is busy | The terminal shows the address it used instead (5174, 5175…) |
| The globes stay black | It needs an internet connection for the imagery; reload the page |

Python is **not** needed to run the app, only to rebuild the data (next section).

## Regenerating the data (Python)

```bash
python -m venv .venv
.venv\Scripts\activate             # Windows   (Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt    # SSL errors: add --use-feature=truststore
python -m pytest                   # 13 passed
```

Raw data stay **outside git** (tens of GB): by default in `C:\Users\<you>\SpaceAppsData` (`raw/`,
`interim/`, `processed/`), or wherever `ANALOGS_DATA_DIR` points. The pipeline, per body:

| Step | Mars | Moon | Earth |
|---|---|---|---|
| 1. Download | `scripts/download_data.py` | `scripts/download_moon.py` | `scripts/download_earth.py` |
| 2. Card grid | `scripts/build_mars_grid.py` (~18 min) | `scripts/build_moon_grid.py` | `scripts/build_earth_mask.py` + `scripts/build_earth_grid.py` |
| 3. Web export | `scripts/export_mars_web.py`, `scripts/export_mars_slope_tiles.py` | `scripts/export_moon_web.py` | (written by `build_earth_grid.py`) |

After changing a tolerance, a weight or a test in `configs/`, run `python scripts/export_scoring.py` and
reload the page. Check any export with `scripts/check_grid_binary.py`. The app's own tests: `npm test`
in `app/`.

Guides: [`scripts/README.md`](../scripts/README.md) (every script),
[`docs/08_data_folder_guide.md`](08_data_folder_guide.md) (the data folder and the processing order),
[`docs/07_card_grid_binary_format.md`](07_card_grid_binary_format.md) (the web data format).

## Repository map

```
SpaceAnalogs/
├── README.md                ← you are here
├── ROADMAP.md               task list, with what was done and how it was checked
├── CREDITS.md, LICENSE      data / imagery / library credits and the code licence
├── app/                     THE APP (Vite + CesiumJS + three.js)
│   ├── src/                 globes, cards, scoring, search, rover planner, route replica
│   └── data/                what the app reads: marte/, luna/, tierra/ card grids, scoring settings,
│                            Mars slope tiles, rover config and 3D model
├── configs/                 WHAT IS COMPARED
│   ├── variables.yaml       variables, units, tolerances (half_diff) with their criterion, sources
│   └── pruebas.yaml         "what do you want to test?" = the weights of each test
├── src/analogs/             Python: from NASA data to the card grids (one module per body + export)
├── scripts/                 what is run (download, build, export, check)
├── data/catalogs/           target sites (Moon / Mars) and known Earth analogs   (in git)
├── docs/                    documentation (index: docs/README.md)
├── presentation/            where to find the pitch slides (attached to a GitHub release)
├── outputs/                 figures, quick-look maps and validation outputs
└── tests/                   tests: Python (pytest) and JavaScript (npm test, from app/)
```

Folder and key names in Spanish are kept on purpose (renaming them would touch the data files):
`marte` = Mars, `luna` = Moon, `tierra` = Earth, `pruebas` = tests, `objetivos` = target sites,
`analogos_conocidos` = known analogs, `fichas` = cards.
