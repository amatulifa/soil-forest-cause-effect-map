<p align="center">
  <a href="https://waleedsoil.github.io/soil-forest-cause-effect-map/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.png">
      <img alt="Soil–Forest Cause–Effect Map: 42 factors, 110 arrows, 33 sources" src="docs/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.24640034"><img alt="DOI 10.5281/zenodo.24640034" src="https://zenodo.org/badge/DOI/10.5281/zenodo.24640034.svg"></a>
  <a href="https://waleedsoil.github.io/soil-forest-cause-effect-map/"><img alt="Open the map" src="https://img.shields.io/badge/open_the_map-live-4a7d12?style=flat-square"></a>
  <a href="https://github.com/waleedsoil/soil-forest-cause-effect-map/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/waleedsoil/soil-forest-cause-effect-map?style=flat-square&color=1d64b0"></a>
  <a href="LICENSE"><img alt="Code: MIT" src="https://img.shields.io/badge/code-MIT-4a5563?style=flat-square"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img alt="Content: CC BY 4.0" src="https://img.shields.io/badge/content-CC_BY_4.0-a8650a?style=flat-square"></a>
  <a href="#files-and-running-it"><img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-0f7a72?style=flat-square"></a>
</p>

<p align="center">
  <b><a href="https://waleedsoil.github.io/soil-forest-cause-effect-map/">Open the map</a></b>
  &nbsp;·&nbsp; <a href="#inside-the-map">Inside the map</a>
  &nbsp;·&nbsp; <a href="#what-you-can-do-with-it">Tools</a>
  &nbsp;·&nbsp; <a href="#how-to-cite">How to cite</a>
  &nbsp;·&nbsp; <a href="#adding-or-changing-boxes-and-arrows">Add an arrow</a>
</p>

An interactive map of how climate, terrain, trees, forest management and soil properties affect each other in temperate forests. Pick any factor and follow a change along every chain of arrows, find what drives it, trace the routes between two factors, or list the feedback loops. Every arrow has a short mechanism and its published sources.

<p align="center">
  <a href="https://waleedsoil.github.io/soil-forest-cause-effect-map/"><img alt="Animated tour: effects, causes, trace, feedback loops and dark mode" src="docs/demo.gif" width="100%"></a>
</p>

> [!NOTE]
> **Version 1.0.** The sources for the arrows were chosen by the authors from textbooks and review papers, not found by a systematic search. 46 of the 110 arrows are so far supported only by textbooks, and one (harvest opens the canopy) follows from the definition. A systematic review of the evidence for every arrow, with a registered protocol and a confidence rating per arrow, is in progress and will be released as version 2. Until then, treat the map as a well-referenced draft.

## Inside the map

| | |
|---|---|
| **42 factors** | in 7 categories: site and climate, management, vegetation, radiation and water, soil structure, soil life and organic matter, soil chemistry |
| **110 arrows** | each with a sign (+, − or “depends on conditions”), the mechanism in one or two sentences, where it holds, and its sources |
| **33 sources** | textbooks and review papers in soil science, forest ecology and microclimate, all checked against Crossref or publisher and library records; 30 link to their DOI |

### One example

More conifers make the forest floor thicker, by two routes that agree. The map finds both and shows why each step happens:

```mermaid
flowchart LR
  A["Conifer share ↑"] -->|"+"| B["Litter recalcitrance ↑"]
  B -->|"−"| C["Earthworm activity ↓"]
  C -->|"−"| D["Forest floor thickness ↑"]
  B -->|"−"| E["Decomposition ↓"]
  E -->|"−"| D
  linkStyle 0 stroke:#1d64b0,stroke-width:2px
  linkStyle 1,2,3,4 stroke:#c0392b,stroke-width:2px,stroke-dasharray:6 4
```

Signs multiply along a chain: two “−” arrows in a row give a “+”.

## What you can do with it

<table>
  <tr>
    <td width="50%"><b>Effects</b> · follow a change along every chain<br><img alt="Effects of more conifers" src="docs/effects.png"></td>
    <td width="50%"><b>Trace</b> · every chain between two factors, step by step<br><img alt="All chains from acid deposition to earthworm activity" src="docs/trace.png"></td>
  </tr>
  <tr>
    <td width="50%"><b>Feedback loops</b> · reinforcing (R) and balancing (B)<br><img alt="A reinforcing loop between aggregate stability and soil carbon" src="docs/loops.png"></td>
    <td width="50%"><b>Dark mode</b> · and every view has its own link<br><img alt="Effects of more recalcitrant litter in dark mode" src="docs/dark.png"></td>
  </tr>
</table>

| Tool | What it shows |
|---|---|
| **Effects** | Follows an increase or decrease of the chosen box along every chain and marks each box it reaches: ↑ all chains raise it, ↓ all lower it, ± they disagree. When chains disagree, it says which way the most direct ones point. |
| **Causes** | Everything that raises or lowers the chosen box, directly or through chains. |
| **Direct arrows** | Only the arrows into and out of the box, with mechanisms and sources. |
| **Trace** | Every chain between two boxes, with the reasoning and sources behind each step. |
| **Feedback loops** | Chains that return to their start: reinforcing (R) or balancing (B). |
| **Longest chain** | How many arrows a chain may have (3–8, default 4). |
| **Categories** | Hide a category to simplify the map; hidden boxes are also left out of every chain. |
| **Copy link** | The address keeps the current view, so a link opens exactly what you see. |
| **Download SVG** | The current view as a vector picture for slides or papers. |
| **All arrows** | A searchable table of every arrow with its mechanism and sources. |

<img align="right" width="220" alt="The map on a phone" src="docs/phone.png">

