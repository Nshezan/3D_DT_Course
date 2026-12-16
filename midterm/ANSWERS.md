# Midterm Assignment – Answer Sheet
 
**Student name:** Naim Fardous Shezan
**Student number:** S3673677
**Date:** 16 December 2026
 
## Preparation: existing Digital Twins
 
### Example 1: Amsterdam Energy Atlas
 
**Link for access:** https://amsterdamsmartcity.com/projects/energy-atlas
 
| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | Make residents aware of their energy use and show where savings and renewable energy are possible. |
| What questions can it answer? | How much energy does a neighbourhood use? Where are solar or wind opportunities? Where can waste heat be reused? |
| What is positive? | Open data on an interactive map, several partners, and a method that can be reused elsewhere. |
| What would you have done differently? | Publish measurable targets and update dates, and keep the atlas visibly available. |
| Who are the target audience and stakeholders? | Citizens, companies and developers; partners include TNO, Liander, Waternet, the City of Amsterdam and Vattenfall-Nuon. |
| How are outcomes measured? | The page gives no metrics; effects are qualitative (awareness, waste-heat opportunities found). |
 
### Example 2: 3DBAG
 
**Link for access:** https://3dbag.nl
 
| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | Provide open 3D building models of the Netherlands in LoD1.2, 1.3 and 2.2. |
| What questions can it answer? | The height, roof type and roof area of a building, as a base for energy, noise or flood analysis. |
| What is positive? | Free (CC BY 4.0), nationwide, stable BAG identifiers, many formats and services (CityJSON, GeoPackage, OBJ, 3D Tiles, WFS). |
| What would you have done differently? | Show data quality and scan year in the viewer; buildings built after the scan have no height. |
| Who are the target audience and stakeholders? | Planners, researchers, developers and municipalities; produced by 3DGI and TU Delft. |
| How are outcomes measured? | The viewer states no outcome metrics; quality is visible through attributes such as the point-cloud source. |
 
## 1. Decision Making
 
### 1.1 Your study case
 
**Study case:** Windpark ATT (Almelo–Tubbergen–Twenterand), a proposed nine-turbine wind farm between Vriezenveen and Almelo, the Netherlands. The twin covers the placement zone and its surroundings: a terrain model of about 8.4 × 6.8 km with 3,483 buildings.
 
**Why this area?** First, it is a live planning decision: the developer (Pure Energie) and the Municipality of Almelo must compare turbine layouts and engage residents. Second, all geodata are open (AHN4, 3DBAG, BAG) and no personal data are processed, so the twin can be published. Third, a working prototype exists from my internship at Twinlink, so course time goes to what is missing: a provided service, web access without installation, and an evaluation with users.
 
**Relation to my internship.** The Unity desktop twin (terrain, buildings, turbines, noise heatmap, dashboard) and the Meta Quest VR build were made during the internship. New in this course: the provided OGC API service, the open-source web dashboard, dynamic-data integration and the user test. Dr. Mila Koeva, the course coordinator, approved the use of my own project data (Option 1).
 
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
 
The planner wants to move turbines, see noise bands for every building and export a report. Residents want a believable impression from where they live. The developer wants to see which layouts are plausible. All need to know which numbers are measured, modelled or assumed, because the turbine specifications (hub about 180 m, rotor about 200 m, tip about 280 m, supplier undecided) are not confirmed.
 
**How will you measure these outcomes?**
 
| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Buildings per noise band | Buildings in each of seven dB(A) bands from an ISO 9613-2 model with an assumed source sound power of 115 dB(A) | Count and % of buildings | Per layout run |
| Buildings above agreed limit | Buildings above a threshold agreed with the municipality, checked against the statutory limit values | Count | Per layout run |
| Shadow flicker | Hours per year at a dwelling from astronomical sun position, worst case without cloud | Hours per year | Per layout run |
| Visibility | Turbines visible from each of five viewpoints by line of sight over terrain and buildings | Count per viewpoint | Per layout run |
| Planner usability | Time to compare two layouts and export the report; target under 10 minutes with two or three test users | Minutes | Once, by 20 January 2027 |
 
