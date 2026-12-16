# Midterm Assignment – Answer Sheet

**Student name:** Naim Fardous Shezan
**Student number:** S3673677
**Date:** 16 December 2026

## 1. Decision Making

### 1.1 Your study case

**Study case:** Windpark ATT (Almelo–Tubbergen–Twenterand), a proposed nine-turbine wind farm between Vriezenveen and Almelo, the Netherlands. The twin covers the placement zone and its surroundings: a terrain model of about 8.4 × 6.8 km with 3,483 buildings.

**Why this area?** First, it is a live planning decision: the developer (Pure Energie) and the Municipality of Almelo must compare turbine layouts and engage residents. Second, the geodata are open (AHN4, 3DBAG, BAG) and no personal data are processed, so the twin can be published. Third, a first web version already exists, so course time goes to what is missing: a provided service, dynamic data, honest labelling of every value, and an evaluation with users.

**Relation to my internship.** The web dashboard (Vite, TypeScript, three.js) started during my internship at Twinlink. It already shows noise per building, visibility, shadow flicker, tree screening, address search and a layout search with ranking. In this course I extend it with an OGC API service, a per-building report keyed on the BAG identifier, KNMI data, provenance labels and a user test. Dr. Mila Koeva, the course coordinator, approved the use of my own project data (Option 1).

**What is your Digital Twin goal?**

To let the municipality, the developer and residents compare alternative turbine layouts and see noise, shadow flicker and visibility at real buildings, from any address, in a form non-experts understand, and to share the results through an open service.

**What questions can your Digital Twin answer?**

- For a given layout, how many buildings fall in each noise band (dB(A))?
- How do the numbers change if a turbine is moved or switched off?
- How many hours of shadow flicker per year does a dwelling receive, and does it exceed the norm?
- For a given address, which turbines are visible, and how much noise and flicker does the house get?
- Which of layouts A, B and C affects fewer buildings in the highest noise bands?

**Who are your target audience and stakeholders?**

The primary user is a spatial planner in the Municipality of Almelo. Residents are the secondary audience in engagement sessions.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Municipal planner (primary user) | Almelo project team for the wind farm | A defensible comparison of layouts in minutes | Per-building numbers, exportable report, clear assumptions | Medium: uses GIS viewers | High for planning, medium for acoustics |
| Residents | People in Vriezenveen, Geesteren, Albergen and surroundings | To type their own address and see the farm from their street | Plain language in Dutch and English, a realistic view | Low | Low |
| Developer | Pure Energie (client) | A layout that gains acceptance | Quick what-if moves, honest uncertainty about specifications | Medium | High for wind projects |

**Summary of the user requirements: what are the expected outcomes and measurements?**

The planner wants to move turbines, see noise bands for every building and export a report. Residents want to look up their own address and get a believable impression. The developer wants plausible layouts. All need to know which numbers are measured, modelled or assumed, because the turbine specifications (hub about 180 m, rotor about 200 m, tip about 280 m, supplier undecided) are not confirmed.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Buildings per noise band | Buildings in each of seven dB(A) bands from a simplified ISO 9613-2 model with an assumed source sound power of 115 dB(A) | Count and % of buildings | Per layout run |
| Buildings above agreed limit | Buildings above a threshold agreed with the municipality, checked against the statutory limit values | Count | Per layout run |
| Shadow flicker | Hours per year at a dwelling from astronomical sun position, weighted by monthly sunshine; checked against the norm of 17 days over 20 minutes or 5 h 40 min per year | Hours per year, days | Per layout run |
| Visibility | Turbines visible from each building by line of sight over terrain, buildings and trees | Count per building | Per layout run |
| Planner usability | Time to compare two layouts and export the report; target under 10 minutes with two or three test users | Minutes | Once, by 20 January 2027 |

### 1.2 Requirements and functionalities

Following backward chaining (Cárdenas-León et al., 2026a), I start from the planner's decision, derive the indicators above and from them the functionalities. Priorities use MoSCoW. "Built" means present in the web dashboard at the start of the course.

| ID | Functionality | Indicator served | User need it traces to | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| R1 | Move or switch off turbines and recompute | All | Planner and developer must test alternatives | Must | Built |
| R2 | Noise heatmap and per-building band counts | Buildings per noise band | Defensible numbers per building | Must | Built |
| R3 | Report per building (noise, flicker, visibility) with export, keyed on the BAG identifier | All | Numbers must be reusable in municipal tools | Must | New |
| R4 | Provide results as an OGC API Features service | All | Other systems and AI agents must reuse results | Must | New |
| R5 | Address search with noise, visible turbines and flicker at the house | Visibility, flicker | Residents want to check their own home | Should | Built |
| R6 | Shadow flicker with norm check | Shadow flicker | Residents' main concern besides noise | Should | Built |
| R7 | Layouts A, B and C with ranking (TOPSIS) | Buildings per noise band | Comparison is the core task | Should | Built |
| R8 | Dutch and English interface in plain language | Planner usability | Residents with low literacy | Must | Built |
| R9 | Label values as measured, modelled or assumed | All | Specifications are unconfirmed; trust needs honesty | Should | New |
| R10 | Replace estimated sunshine shares with KNMI observations | Shadow flicker | Expected flicker hours must rest on data | Could | New |