**Works anywhere.** Light and dark mode, keyboard navigation and phones are supported, and it runs offline from a downloaded copy. No account, no tracking, nothing loaded from other servers.

<details>
<summary><b>Links straight to a view</b></summary>

The part of the address after `#` stores the view:

| Example | Opens |
|---|---|
| [`#box=ph&view=causes`](https://waleedsoil.github.io/soil-forest-cause-effect-map/#box=ph&view=causes) | what raises and lowers soil pH |
| [`#box=con&view=effects&dir=down`](https://waleedsoil.github.io/soil-forest-cause-effect-map/#box=con&view=effects&dir=down) | effects of fewer conifers |
| [`#trace=dep,ewm`](https://waleedsoil.github.io/soil-forest-cause-effect-map/#trace=dep,ewm) | every chain from acid deposition to earthworms |
| [`#arrow=lrc,ewm`](https://waleedsoil.github.io/soil-forest-cause-effect-map/#arrow=lrc,ewm) | one arrow with its sources |
| [`#loops&depth=6`](https://waleedsoil.github.io/soil-forest-cause-effect-map/#loops&depth=6) | feedback loops of up to 6 arrows |
| `&hide=mgmt,phys` | (added to any of the above) hides categories |

</details>

<br clear="right">

## Reading it, and its limits

- Every box is a quantity that can go up or down. “+” means more of the source gives more of the target, “−” gives less.
- The map shows **directions, not sizes**. When chains disagree, signs alone cannot say which wins; that needs data or a quantitative model. Longer chains are usually weaker, which is why the default is 4 arrows.
- Arrows run on very different time scales: interception within minutes, base saturation over decades, podzolisation over centuries.
- Most arrows hold for temperate and boreal forests on mineral soils; conditions are given where they matter. Peat soils, fire and groundwater-affected soils are not covered.
- It is a tool to think through a question, plan measurements and explain results, not a simulation model.

## Adding or changing boxes and arrows

Everything is in **one file, [`data/network.js`](data/network.js)**. The map, all tools and both tables are built from it, so a new entry appears everywhere at once. No build step: edit, commit, reload.

<details>
<summary><b>How to write a box and an arrow</b></summary>

A box:

```js
{ id: 'ewm', cat: 'bio', label: 'Earthworm|activity', name: 'Earthworm activity',
  d: 'What it is and why it matters.',
  m: 'How it is usually measured.' }
```

- `id`: short code, letters only, unique. `cat`: one of the category ids at the top of the file.
- `label`: text in the box; `|` starts a second line. `name`: full name, read as “more …”.
- The order of the list is the order around the ring (clockwise from the top), so keep a category together.

An arrow:

```js
{ f: 'ph', t: 'ewm', s: '+', r: ['reich', 'ponge'],
  n: 'Most earthworms avoid soils below about pH 4.5.',
  c: 'Optional: where or when it holds.' }
```

- `f` and `t`: the ids of the two boxes. `s`: `'+'`, `'-'` or `'0'` (depends on conditions).
- `n`: the mechanism. `r`: keys of the sources in the `refs` list at the end of the file. Add the source’s DOI to the `dois` list as well, so the page links to it.

A mistake (an unknown id, sign or source key) does not break the page: the entry is skipped and a warning appears in the browser console (F12).

</details>

Suggestions and corrections with a source are welcome as an [issue](https://github.com/waleedsoil/soil-forest-cause-effect-map/issues) or a pull request.

## Files and running it

<details>
<summary><b>What each file does</b></summary>

```
soil-forest-cause-effect-map/
├── index.html              the page
├── data/network.js         boxes, arrows and sources (edit this)
├── assets/js/app.js        drawing and tools
├── assets/css/style.css    styles for light and dark mode
├── docs/                   banner, demo and screenshots for this README
├── CITATION.cff            citation details, read by GitHub and Zenodo
├── LICENSE                 MIT licence for the code
├── .nojekyll               tells GitHub Pages to serve the files as they are
└── README.md
```

</details>

Plain HTML, CSS and JavaScript with no libraries and no build step. To run it on your own computer, download the repository and open `index.html` in a browser. To host your own copy, fork the repository and turn on **Settings → Pages → Deploy from a branch → main, / (root)**.

## How to cite

> Ramzan, W., Jameel, A. (2026). *Soil–Forest Cause–Effect Map: an interactive map of causes and effects in temperate forest soils* (version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24640034

The DOI covers all versions and always opens the latest one; to cite exactly version 1.0.0, use [10.5281/zenodo.24640035](https://doi.org/10.5281/zenodo.24640035). GitHub shows the same citation under **Cite this repository**.

<details>
<summary><b>BibTeX</b></summary>

```bibtex
@software{ramzan_jameel_2026_soil_forest_map,
  author    = {Ramzan, Waleed and Jameel, Amatul},
  title     = {Soil–Forest Cause–Effect Map: an interactive map of causes and effects in temperate forest soils},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24640034},
  url       = {https://doi.org/10.5281/zenodo.24640034}
}
```

</details>

**Licence.** Code (`index.html`, `assets/`): [MIT](LICENSE). Content (the boxes, arrows and texts in `data/network.js`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), so reuse it freely with credit.

## Credits

**Waleed Ramzan** ([ORCID 0009-0006-9274-645X](https://orcid.org/0009-0006-9274-645X)): design and initial idea<br>
**Amatul Jameel** ([ORCID 0009-0000-2364-0578](https://orcid.org/0009-0000-2364-0578)): review, hosting and management

University of Göttingen. The map grew out of a group project in the Landscape Ecology Project Seminar 2026/27. The ring layout follows Mulder’s chart of nutrient interactions.
