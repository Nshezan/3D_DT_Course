# Midterm Assignment – Answer Sheet

**Student name:** Naim Fardous Shezan
**Student number:** S3673677
**Date:** 16 December 2026


## 1. Decision Making

### 1.1 Your study case

**Study case:** Windpark ATT (Almelo–Tubbergen–Twenterand), a proposed nine-turbine wind farm between Vriezenveen and Almelo, the Netherlands. The twin covers the placement zone and its surroundings: a terrain model of about 8.4 × 6.8 km with 3,483 buildings.

**Why this area?** First, it is a live planning decision: the developer (Pure Energie) and the Municipality of Almelo must compare turbine layouts and engage residents. Second, the geodata are open (AHN4, 3DBAG, BAG) and no personal data are processed, so the twin can be published. Third, an earlier prototype from my internship at Twinlink gives me reference results to validate against, so course time goes to building an open web twin, a provided service, and an evaluation with users.

**Relation to my internship.** The twin grew out of my internship at Twinlink, where a first prototype for this wind farm was made. For this course I build a new open-source web twin; the processing, the OGC API service, the dashboard, dynamic data and the user test are course work, and the prototype only serves as a reference for validating noise results. Dr. Mila Koeva, the course coordinator, approved the use of my own project data (Option 1).

**What is your Digital Twin goal?**

To let the municipality, the developer and residents compare alternative turbine layouts and see their noise, shadow-flicker and visual impact on real buildings, in a form non-experts understand, and to share the results through an open service.

**What questions can your Digital Twin answer?**

- For a given layout, how many buildings fall in each noise band (dB(A))?
- How do the numbers change if a turbine is moved or switched off?
- How many hours of shadow flicker per year does a dwelling receive?
- What does a resident see from five agreed viewpoints, and which turbines are visible?
- Which of two layouts affects fewer buildings in the highest noise bands?

**Who are your target audience and stakeholders?**

The primary user is a spatial planner in the Municipality of Almelo. Residents are the secondary audience in engagement sessions.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Municipal planner (primary user) | Almelo project team for the wind farm | A defensible comparison of layouts in minutes | Per-building numbers, exportable report, clear assumptions | Medium: uses GIS viewers | High for planning, medium for acoustics |
| Residents | People in Vriezenveen, Geesteren, Albergen and surroundings | To see and hear the farm from their own street | Plain language in Dutch and English, realistic view | Low | Low |
| Developer | Pure Energie (client) | A layout that gains acceptance | Quick what-if moves, honest uncertainty about specifications | Medium | High for wind projects |

**Summary of the user requirements: what are the expected outcomes and measurements?**

The planner wants to move turbines, see noise bands per building and export a report. Residents want a believable impression from where they live. The developer wants plausible layouts. All need to know which numbers are measured, modelled or assumed, because the turbine specifications (hub about 180 m, rotor about 200 m, tip about 280 m, supplier undecided) are not confirmed.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Buildings per noise band | Buildings in each of seven dB(A) bands from an ISO 9613-2 model with an assumed source sound power of 115 dB(A) | Count and % of buildings | Per layout run |
| Buildings above agreed limit | Buildings above a threshold agreed with the municipality, checked against the statutory limit values | Count | Per layout run |
| Shadow flicker | Hours per year at a dwelling from astronomical sun position, worst case without cloud | Hours per year | Per layout run |
| Visibility | Turbines visible from each of five viewpoints by line of sight over terrain and buildings | Count per viewpoint | Per layout run |
| Planner usability | Time to compare two layouts and export the report; target under 10 minutes with two or three test users | Minutes | Once, by 20 January 2027 |

### 1.2 Requirements and functionalities

Following backward chaining (Cárdenas-León et al., 2026a), I start from the planner's decision, derive the indicators above and from them the functionalities. Priorities use MoSCoW.

| ID | Functionality | Indicator served | User need it traces to | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| R1 | Move or switch off turbines and recompute | All | Planner and developer must test alternatives | Must | Planned |
| R2 | Noise heatmap and per-building band report with export | Buildings per noise band | Defensible numbers per building | Must | Planned |
| R3 | Provide results as an OGC API Features service | All | Municipal tools and other systems must reuse results | Must | New |
| R4 | Web dashboard without installation, open-source stack | All | Planners and residents cannot install software | Must | In progress |
| R5 | Five viewpoints with visible-turbine count | Visibility | Residents must see the farm from their street | Should | Planned |
| R6 | Shadow flicker by date and time of day | Shadow flicker | Residents' main concern besides noise | Should | Planned |
| R7 | Dutch and English interface in plain language | Planner usability | Residents with low literacy | Must | Planned |
| R8 | Label values as measured, modelled or assumed | All | Specifications are unconfirmed; trust needs honesty | Should | New |
| R9 | Save, load and compare layouts A and B | Planner usability | Comparison is the core task | Could | Planned |