### 1.2 Requirements and functionalities
 
Following backward chaining (Cárdenas-León et al., 2026a), I start from the planner's decision (which layout to propose), derive the indicators above and from them the functionalities. Priorities use MoSCoW.
 
| ID | Functionality | Indicator served | User need it traces to | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| R1 | Move or switch off turbines and recompute | All | Planner and developer must test alternatives | Must | Built (desktop); web planned |
| R2 | Noise heatmap and per-building band report with export | Buildings per noise band | Defensible numbers per building | Must | Built (desktop) |
| R3 | Provide results as an OGC API Features service | All | Municipal tools and other systems must reuse results | Must | New |
| R4 | Web dashboard without installation, open-source stack | All | Planners and residents cannot install a Unity build | Should | In progress |
| R5 | VR walk-through at real vantage points | Visibility | Residents must see the farm from their street | Should | Built (Meta Quest) |
| R6 | Shadow flicker by date and time of day | Shadow flicker | Residents' main concern besides noise | Should | Desktop, on the sun-position engine |
| R7 | Dutch and English interface in plain language | Planner usability | Residents with low literacy | Must | Built (desktop) |
| R8 | Label values as measured, modelled or assumed | All | Specifications are unconfirmed; trust needs honesty | Should | New |
| R9 | Save, load and compare layouts A and B | Planner usability | Comparison is the core task | Could | Save and load built; compare new |
 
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
| Placement zone, five VR viewpoints | Turbine zone, viewpoints | Partly, as a map image | Client data | Pure Energie | Image, to be digitised | Client data | No; described only | Digitise to RD New |
| Turbine 3D models | Visualisation | Yes | Open licence | Sketchfab (two models) | glTF, FBX | CC BY 4.0 | Yes, with attribution | Download |
| KNMI wind observations | Dynamic data: wind speed and direction | Planned | Open | KNMI Data Platform | CSV, NetCDF | CC BY 4.0 | Yes, with attribution | API key |
 
### 2.2 Intellectual property and data sharing
 
The repository is a public fork, so only the "Yes" rows are committed. Client data and Google tiles are described in `final/data/README.md` with access instructions. The Cesium ion token stays out of version control. Attribution for 3DBAG, the Sketchfab models and the turbine audio (Pixabay licence, not redistributed) is kept in the data README. My own code will be released under EUPL-1.2, as planned for the Twinlink project. Values carry a provenance class, following the lecture on neighbourhood twins (Athid, 2026): AHN4 is measured, BAG is registered, 3DBAG heights and noise results are modelled, and turbine specifications and the sound power level are assumed.
 
## 3. Process and Analysis
 
### 3.1 How can the data interact with each other?
 
All layers use EPSG:28992 with heights in metres NAP, and one building key, the BAG identifier. The 3DBAG writes it with the prefix NL.IMBAG.Pand., which is stripped before joining. Noise bands, flicker hours and visibility are stored per building on this key, so other registers, such as energy labels, can be joined later. Terrain, buildings and turbines share one Unity frame converted from RD New (origin 240000, 487500).
 
### 3.2 How can you process the data?
 
I clip and merge the open data in QGIS and Python, convert coordinates to the Unity frame, compute the ISO 9613-2 noise field at every building for the current layout, export the per-building results with the building identifier, and publish them through the OGC API service for the web dashboard.
 
### 3.3 Flowchart
 
![Flowchart of the Digital Twin](figures/flowchart.png)
 
Blue steps exist from the internship; green steps are new in this course.
 
### 3.4 Methods and tools
 
| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Terrain and buildings | AHN4 heightmap, 3DBAG LoD2.2 | QGIS, GDAL, Python, Unity | Open national data with stable identifiers |
| Visual context | Google Photorealistic 3D Tiles | Cesium for Unity, CesiumJS | Realistic vegetation without own modelling |
| Noise | ISO 9613-2 propagation, building report | C# in Unity | Standard method; the engine already works |
| Service | OGC API Features | pygeoapi | Standard, lightweight, documented |
| Web interface | Static HTML modules, scenario controls | CesiumJS, GeoJSON, COG | No installation, open-source stack |
| VR | OpenXR standalone build | Meta Quest | Residents walk around without a PC |
 