## 2. Collection and Interactions

### 2.1 Data needs

No personal data are used. "Shareable" refers to this public repository. Licences are as declared by the providers; I verify each dataset page before the final.

| Data needed | Purpose in the Digital Twin | Available? | Open source or proprietary | Source and link | Format | Licence | Shareable | How you will collect or access it |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AHN4 terrain and surface models | Terrain, obstacles for visibility, tree screening | Yes | Open | PDOK / ahn.nl | GeoTIFF | Open, free without restrictions | Yes | Download tiles |
| 3DBAG LoD2.2 | Building height and roof shape | Yes | Open | 3dbag.nl | OBJ, CityJSON | CC BY 4.0, "© 3DBAG by tudelft3d and 3DGI" | Yes, with credit | Tile download, merged in QGIS |
| BAG buildings | Building identifier, noise receivers | Yes | Open | PDOK WFS | GeoPackage | Open (Kadaster); check dataset page | Yes after check | WFS, clipped to the area |
| PDOK Locatieserver | Address search | Yes | Open | PDOK | JSON (API) | Open; check service page | Not stored | Live requests from the browser |
| Google Photorealistic 3D Tiles | Optional visual context | Yes | Proprietary terms | Cesium ion | 3D Tiles | Google and Cesium terms | No; token never committed | Streamed with own token, off by default |
| Turbine specifications and positions | Dimensions, sound power, layout | Partly, unconfirmed | Client data | Pure Energie | Table, CSV | Client data | No; described only | Ask the client to confirm |
| Turbine 3D models | Visualisation | Yes | Open licence | Sketchfab (two models) | glTF, FBX | CC BY 4.0 | Yes, with attribution | Download |
| KNMI observations | Dynamic data: wind and sunshine duration | Planned | Open | KNMI Data Platform | CSV, NetCDF | CC BY 4.0 | Yes, with attribution | API key |

### 2.2 Intellectual property and data sharing

The repository is a public fork, so only the "Yes" rows are committed. Client data and Google tiles are described in `final/data/README.md` with access instructions. The Cesium ion token stays out of version control. Attribution for 3DBAG and the Sketchfab models is kept in the data README. My own code will be released under EUPL-1.2. Large building files are linked or stored with Git LFS if they exceed 100 MB. Values carry a provenance class, following the lecture on neighbourhood twins (Athid, 2026): AHN4 is measured, BAG is registered, 3DBAG heights and noise results are modelled, and turbine specifications and the sound power level are assumed.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

All layers use EPSG:28992 with heights in metres NAP, and one building key, the BAG identifier. The 3DBAG writes it with the prefix NL.IMBAG.Pand., which is stripped before joining. Noise bands, flicker hours and visibility are stored per building on this key, so other registers can be joined later. Addresses from the Locatieserver resolve to the same building through the address object. Terrain, buildings and turbines share one local frame with its origin at RD New 240000, 487500, which keeps coordinates small in the browser.

### 3.2 How can you process the data?

I clip and merge the open data in QGIS and Python and convert coordinates to the local frame. In the browser the twin computes the simplified ISO 9613-2 noise field, visibility and shadow flicker at every building for the current layout. I export these per-building results with the building identifier and publish them through the OGC API service, from which the web dashboard and other clients read.

### 3.3 Flowchart

![Flowchart of the Digital Twin](figures/flowchart.png)

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Terrain and buildings | AHN4 heightmap, 3DBAG LoD2.2 | QGIS, GDAL, Python | Open national data with stable identifiers |
| Noise | Simplified ISO 9613-2: divergence, atmospheric absorption, ground effect; one broadband level of 115 dB(A) | TypeScript | Standard method; fast enough for live updates |
| Visibility | Line of sight from each building over terrain, buildings and trees | TypeScript, AHN4 surface | Answers what a resident can see from their house |
| Shadow flicker | Sun position, weighted by monthly sunshine, checked against the norm | TypeScript | Compares directly with the legal norm |
| Layout comparison | Candidate positions per turbine, ranking with TOPSIS | TypeScript | Transparent multi-criteria ranking |
| Address search | PDOK Locatieserver | Browser requests | Official, free address data |
| Service | OGC API Features | pygeoapi | Standard, lightweight, documented |
| Web interface | Browser app with scenario controls | Vite, TypeScript, three.js | No installation, open-source stack |