## 2. Collection and Interactions

### 2.1 Data needs

No personal data are used. "Shareable" refers to this public repository. Licences are as declared by the providers; I verify each dataset page before the final.

| Data needed | Purpose in the Digital Twin | Available? | Open source or proprietary | Source and link | Format | Licence | Shareable | How you will collect or access it |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AHN4 terrain model | Terrain and propagation geometry | Yes | Open | PDOK / ahn.nl | GeoTIFF | Open, free without restrictions | Yes | Download tiles |
| 3DBAG LoD2.2 | Building height and roof shape | Yes | Open | 3dbag.nl | OBJ, CityJSON | CC BY 4.0, "© 3DBAG by tudelft3d and 3DGI" | Yes, with credit | Tile download, merged in QGIS |
| BAG buildings | Building identifier, noise receivers | Yes | Open | PDOK WFS | GeoPackage | Open (Kadaster); check dataset page | Yes after check | WFS, clipped to the area |
| Google Photorealistic 3D Tiles | Visual context, vegetation | Yes | Proprietary terms | Cesium ion | 3D Tiles | Google and Cesium terms | No; token never committed | Streamed with own token |
| Turbine specifications | Dimensions, sound power | Partly, unconfirmed | Client data | Pure Energie | Table | Client data | No; described only | Ask the client to confirm |
| Placement zone, five viewpoints | Turbine zone, viewpoints | Partly, as a map image | Client data | Pure Energie | Image, to be digitised | Client data | No; described only | Digitise to RD New |
| Turbine 3D models | Visualisation | Yes | Open licence | Sketchfab (two models) | glTF, FBX | CC BY 4.0 | Yes, with attribution | Download |
| KNMI wind observations | Dynamic data: wind speed and direction | Planned | Open | KNMI Data Platform | CSV, NetCDF | CC BY 4.0 | Yes, with attribution | API key |

### 2.2 Intellectual property and data sharing

The repository is a public fork, so only the "Yes" rows are committed. Client data and Google tiles are described in `final/data/README.md` with access instructions. The Cesium ion token stays out of version control. Attribution for 3DBAG and the Sketchfab models is kept in the data README. My own code will be released under EUPL-1.2, as planned for the Twinlink project. Values carry a provenance class, following the lecture on neighbourhood twins (Athid, 2026): AHN4 is measured, BAG is registered, 3DBAG heights and noise results are modelled, and turbine specifications and the sound power level are assumed.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

All layers use EPSG:28992 with heights in metres NAP, and one building key, the BAG identifier. The 3DBAG writes it with the prefix NL.IMBAG.Pand., which is stripped before joining. Noise bands, flicker hours and visibility are stored per building on this key,, so other registers can be joined later. Terrain, buildings and turbines share one local frame with its origin at RD New 240000, 487500, which keeps coordinates small in the browser.

### 3.2 How can you process the data?

I clip and merge the open data in QGIS and Python, convert coordinates to the local frame, compute the ISO 9613-2 noise field at every building for the current layout in a Python module (validated against the internship reference results), export the per-building results with the building identifier, and publish them through the OGC API service for the web dashboard.

### 3.3 Flowchart

![Flowchart of the Digital Twin](figures/flowchart.png)

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Terrain and buildings | AHN4 heightmap, 3DBAG LoD2.2 | QGIS, GDAL, Python | Open national data with stable identifiers |
| Visual context | Google Photorealistic 3D Tiles | CesiumJS | Realistic vegetation without own modelling |
| Noise | ISO 9613-2 propagation, building report | Python (NumPy) | Standard method; reproducible and testable against reference results |
| Service | OGC API Features | pygeoapi | Standard, lightweight, documented |
| Web interface | Static HTML modules, scenario controls | CesiumJS, GeoJSON, COG | No installation, open-source stack |

## 4. Insights

### 4.1 UI mockup

