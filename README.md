# Earth Analogs for the Moon and Mars

**Click any point of Mars or the Moon and find the places on Earth that physically resemble it.**

[![NASA Space Apps 2026](https://img.shields.io/badge/NASA%20Space%20Apps-2026-0B3D91)](docs/02_official_challenge.md)
![CesiumJS](https://img.shields.io/badge/CesiumJS-three.js-257de0)
![Python](https://img.shields.io/badge/Python-data%20pipeline-3776AB?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

<p align="center">
  <img src="docs/img/analogs_jezero.jpg" width="100%" alt="Jezero crater on Mars next to its best Earth analog in Niger, with a score for each dimension">
</p>
<p align="center"><sub>Perseverance's landing site in Jezero crater (left) and its best Earth analog, a desert cell in Niger (right). The panel compares every variable on both sides.</sub></p>

Built by a team of six for the NASA Space Apps Challenge 2026, on the challenge *Identify Earth Locations that Analog the Permanent Moon Base Locations and Mars*.

## Highlights

- **Three globes, any direction.** Compare Mars, the Moon and Earth, from any body to any other.
- **2.0 million cells on Mars, 288 thousand on the Moon and 1.4 million searched on Earth,** built from public NASA and NOAA data.
- **An index you can question.** Each result shows every variable, its value on both sides and its source.
- **No server.** The whole search runs in the browser in 0.1 to 0.6 s.

## Three views

| Rover test planner | Route replica |
|:---:|:---:|
| <img src="docs/img/rover_planner.jpg" alt="Rover test planner at Jezero crater"> | <img src="docs/img/route_replica.jpg" alt="Perseverance traverse replicated in Bardenas Reales"> |
| Which parts of a rover can be field-tested on Earth, where, and what physics prevents | A 3 km Perseverance traverse replicated in Bardenas Reales (Spain), every step within ±2° |

The third view, **Analogs**, is the one at the top: it paints a globe by similarity and lists the six best sites. You choose what you want to test (wheels, navigation, ice detection, solar power, dust…), because a good analog for one test can be a poor one for another.

## Quick start

Needs [Git](https://git-scm.com/downloads) and [Node.js 20 or newer](https://nodejs.org). No account, no server, no Python.

```bash
git clone https://github.com/pablourioste/SpaceAnalogs.git
cd SpaceAnalogs/app
npm install
npm run dev
```

Open <http://localhost:5173>, press Enter and click any point of Mars. Step-by-step instructions and troubleshooting: [Installation](docs/INSTALLATION.md).

## How to use it

1. **Pick the two bodies** in the toolbar, for example Mars and Earth.
2. **Click a point,** or search for a site (`Jezero`, `Apollo 15`, `Shackleton`) or coordinates (`18.4, 77.5`).
3. **Read the result:** the six best analogs, the card of each place and the index broken down by dimension.
4. **Change the test or the zone** and watch the ranking change.

Every control is explained in the [user guide](docs/USER_GUIDE.md).

## How it works

```mermaid
flowchart LR
  A["1 · DATA<br/>NASA / NOAA archives<br/>tens of GB, outside git"] -->|"Python, run once"| B["Card grids<br/>one card per hexagonal cell"]
  B -->|"export"| C["2 · WEB DATA<br/>compact binary files<br/>app/data/, ~160 MB, in git"]
  C --> D["3 · APP<br/>browser, no server<br/>click → card → score every cell → fly"]
  E["Live map imagery<br/>NASA GIBS · Solar System Treks"] --> D
```

- Each body is covered by **hexagonal cells** ([H3](https://h3geo.org)) and each cell has a **card**:
  slope, roughness, temperatures, water ice, dust, Sun elevation… computed from NASA mission data.
- The comparison is fair because it is made **at the same scale on every body**: slope and roughness
  come from ~460 m elevation pixels on all three, aggregated to cells of 6–12 km.
- The cards are computed once and stored as small compressed files. All the matching happens **in the
  browser** (~0.1–0.6 s per search). The only live requests are the map imagery.

| Body | Cells | Cell size | Main data |
|---|---|---|---|
| Mars | 2,016,842 | ~9.1 km | MGS MOLA and TES, Odyssey GRS, MRO MCS, SWIM 2.0, NASA Ames Mars GCM |
| Moon | 288,122 | ~12.3 km | LRO LOLA and Diviner, Lunar Prospector, NASA PGDA |
| Earth | 14,117,882, of which 1,374,390 searched (deserts, polar ice, arid open land) | ~6.5 km | NOAA ETOPO 2022, MODIS, GPM IMERG, MERRA-2, ECOSTRESS |

More: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## The analog index in three steps

Values are compared **in physical units** (K, degrees, metres), not as percentiles within each body.

1. **A note per variable**, from 0 to 1: `1 / (1 + (difference / half_diff)²)`. It is 1 when both
   values are equal, 0.5 when they differ by the tolerance `half_diff`, and never 0, so places are still
   ranked when Earth cannot reach the target value (the cold of Mars).
2. **A note per dimension**: the weighted mean of its variables, so three temperatures count once.
3. **The index**: 100 × the weighted mean of the dimensions, with the weights of the chosen test.

The ranking then mixes each cell with its 6 neighbours (60 % / 40 %) to put homogeneous areas first,
and spreads the results over the globe. Only variables with data on both sides are compared, and the app
says how many. Every tolerance has a written reason in [`configs/variables.yaml`](configs/variables.yaml).

Formulas, derivation of each variable and a worked example: [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md).

## Limitations

- **Earth cannot reproduce** the gravity, pressure, day length or radiation of the Moon and Mars. The app says so next to each test.
- **Geology is not compared yet:** two cells can match in terrain and climate and be different rocks.
- **The scale is 6 to 12 km:** anything smaller than a cell is averaged out.
- **Tolerances and weights are the team's choices,** each with a written reason. Results were spot-checked by hand ([Apollo 15 example](docs/img/analogs_apollo15.jpg)), but the systematic validation is designed and not yet run.

In full: [Limitations](docs/LIMITATIONS.md).

## Team

| Person | Role |
|---|---|
| Adrià Solà | Built the Mars data pipeline and the web app. |
| Pablo Urioste | Coordinated the team, the documentation and the pitch. |
| Martí Esquerda | Processed the Earth data and the search mask. |
| Angel Raya | Prepared the Moon data. |
| Marc Antich | Designed the scientific approach and the comparison method. |
| Miquel Paris | Built the first comparison engine and its tests. |

## Documentation

[Index](docs/README.md) · [User guide](docs/USER_GUIDE.md) · [Installation and data pipeline](docs/INSTALLATION.md) · [Architecture](docs/ARCHITECTURE.md) · [Methodology](docs/METHODOLOGY.md) · [Data sources](docs/DATA_SOURCES.md) · [Code reference](docs/CODE_REFERENCE.md) · [Decision log](docs/decisions/README.md) · [Next steps](docs/NEXT_STEPS.md)

**Pitch:** the 7 slides are attached to a [release](https://github.com/pablourioste/SpaceAnalogs/releases/tag/pitch) (PowerPoint, 127 MB).

## Use of AI

We used Claude (Anthropic), mostly through Claude Code, to help write and debug the code, process the
data and draft the documentation; the team chose the method, made the decisions and checked every
result. No data or images are AI-generated. Details: [`docs/AI_USAGE.md`](docs/AI_USAGE.md).

## Licence and credits

Code: [MIT](LICENSE) (copyright Pablo Urioste and the Earth Analogs team, 2026). Data, imagery, the 3D model and the libraries keep their own licences and credits:
see [`CREDITS.md`](CREDITS.md). The Sentinel-2 cloudless imagery (EOX) is CC BY 4.0 and must be credited.
This project uses public NASA data but is not endorsed by NASA.

---

<sub>**Pablo Urioste** · Aerospace engineering, UPC-ESEIAAT · [GitHub](https://github.com/pablourioste) · [LinkedIn](https://www.linkedin.com/in/pablo-urioste-alarc%C3%B3n-239804235)<br>More projects: [uavtraj-opt](https://github.com/pablourioste/uavtraj-opt) · [NavierStokesSolver](https://github.com/pablourioste/NavierStokesSolver) · [OptiBalloonC](https://github.com/pablourioste/OptiBalloonC) · [atc-advisor](https://github.com/pablourioste/atc-advisor) · [Cubli](https://github.com/NiccoloTonetto/Cubli-Space-challenge-2026)</sub>