## 4. Insights

### 4.1 UI mockup

![UI mockup of the Digital Twin](figures/ui-mockup.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The planner opens the web dashboard, drags or switches off turbines, and watches the noise heatmap and building counts update. They compare layouts A, B and C with the ranking and export the report. A resident types an address in the search bar, and the view flies to the house and shows its noise level, the turbines in view and its flicker hours. Clicking any building shows its level, band and distance to the nearest turbine, labelled as modelled. The interface switches between Dutch and English.

**What are the expected outcomes?**

A planner compares two layouts in under ten minutes and exports numbers per building. Other systems query the results through an open standard.

## 5. Architecture design

![Architecture of the Digital Twin](figures/architecture.png)

**Services consumed.** PDOK (BAG through WFS, and the Locatieserver for addresses), 3DBAG tiles, AHN4 GeoTIFF, Cesium ion for the optional Google Photorealistic 3D Tiles (an OGC 3D Tiles stream), and KNMI data (planned).

**Service provided.** A pygeoapi instance implementing OGC API – Features with three collections: `buildings_noise` (noise level and band, flicker hours and visible turbines per building for the current layout), `turbines` (positions and attributes, flagged as assumed) and `layouts` (layouts A, B and C with their ranking). Output is GeoJSON. Any client or AI agent can filter by bounding box or attribute. Results are computed in the twin and loaded into the service.

**Justification against alternatives.**

- Static files only, as in the reference web prototype of the neighbourhood twin (Athid, 2026). This needs no server, but offers no filtering, no standard interface and no discovery. I chose pygeoapi because reuse by municipal systems and AI agents is a requirement. Static files remain the fallback.
- GeoServer with WFS and WMS. It styles rasters well but is heavier to run and more verbose. pygeoapi fits my Python tooling and publishes OpenAPI documentation. The noise grid is served as a cloud-optimised GeoTIFF instead.

**Standards.** OGC API – Features (GeoJSON), OGC 3D Tiles (consumed), CityJSON and OBJ for 3DBAG input, glTF for turbine models.

## 6. 3D representation and level of detail

The planner needs correct positions and heights of every building as noise receivers; residents need to recognise their own house when they search an address. Calculation needs only footprint and height: noise at a building point, visibility and shadow flicker depend on position and height, not roof shape. The twin shows 3DBAG LoD2.2 buildings so that roof form helps residents recognise their homes. If browser performance suffers, LoD1.3 gives the same numbers with smaller files and is the fallback. Turbines are simplified glTF models scaled to the specified dimensions, since fine geometry does not affect the indicators. A higher LoD is not automatically better here.

## 7. Work plan, risks and fallback

The plan runs from 17 December 2026 to 29 January 2027. The presentation is on 22 January, so a working demo is needed by 20 January.

| Week | Dates | Work |
| --- | --- | --- |
| 1 | 17–23 Dec | Per-building report as GeoJSON keyed on the BAG identifier; repository folders and data README |
| 2 | 24–30 Dec | Reduced holiday capacity: pygeoapi in Docker with the `buildings_noise` collection |
| 3 | 31 Dec–6 Jan | Dashboard reads the service; provenance labels |
| 4 | 7–13 Jan | KNMI integration for sunshine and wind; `turbines` and `layouts` collections |
| 5 | 14–20 Jan | User test with two or three people; polish; demo video; slides |
| 6 | 21–29 Jan | Present on 22 January; final report; reproducibility check; tag release; submit on 29 January |

| Risk | Fallback |
| --- | --- |
| Turbine specifications stay unconfirmed | Supplier presets (Vestas, Nordex, Enercon) labelled as assumed |
| pygeoapi hosting takes too long | Static GeoJSON and COG on GitHub Pages, documented as the service |
| Google tiles or token unavailable | 3DBAG buildings and terrain only |
| KNMI data unavailable or hard to join | Keep the estimated monthly sunshine shares, labelled as assumed |
| Files over 100 MB, or client data that may not be published | Git LFS or links; describe data and access in the data README |
| Limited time over the holidays and next to thesis work | Prioritise R3 and R4 (the new Must items); drop R10 first |

## References

Athid, R. (2026). _Building a European neighbourhood-level digital twin from open data_ [Lecture notes]. 3D Modelling for City Digital Twins, ITC, University of Twente.

Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to start with urban digital twins? Backward-chaining key indicators for cross-sector water, heat, and housing impact analysis. _Computers, Environment and Urban Systems, 131_, 102512. https://doi.org/10.1016/j.compenvurbsys.2026.102512