![UI mockup of the Digital Twin](figures/ui-mockup.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The planner opens the web dashboard, drags or switches off turbines, and watches the noise heatmap and building counts update. They save the layout, compare it with a second one and export the report. Residents use the same interface with the language switch and jump to the five viewpoints. Clicking a building shows its level, band and distance to the nearest turbine, labelled as modelled.

**What are the expected outcomes?**

A planner compares two layouts in under ten minutes and exports numbers per building. Other systems query the results through an open standard.

## 5. Architecture design

![Architecture of the Digital Twin](figures/architecture.png)

**Services consumed.** PDOK (BAG through WFS), 3DBAG tiles, AHN4 GeoTIFF, Cesium ion for Google Photorealistic 3D Tiles (an OGC 3D Tiles stream), and KNMI wind data (planned).

**Service provided.** A pygeoapi instance implementing OGC API – Features with three collections: `buildings_noise` (level and band per building for the current layout), `turbines` (positions and attributes, flagged as assumed) and `viewpoints`. Output is GeoJSON. Any client or AI agent can filter by bounding box or attribute. Results are computed offline and loaded into the service.

**Justification against alternatives.**

- Static files only, as in the reference web prototype of the neighbourhood twin (Athid, 2026). This needs no server, but offers no filtering, no standard interface and no discovery. I chose pygeoapi because reuse by municipal systems and AI agents is a requirement. Static files remain the fallback.
- GeoServer with WFS and WMS. It styles rasters well but is heavier to run and more verbose. pygeoapi fits my Python tooling and publishes OpenAPI documentation. The noise grid is served as a cloud-optimised GeoTIFF instead.

**Standards.** OGC API – Features (GeoJSON), OGC 3D Tiles (consumed), CityJSON and OBJ for 3DBAG input, glTF for turbine models.

## 6. 3D representation and level of detail

The planner needs correct positions and heights of every building as noise receivers; residents need to recognise their own street and house. I therefore use two levels. For calculation, footprint and height are sufficient: ISO 9613-2 at a building point and shadow flicker depend on position and height, not roof shape. The web twin therefore uses 3DBAG LoD1.3 for the receivers, which gives the same results with smaller files and a faster browser. LoD2.2 is used only for the buildings near the five viewpoints if performance allows, because at eye level roof form helps residents recognise their homes. Turbines are simplified glTF models scaled to the specified dimensions, since fine geometry does not affect the indicators. A higher LoD is not automatically better here.

## 7. Work plan, risks and fallback

The plan runs from 17 December 2026 to 29 January 2027; a working demo is needed by 20 January for the presentation on 22 January.

| Week | Dates | Work |
| --- | --- | --- |
| 1 | 17–23 Dec | Python ISO 9613-2 module, checked against the internship reference results; building report as GeoJSON keyed on the building identifier; repository folders and data README |
| 2 | 24–30 Dec | Reduced holiday capacity: pygeoapi in Docker with the first collection |
| 3 | 31 Dec–6 Jan | Web dashboard reads the service; turbine move and noise bands in the browser |
| 4 | 7–13 Jan | KNMI wind integration; remaining collections; flicker or viewpoints in the web if time allows |
| 5 | 14–20 Jan | User test with two or three people; polish; demo video; slides |
| 6 | 21–29 Jan | Present on 22 January; final report; reproducibility check; tag release; submit on 29 January |

| Risk | Fallback |
| --- | --- |
| Turbine specifications stay unconfirmed | Supplier presets (Vestas, Nordex, Enercon) labelled as assumed |
| pygeoapi hosting takes too long | Static GeoJSON and COG on GitHub Pages, documented as the service |
| Google tiles or token unavailable | 3DBAG buildings and terrain only |
| Own ISO 9613-2 implementation does not match the reference results | Use the precomputed reference results from the internship prototype, exported as GeoJSON and documented as such |
| Web version cannot deliver all functions | Limit it to noise and viewpoints; flicker moves to the final if time allows |
| Files over 100 MB, or client data that may not be published | Git LFS or links; describe data and access in the data README |
| Limited time over the holidays and next to thesis work | Prioritise R1–R4 (Must items); drop R9 first |

## References

Athid, R. (2026). _Building a European neighbourhood-level digital twin from open data_ [Lecture notes]. 3D Modelling for City Digital Twins, ITC, University of Twente.

Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to start with urban digital twins? Backward-chaining key indicators for cross-sector water, heat, and housing impact analysis. _Computers, Environment and Urban Systems, 131_, 102512. https://doi.org/10.1016/j.compenvurbsys.2026.102512