## 4. Insights
 
### 4.1 UI mockup
 
![UI mockup of the Digital Twin](figures/ui-mockup.png)
 
### 4.2 User interaction and expected outcomes
 
**How does the user interact with the Digital Twin?**
 
The planner opens the web dashboard, drags turbines on the map or switches them off, and watches the noise heatmap and building counts update. They save the layout, compare it with a second one and export the building report. Residents use the same interface with the language switch, or the VR build at five viewpoints. Clicking a building shows its level, band and distance to the nearest turbine, labelled as modelled.
 
**What are the expected outcomes?**
 
A planner compares two layouts in under ten minutes and exports numbers per building. Residents get a clear impression of the farm. Other systems query the results through an open standard.
 
## 5. Architecture design
 
![Architecture of the Digital Twin](figures/architecture.png)
 
**Services consumed.** PDOK (BAG through WFS), 3DBAG tiles, AHN4 GeoTIFF, Cesium ion for Google Photorealistic 3D Tiles (an OGC 3D Tiles stream), and KNMI wind data (planned).
 
**Service provided.** A pygeoapi instance implementing OGC API – Features with three collections: `buildings_noise` (level and band per building for the current layout), `turbines` (positions and attributes, flagged as assumed) and `viewpoints`. Output is GeoJSON. Any client, dashboard or AI agent can filter by bounding box or attribute, for example all buildings above a chosen band. Results are computed offline and loaded into the service.
 
**Justification against alternatives.**
 
- Static files only, as in the reference web prototype of the neighbourhood twin (Athid, 2026). This needs no server and is free to host, but offers no filtering, no standard interface and no discovery, so other tools must know the file layout. I chose pygeoapi because reuse by municipal systems and AI agents is a requirement. Static files remain the fallback.
- GeoServer with WFS and WMS. It styles rasters well but is heavier to run, and WFS output is more verbose. pygeoapi fits my Python tooling and publishes OpenAPI documentation. The noise grid is served as a cloud-optimised GeoTIFF instead of a WMS layer.
 
**Standards.** OGC API – Features (GeoJSON), OGC 3D Tiles (consumed), CityJSON and OBJ for 3DBAG input, glTF for turbine models.
 
## 6. 3D representation and level of detail
 
The planner needs correct positions and heights of every building as noise receivers; residents need to recognise their own street and house. I therefore use two levels. The desktop and VR twin use 3DBAG LoD2.2, because at eye level roof form helps residents recognise their homes. For calculation and the web dashboard, footprint and height are sufficient: ISO 9613-2 at a building point and shadow flicker depend on position and height, not roof shape. The web dashboard will therefore use LoD1.3, which gives the same results with smaller files and faster browsers. Terrain is AHN4; vegetation comes from the Google tiles. Turbines are simplified glTF models scaled to the specified dimensions, since fine geometry does not affect the indicators. A higher LoD is not automatically better here.
 
## 7. Work plan, risks and fallback
 
The plan runs from 17 December 2026 to 29 January 2027. The presentation is on 22 January, so a working demo is needed by 20 January.
 
| Week | Dates | Work |
| --- | --- | --- |
| 1 | 17–23 Dec | Export the building report as GeoJSON keyed on the building identifier; set up repository folders and data README |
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
| Web version cannot match all desktop functions | Limit the web to noise and viewpoints; Unity stays the reference |
| Files over 100 MB, or client data that may not be published | Git LFS or links; describe data and access in the data README |
| Limited time over the holidays and next to thesis work | Prioritise R1–R4 (Must items); drop R9 first |
 
## References
 
Athid, R. (2026). _Building a European neighbourhood-level digital twin from open data_ [Lecture notes]. 3D Modelling for City Digital Twins, ITC, University of Twente.
 
Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to start with urban digital twins? Backward-chaining key indicators for cross-sector water, heat, and housing impact analysis. _Computers, Environment and Urban Systems, 131_, 102512. https://doi.org/10.1016/j.compenvurbsys.2026.102512
 
