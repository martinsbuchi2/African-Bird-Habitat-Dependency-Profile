# African Bird Migration — Habitat Dependency Profile

> **A species-level ecological specialisation analysis** that scores 10 African–
> Eurasian migratory bird species by their stopover habitat diversity, identifying
> which species are most vulnerable to habitat-specific threats due to over-reliance
> on a single habitat type or use of too few habitats overall.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [How This Differs from the Other Two Analyses](#how-this-differs)
3. [Folder Structure](#folder-structure)
4. [Input Layers](#input-layers)
5. [Output Layer](#output-layer)
6. [Methodology — Step-by-Step](#methodology)
7. [Shannon Diversity & Vulnerability Formulas](#formulas)
8. [Classification Thresholds](#classification-thresholds)
9. [Results](#results)
10. [Layer Symbology](#layer-symbology)
11. [Project Configuration](#project-configuration)
12. [Reference Map](#reference-map)
13. [How to Reproduce](#how-to-reproduce)
14. [File Inventory](#file-inventory)

---

## Project Overview

| Property | Value |
|---|---|
| **Project title** | African Bird Migration — Habitat Dependency Profile |
| **Project file** | `African_Bird_Habitat_Dependency_Profile.qgz` |
| **CRS** | EPSG:4326 — WGS 84 |
| **Spatial extent** | -22°W to 115°E, -38°S to 66°N |
| **Species analysed** | 10 |
| **Stopover sites assessed** | 96 |
| **Habitat types** | 5 (Wetland, Coastal, Grassland, Woodland, Agricultural) |
| **H_max** | ln(5) = 1.609 nats |
| **QGIS version** | 3.40.14-Bratislava |

The central question this analysis answers:

> **Which migratory species are putting too many eggs in one habitat basket,
> making them vulnerable to habitat-specific threats?**

Unlike spatial-network analyses that assess WHERE risk is concentrated, this
analysis evaluates HOW species use the habitats available to them. A species
using all 5 habitat types evenly is ecologically resilient; one putting 60% of
its stopovers in a single habitat is structurally fragile if that habitat
degrades — regardless of geographic spread.

---

## How This Differs

| Aspect | Corridor Vulnerability | Criticality Network | **Habitat Dependency** |
|---|---|---|---|
| **Unit of analysis** | Flyway corridor | Stopover node | **Species** |
| **Question** | Which corridors are pressured? | Which sites strand species? | **Which species are over-specialised?** |
| **Risk dimension** | Geographic concentration | Network structure | **Habitat diversity** |
| **Conservation use** | Corridor priority | Site protection | **Species watch-list** |
| **Output features** | 6 polygons | 96 points + 10 lines | **10 points** |

All three analyses use the same six input datasets and are complementary —
corridors capture geography, criticality captures network structure, and
this profile captures ecological niche breadth.

---

## Folder Structure

```
African_Bird_Habitat_Dependency_Profile/
│
├── African_Bird_Habitat_Dependency_Profile.qgz   (63.5 KB)
│   └── 7 layers, symbology, labels, draw order, reference layout
│
├── README.md
│
├── Input_layers/
│   ├── migration_routes.gpkg               (104.0 KB  |  27 features)
│   ├── stopover_sites.gpkg                 (116.0 KB  |  96 features)
│   ├── species_distribution.gpkg           (112.0 KB  |  94 features)
│   ├── threatened_species_priority.gpkg    ( 96.0 KB  |  30 features)
│   ├── breeding_grounds.gpkg               ( 96.0 KB  |  10 features)
│   └── wintering_grounds.gpkg              ( 96.0 KB  |  10 features)
│
└── Output_layer/
    ├── habitat_dependency_profile.gpkg     ( 96.0 KB  |  10 features)
    └── reference_layout.png                (  600 KB  |  200 dpi, A3)
```

---

## Input Layers

All six layers are in **EPSG:4326 (WGS 84)** stored as GeoPackages in `Input_layers/`.
The analysis pulls habitat data from `stopover_sites` and threatened-species flags
from `threatened_species_priority`, anchoring each output point at the corresponding
breeding ground geometry.

| Layer | File | Geometry | Features | Used For |
|---|---|---|---|---|
| Stopover Sites | `stopover_sites.gpkg` | Point | 96 | `species`, `habitat` (primary input) |
| Threatened Species | `threatened_species_priority.gpkg` | Point | 30 | Threatened-status flag |
| Breeding Grounds | `breeding_grounds.gpkg` | Point | 10 | Output anchor geometry, `region`, `trend` |
| Migration Routes | `migration_routes.gpkg` | LineString | 27 | Map context |
| Species Distribution | `species_distribution.gpkg` | Point | 94 | Map context |
| Wintering Grounds | `wintering_grounds.gpkg` | Point | 10 | Map context |

**Habitat types in dataset:** Wetland, Coastal, Grassland, Woodland, Agricultural

**Threatened species:** Common Cuckoo, European Roller, Lesser Kestrel

---

## Output Layer

**File:** `Output_layer/habitat_dependency_profile.gpkg`
**Internal layer name:** `habitat_dependency_profile`
**Geometry:** Point (anchored at each species' breeding ground)
**Features:** 10 (one per species) | **CRS:** EPSG:4326

### Attribute Schema (19 fields)

| Field | Type | Description |
|---|---|---|
| `species` | String | Species common name |
| `family` | String | Taxonomic family |
| `threatened` | Integer | 1 = threatened in dataset, 0 = not |
| `n_stopovers` | Integer | Total stopover sites used by this species |
| `n_habitats` | Integer | Distinct habitat types used (S, max 5) |
| `shannon_H` | Real | Shannon diversity index of habitat distribution (nats) |
| `evenness_J` | Real | Pielou evenness J = H / ln(S) |
| `dom_habitat` | String | Most-used habitat for this species |
| `dom_pct` | Real | Proportion of stops in dominant habitat (0–1) |
| `vuln_score` | Real | Composite vulnerability score (0–1) |
| `vuln_class` | String | Class: Very Low / Low / Moderate / High |
| `hab_dist` | String | Full habitat distribution string |
| `wetland_n` | Integer | Stopover count in Wetland |
| `coastal_n` | Integer | Stopover count in Coastal |
| `woodland_n` | Integer | Stopover count in Woodland |
| `grassland_n` | Integer | Stopover count in Grassland |
| `agri_n` | Integer | Stopover count in Agricultural |
| `breed_region` | String | Breeding ground region description |
| `pop_trend` | String | Population trend at breeding ground |

---

## Methodology

### Phase 1 — Habitat Distribution per Species

For each of the 96 stopover sites, the `species` and `habitat` attributes are read
from the input layer. A nested counter is built: `species → habitat → count`. This
becomes the raw input for every metric that follows.

```
Stopover Sites (96 features)
  → group by species
  → count occurrences per habitat type
  → 10 species × ≤5 habitats = up to 50 cells
```

### Phase 2 — Shannon Diversity & Pielou Evenness

For every species, the Shannon diversity index is computed in the natural-log
convention (nats):

```
H = − Σ (p_i × ln(p_i))
```

Where `p_i` is the proportion of stopovers in habitat `i`. The summation runs only
over habitats actually used (zero-count habitats contribute nothing). Pielou's
evenness is computed as:

```
J = H / ln(S)
```

Where `S` is the count of distinct habitats actually used (1–5). `J = 1.0` means
the species uses its habitats perfectly evenly; `J = 0` means total concentration.
`J` is undefined for `S = 1` and is set to 0 in that edge case.

### Phase 3 — Composite Vulnerability Scoring

Four components are combined into a single Vulnerability Score (VS). All are
naturally bounded to [0, 1]:

| Component | Computation | Meaning |
|---|---|---|
| Diversity deficit | `1 − H / H_max` | Low Shannon = high score |
| Dominance | `dom_pct` | Heavy reliance on top habitat = high score |
| Breadth deficit | `1 − S / 5` | Few habitats used = high score |
| Threatened flag | `1 if threatened else 0` | Conservation-status uplift |

`H_max = ln(5) = 1.609` is the absolute upper bound for our 5-habitat dataset.

### Phase 4 — Classification & Output Layer

VS scores are binned into four tiers (see [thresholds](#classification-thresholds))
and the output point layer is built — one feature per species, anchored at the
breeding ground geometry, with all 19 attribute fields populated.

---

## Formulas

### Shannon Diversity (H)

```
H = − Σ (p_i × ln(p_i))    p_i = n_i / N
```

Where `n_i` is the count of stopovers in habitat `i` and `N` is the total stopovers
for that species. Computed in nats (natural log).

### Pielou Evenness (J)

```
J = H / ln(S)              S = number of habitats used
```

### Composite Vulnerability Score (VS)

```
VS = (1 − H / H_max) × 0.40    ← diversity deficit
   + dom_pct         × 0.30    ← dominance
   + (1 − S / 5)     × 0.15    ← breadth deficit
   + threatened      × 0.15    ← conservation flag
```

### Weight Rationale

| Component | Weight | Rationale |
|---|---|---|
| Diversity deficit | 40% | Primary signal — captures both unevenness AND limited breadth in one number |
| Dominance | 30% | Specifically penalises one-habitat reliance, even when other habitats appear in the tail |
| Breadth deficit | 15% | Independent count of habitats used — guards against high-H species using only 2–3 habitats evenly |
| Threatened flag | 15% | Conservation-status uplift for species already at population risk |

---

## Classification Thresholds

| Class | VS Range | Colour | Hex | Marker Size |
|---|---|---|---|---|
| **High** | VS ≥ 0.55 | Dark Red | `#b71c1c` | 8.5 pt |
| **Moderate** | VS ≥ 0.40 | Burnt Orange | `#e65100` | 7.0 pt |
| **Low** | VS ≥ 0.25 | Amber | `#d4ac0d` | 5.5 pt |
| **Very Low** | VS < 0.25 | Forest Green | `#1e8449` | 4.5 pt |

---

## Results

All 10 species ranked by Vulnerability Score (descending):

| Rank | Species | Threatened | Stops | S | H | J | Dominant Habitat | VS | Class |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Amur Falcon | — | 2 | 2 | 0.693 | 1.000 | Wetland (50%) | **0.468** | Moderate |
| 2 | Lesser Kestrel | ★ | 11 | 4 | 1.241 | 0.895 | Wetland (45%) | **0.408** | Moderate |
| 3 | Black Kite | — | 11 | 4 | 1.034 | 0.746 | Agricultural (63%) | 0.364 | Low |
| 4 | Common Cuckoo | ★ | 9 | 5 | 1.523 | 0.946 | Agricultural (33%) | 0.272 | Low |
| 5 | European Roller | ★ | 11 | 5 | 1.547 | 0.961 | Grassland (27%) | 0.247 | Very Low |
| 6 | White Stork | — | 12 | 4 | 1.358 | 0.980 | Coastal (33%) | 0.193 | Very Low |
| 7 | Great White Pelican | — | 7 | 4 | 1.352 | 0.975 | Agricultural (28%) | 0.180 | Very Low |
| 8 | Barn Swallow | — | 9 | 5 | 1.427 | 0.887 | Coastal (44%) | 0.179 | Very Low |
| 9 | Osprey | — | 13 | 5 | 1.499 | 0.931 | Grassland (30%) | 0.120 | Very Low |
| 10 | European Bee-eater | — | 11 | 5 | 1.547 | 0.961 | Coastal (27%) | 0.097 | Very Low |

### Key Findings

- **Lesser Kestrel** is the most consequential finding — it is both threatened
  AND moderately concentrated on Wetland habitat (45% of stops). This combination
  of conservation status plus habitat concentration is exactly the risk signal
  the analysis is designed to surface. The other two threatened species
  (European Roller, Common Cuckoo) rotate across all 5 habitat types, giving
  them more habitat-loss resilience.

- **Black Kite** is the most heavily concentrated species (63% Agricultural) —
  but its non-threatened status pulls its VS down to Low. Worth flagging as a
  watch species: heavy farmland reliance is a classic risk vector if
  agricultural intensification accelerates.

- **Amur Falcon** scores highest on the index, but for a structural rather than
  ecological reason — it has only 2 stopovers in the entire dataset, so habitat
  redundancy is mathematically impossible. This is a data-paucity signal more
  than a true ecological one.

- **6 of 10 species** use all 5 habitat types (S = 5), and 4 of them have J > 0.93
  — a remarkable level of habitat generalism that suggests African–Eurasian
  migratory species as a group are mostly habitat-flexible.

- The **safest species** is European Bee-eater (VS = 0.097) — perfectly even
  Shannon (H = 1.547) across all 5 habitats with the lowest dominant-habitat
  concentration (27%) of any species.

---

## Layer Symbology

| Layer | Geometry | Symbol | Colour | Size |
|---|---|---|---|---|
| Habitat Dependency Profile — High | Point | Star | `#b71c1c` | 8.5 pt |
| Habitat Dependency Profile — Moderate | Point | Star | `#e65100` | 7.0 pt |
| Habitat Dependency Profile — Low | Point | Star | `#d4ac0d` | 5.5 pt |
| Habitat Dependency Profile — Very Low | Point | Star | `#1e8449` | 4.5 pt |
| Migration Routes | Line | Solid | `#1a78c2` | 1.2 pt |
| Stopover Sites | Point | Diamond | `#e91e63` | 4.0 pt |
| Species Distribution | Point | Circle | `#7cb342` | 3.5 pt |
| Threatened Species | Point | Star | `#b71c1c` | 5.5 pt |
| Breeding Grounds | Point | Triangle | `#ff6f00` | 5.0 pt |
| Wintering Grounds | Point | Square | `#00bcd4` | 5.0 pt |

**Draw order (top to bottom):**
Habitat Dependency Profile → Threatened Species → Stopover Sites → Species Distribution
→ Breeding Grounds → Wintering Grounds → Migration Routes

Labels on the output layer show: `species name + 'VS: ' + score` with a white halo,
visible at scales ≤ 1:30,000,000.

---

## Project Configuration

| Setting | Value |
|---|---|
| CRS | EPSG:4326 — WGS 84 |
| Snapping | Enabled · All Layers · Vertex + Segment · 10 px tolerance |
| Layer sources | All GeoPackage files in project folder — zero broken links |
| Print layout | `Habitat Dependency Reference Map` — A3 Landscape, 200 dpi |

---

## Reference Map

`Output_layer/reference_layout.png` — 600 KB, 200 dpi, A3 Landscape, 170 layout items

**Left panel — Analysis notes:**
Project overview · 4-step methodology · Shannon formula · Vulnerability score formula
with weight rationale · Output layer reference

**Centre — Main map (235 mm wide):**
Full Africa–Eurasia extent · All 7 layers active · Coloured stars at breeding-ground
anchors sized & coloured by vulnerability tier · Scale bar · North arrow · Strip labels

**Right panel — Results:**
Auto-generated map legend · Vulnerability ranking table (10 rows with H, dom%, VS,
class badge — threatened species highlighted) · Habitat footprint horizontal bar chart
showing % distribution across all 96 stopovers · 4-metric stats summary

---

## How to Reproduce

### Prerequisites

- QGIS 3.x (tested on 3.40.14-Bratislava)
- Python 3 with PyQGIS

### Steps

1. Open `African_Bird_Habitat_Dependency_Profile.qgz` — all 7 layers load with
   zero relinking.
2. Inspect `habitat_dependency_profile` attribute table to view all 19 computed
   fields per species.
3. Open the Reference Map layout from the Layout Manager to re-export.

### PyQGIS Pseudocode

```python
from collections import defaultdict, Counter
import math

# Phase 1: per-species habitat counts
hab = defaultdict(Counter)
for f in stopover_sites.getFeatures():
    hab[f['species']][f['habitat']] += 1

# Phase 2: Shannon H and Pielou J
H_max = math.log(5)
for sp, counts in hab.items():
    N = sum(counts.values())
    H = -sum((n/N) * math.log(n/N) for n in counts.values() if n > 0)
    S = len(counts)
    J = H / math.log(S) if S > 1 else 0.0
    dom_hab, dom_n = counts.most_common(1)[0]
    dom_pct = dom_n / N

# Phase 3: composite vulnerability score
    VS = ((1 - H/H_max) * 0.40 +
          dom_pct       * 0.30 +
          (1 - S/5)     * 0.15 +
          (1 if threatened else 0) * 0.15)

# Phase 4: classify
    cls = ('High'     if VS >= 0.55 else
           'Moderate' if VS >= 0.40 else
           'Low'      if VS >= 0.25 else
           'Very Low')
```

### Critical Replication Notes

- **Use natural log throughout.** Shannon H is conventionally reported in nats
  (ln) for ecology. Switching to log2 (bits) or log10 changes all numeric values
  but preserves rankings — keep the choice consistent.
- **Skip zero-count habitats** in the Shannon summation. Including them gives
  `0 × ln(0) = NaN` rather than the conventional `0` contribution.
- **Pielou J is undefined when S = 1.** Set to 0.0 explicitly; do not divide by
  `ln(1) = 0`.
- **The output point geometry uses the breeding-ground anchor**, not a centroid
  of stopover sites. This places each star at a stable, unambiguous location
  rather than wandering toward whichever flyway the species happens to use.

---

## File Inventory

| File | Folder | Size | Description |
|---|---|---|---|
| `African_Bird_Habitat_Dependency_Profile.qgz` | Root | 63.5 KB | QGIS project |
| `README.md` | Root | — | This file |
| `migration_routes.gpkg` | `Input_layers/` | 104.0 KB | 27 route lines |
| `stopover_sites.gpkg` | `Input_layers/` | 116.0 KB | 96 stopover sites (primary input) |
| `species_distribution.gpkg` | `Input_layers/` | 112.0 KB | 94 distribution points |
| `threatened_species_priority.gpkg` | `Input_layers/` | 96.0 KB | 30 threatened species |
| `breeding_grounds.gpkg` | `Input_layers/` | 96.0 KB | 10 breeding grounds (output anchor) |
| `wintering_grounds.gpkg` | `Input_layers/` | 96.0 KB | 10 wintering grounds |
| `habitat_dependency_profile.gpkg` | `Output_layer/` | 96.0 KB | 10 scored species records |
| `reference_layout.png` | `Output_layer/` | 600.0 KB | A3 reference map 200 dpi |

---

*African Bird Migration — Habitat Dependency Profile*
*CRS: EPSG:4326  ·  H_max = ln(5) = 1.609 nats*
*VS: Diversity 40% · Dominance 30% · Breadth 15% · Threatened 15%*
*QGIS 3.40.14-Bratislava  ·  PyQGIS Shannon diversity scoring pipeline*

---

## Map Preview

![reference layout](Output_layer/reference_layout.png)

