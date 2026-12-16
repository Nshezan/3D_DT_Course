# Midterm Assignment – Answer Sheet
 
**Student name:** Naim Fardous Shezan
**Student number:** [CONFIRM: your S number]
**Date:** 16 December 2026
 
<!-- Drafting notes (delete before submitting): every [CONFIRM: ...] marks a fact I could not verify. Resolve or delete each one. The section "Preparation: existing Digital Twins" is part of the template but not of the rubric: fill it in if time allows, or delete it. -->
 
## Preparation: existing Digital Twins
 
### Example 1: _name of the Digital Twin_
 
**Link for access:** _URL_
 
| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |
 
### Example 2: _name of the Digital Twin_
 
**Link for access:** _URL_
 
| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |
 
## 1. Decision Making
 
### 1.1 Your study case
 
**Study case:** Windpark ATT (Almelo–Tubbergen–Twenterand), a proposed nine-turbine wind farm in the area between Vriezenveen and Almelo, the Netherlands. The twin covers the placement zone and its surroundings (a terrain model of about 8.4 × 6.8 km with roughly 3,500 buildings) [CONFIRM: area and building count].
 
**Why this area?** Three reasons. First, it is a live planning decision: the developer (Pure Energie) and the Municipality of Almelo need to compare turbine layouts and to engage residents. Second, all geodata I need are open (AHN4, 3DBAG, BAG), and the twin processes no personal data, so it can be published. Third, a working prototype exists from my internship at Twinlink, so the course time can go to what is missing: a provided service, web access without installation, and an evaluation with users.
 
**Relation to my internship.** The Unity desktop twin (terrain, buildings, turbines, noise heatmap, dashboard) and the Meta Quest VR build were made during the internship. New work for this course: the provided OGC API service, the open-source web dashboard, the dynamic-data integration and the user test. The final report will state per component what is old and what is new, and the commit history in this repository starts with the course work. Dr. Mila Koeva approved the use of own project data (Option 1) [CONFIRM: date and form of approval].
 
**What is your Digital Twin goal?**
 
To let the municipality, the developer and residents compare alternative turbine layouts and see their noise, shadow-flicker and visual impact on real buildings, in a form that non-experts can understand, and to share the results through an open service.
 
**What questions can your Digital Twin answer?**
 
- For a given layout, how many buildings fall in each noise band (dB(A))?
- How do these numbers change if a turbine is moved or switched off?
- How many hours of shadow flicker per year does a selected dwelling receive? [CONFIRM: implemented]
- What does a resident see from five agreed viewpoints, and which turbines are visible? [CONFIRM: implemented]
- Which of two layouts affects fewer buildings in the highest noise bands?
 
**Who are your target audience and stakeholders?**
 
The primary user is a spatial planner or project team member at the Municipality of Almelo. Residents are the secondary audience in engagement sessions.
 
| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Municipal planner (primary user) | Almelo project team handling the wind farm | A defensible comparison of layouts in minutes; fewer objections | Per-building numbers, exportable report, clear assumptions | Medium: uses GIS viewers | High for planning, medium for acoustics |
| Residents | People in Vriezenveen, Geesteren, Albergen and surroundings | To see and hear what the farm would be like from their street | Plain language (Dutch and English), realistic view, no jargon | Low: little experience with maps | Low |
| Developer | Pure Energie, client contact Noah | Layout within the allowed zone that gains acceptance | Quick what-if moves, honest uncertainty about turbine specifications | Medium | High for wind projects |
 
**Summary of the user requirements: what are the expected outcomes and measurements?**
 
The planner wants to move turbines, see updated noise bands for every building, and export a report for discussion. Residents want a believable impression of the farm from where they live, in plain language. The developer wants to see quickly which layouts are plausible. All three need to know which numbers are measured, modelled or assumed, because the turbine specifications (hub about 180 m, rotor about 200 m, tip about 280 m, supplier undecided) are not yet confirmed.
 
**How will you measure these outcomes?**
 
| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Buildings per noise band | Buildings in each of seven dB(A) bands, from an ISO 9613-2 model with an assumed source sound power of 115 dB(A) | Count and % of buildings | Per layout run |
| Buildings above agreed limit | Buildings above a threshold agreed with the municipality; the statutory limit values for wind turbine noise must be checked before use | Count | Per layout run |
| Shadow flicker | Hours per year at a selected dwelling, from astronomical sun position, worst case without cloud [CONFIRM: implemented] | Hours per year | Per layout run |
| Visibility | Turbines visible from each of five viewpoints, by line of sight over terrain and buildings [CONFIRM: implemented] | Count per viewpoint | Per layout run |
| Planner usability | Time for a planner to compare two layouts and export the report; target under 10 minutes in a test with two or three users | Minutes | Once, by 20 January 2027 |
 
### 1.2 Requirements and functionalities
 
Following the backward-chaining method (Cárdenas-León et al., 2026a), I start from the planner's decision (which layout to propose), derive the indicators above, and from them the functionalities. Priorities use MoSCoW.
 
| ID | Functionality | Indicator served | User need it traces to | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| R1 | Move or switch off turbines and recompute | All | Planner and developer must test alternatives | Must | Built (desktop); web planned |
| R2 | Noise heatmap and per-building band report with export | Buildings per noise band | Defensible numbers per building | Must | Built (desktop) |
| R3 | Provide results as an OGC API Features service | All | Municipal tools and other systems must reuse the results | Must | New |
| R4 | Web dashboard without installation, open-source stack | All | Planners and residents cannot install a Unity build | Should | In progress |
| R5 | VR walk-through at real vantage points | Visibility | Residents must see the farm from their street | Should | Built (Meta Quest) |
| R6 | Shadow flicker by date and time | Shadow flicker | Residents' main concern besides noise | Should [CONFIRM] | [CONFIRM] |
| R7 | Dutch and English interface with plain-language labels | Planner usability | Residents with low literacy | Must | Built (desktop) |
| R8 | Label each value as measured, modelled or assumed | All | Specifications are unconfirmed; trust requires honesty | Should | New |
| R9 | Save and load layouts, compare A and B | Planner usability | Comparison is the core task | Could | Save and load built; compare new |
 
## 2. Collection and Interactions
 
### 2.1 Data needs
 
All sources can be used without personal data. The column "Shareable" refers to publication in this public repository. Licences are as declared by the providers; I will verify each dataset page before the final.
 
| Data needed | Purpose in the Digital Twin | Available? | Open source or proprietary | Source and link | Format | Licence | Shareable | How you will collect or access it |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AHN4 terrain model (DTM) | Terrain and sound propagation geometry | Yes | Open | PDOK / ahn.nl | GeoTIFF | Open data, free without restrictions | Yes | Download tiles for the area |
| 3DBAG LoD2.2 | Buildings: height, roof shape | Yes | Open | 3dbag.nl | OBJ, CityJSON tiles | CC BY 4.0, credit "© 3DBAG by tudelft3d and 3DGI" | Yes, with credit | Tile download, merged in QGIS |
| BAG buildings | Stable building identifier (pand_id), receivers | Yes | Open | PDOK WFS | GeoJSON, GeoPackage | Open data (Kadaster); check dataset page | Yes after check | WFS request, clipped to the area |
| Google Photorealistic 3D Tiles | Visual context, vegetation | Yes | Proprietary terms | Cesium ion | 3D Tiles | Google and Cesium terms | No: access only, token never committed | Streamed with own token |
| Turbine specifications | Turbine dimensions and sound power | Partly, unconfirmed | Client data | Pure Energie | Table | Client data | No until confirmed; described only | Request confirmation from the client |
| Placement zone and five VR viewpoints | Turbine zone, viewpoints | Partly, as a map image | Client data | Pure Energie | Image to coordinates | Client data | No; described only | Digitise to RD New |
| Wind turbine 3D models | Turbine visualisation | Yes | Open licence | Sketchfab (two models) | glTF / FBX | CC BY 4.0 | Yes, with attribution | Download |
| KNMI wind observations | Dynamic data: wind speed and direction | Planned | Open | KNMI Data Platform | CSV, NetCDF | CC BY 4.0 | Yes, with attribution | API key from the developer portal [CONFIRM: use in final] |
 
### 2.2 Intellectual property and data sharing
 
The repository is a public fork, so only the "Yes" rows above are committed. Client data (turbine specifications, viewpoints) and Google tiles are described in `final/data/README.md` with instructions for access. Credentials such as the Cesium ion token stay out of version control. Attribution for 3DBAG, the Sketchfab models and the turbine audio (Pixabay licence, not redistributed) is kept in the data README. I intend to release my own code under EUPL-1.2 [CONFIRM: agreement with Twinlink on publication and licence]. Values are labelled by provenance, following the lecture on neighbourhood twins (Athid et al., 2026): AHN4 is measured, BAG is registered, 3DBAG heights and noise results are modelled, and turbine specifications and the sound power level are assumed.
 
## 3. Process and Analysis
 
### 3.1 How can the data interact with each other?
 
All layers share the national coordinate system (EPSG:28992, heights in metres NAP) and one building key, the BAG building identifier. The 3DBAG writes it with the prefix NL.IMBAG.Pand., so the prefix is stripped before joining. Noise bands, flicker hours and visibility are stored per building on this key, which also allows later joins with other registers, for example energy labels. Terrain, buildings and turbines are placed in one local Unity frame converted from RD New (origin 240000, 487500).
 
### 3.2 How can you process the data?
 
1. Clip AHN4, 3DBAG and BAG to the area in QGIS and Python; merge the 3DBAG tiles.
2. Convert coordinates from RD New to the Unity world frame and import terrain and buildings.
3. Place the turbines from the layout file and compute the noise field with ISO 9613-2 at every building.
4. Summarise per building and per band; export CSV and GeoJSON with the building identifier.
5. Publish the exported layers through the OGC API service and read them in the web dashboard.
 
### 3.3 Flowchart
 
![Flowchart of the Digital Twin](figures/flowchart.png)
 
Blue steps exist from the internship; green steps are new in this course.
 
### 3.4 Methods and tools
 
| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Terrain and buildings | AHN4 heightmap, 3DBAG LoD2.2 | QGIS, GDAL, Python, Unity | Open national data with stable identifiers |
| Visual context | Google Photorealistic 3D Tiles | Cesium for Unity, CesiumJS | Realistic vegetation and surroundings without own modelling |
| Noise | ISO 9613-2 propagation, building report | C# in Unity | Standard method; reuses the working engine |
| Service | OGC API Features | pygeoapi | Standard, lightweight, documented API |
| Web interface | Static HTML modules, scenario controls | CesiumJS, GeoJSON, COG | No install, open-source stack |
| VR | OpenXR standalone build | Meta Quest | Residents walk around without a PC |
 
## 4. Insights
 
### 4.1 UI mockup
 
![UI mockup of the Digital Twin](figures/ui-mockup.png)
 
### 4.2 User interaction and expected outcomes
 
**How does the user interact with the Digital Twin?**
 
The planner opens the web dashboard, drags turbines on the map or switches them off, and watches the noise heatmap and the building counts per band update. They save the layout, compare it with a second layout, and export the building report. Residents use the same interface with the language switch, or the VR build at five viewpoints. Clicking a building shows its level, band and distance to the nearest turbine, labelled as modelled.
 
**What are the expected outcomes?**
 
A planner can compare two layouts in under ten minutes and export numbers per building. Residents get a clear impression of the farm from their area. Other systems can query the results through an open standard interface.
 
## 5. Architecture design
 
![Architecture of the Digital Twin](figures/architecture.png)
 
**Services consumed.** PDOK (BAG through WFS, BGT through OGC API Features), 3DBAG tiles, AHN4 GeoTIFF, Cesium ion for Google Photorealistic 3D Tiles (an OGC 3D Tiles stream), and KNMI wind data (planned).
 
**Service provided.** A pygeoapi instance implementing OGC API – Features, with three collections: `buildings_noise` (per-building level and band for the current layout), `turbines` (positions and attributes, flagged as assumed) and `viewpoints`. Output is GeoJSON; any client, dashboard or AI agent can filter by bounding box or attribute, for example all buildings above a chosen band. Results are computed offline and loaded into the service, so the service itself needs no heavy processing.
 
**Justification against alternatives.**
 
- Static files only, as in the reference web prototype of the neighbourhood twin (Athid et al., 2026). This needs no server and is free to host, but offers no filtering, no standard interface and no discovery of collections, so other tools would have to know the file layout. I chose pygeoapi because reuse by municipal systems and AI agents is a requirement. The static files remain the fallback.
- GeoServer with WFS and WMS. It styles rasters well, but it is heavier to run, and WFS output is more verbose. pygeoapi fits my Python tooling and publishes OpenAPI documentation. The noise grid is served as a cloud-optimised GeoTIFF instead of a WMS layer.
 
**Standards.** OGC API – Features (GeoJSON), OGC 3D Tiles (consumed), CityJSON/OBJ for 3DBAG input, glTF for turbine models.
 
## 6. 3D representation and level of detail
 
The planner needs correct positions and heights of every building as noise receivers; residents need to recognise their own street and house. I therefore use two levels. In the desktop and VR twin I use 3DBAG LoD2.2, because at eye level the roof form helps residents recognise their homes. For calculation and the web dashboard, footprint and height are sufficient: ISO 9613-2 at a building point and shadow flicker depend on position and height, not on the roof shape, so LoD1.3 gives the same results with smaller files and faster browsers [CONFIRM: LoD of the web version]. Terrain is the AHN4 terrain model; vegetation comes from the Google tiles. Turbines are simplified glTF models scaled to the specified dimensions, since their fine geometry does not affect the indicators. A higher LoD is not automatically better here.
 
## 7. Work plan, risks and fallback
 
The plan runs from 17 December 2026 to 29 January 2027. The presentation is on 22 January, so a working demo is needed by 20 January.
 
| Week | Dates | Work |
| --- | --- | --- |
| 1 | 17–23 Dec | Confirm scope and implemented features; export the building report as GeoJSON keyed on the building identifier; set up the repository folders and data README |
| 2 | 24–30 Dec | Reduced holiday capacity: pygeoapi in Docker with the first collection |
| 3 | 31 Dec–6 Jan | Web dashboard reads the service; turbine move and noise bands in the browser |
| 4 | 7–13 Jan | Wind data integration (KNMI); remaining collections; flicker or viewpoints in the web if time allows |
| 5 | 14–20 Jan | User test with two or three people; polish; record demo video; prepare slides |
| 6 | 21–29 Jan | Present on 22 January; write the final report; reproducibility check; tag the release; submit on 29 January |
 
| Risk | Fallback |
| --- | --- |
| Turbine specifications stay unconfirmed | Use supplier presets (Vestas, Nordex, Enercon) labelled as assumed |
| Hosting or configuring pygeoapi takes too long | Publish static GeoJSON and COG on GitHub Pages and document them as the service |
| Google tiles or the Cesium token are unavailable | Use 3DBAG buildings and terrain only |
| Web version cannot match all desktop functions | Limit the web version to noise and viewpoints; the Unity build stays the reference |
| Files over 100 MB | Git LFS or external links in the data README |
| Client data may not be published | Describe the data and access in the data README |
| Limited time over the holidays and next to thesis work | Prioritise R1–R4 (the "Must" items), drop R9 first |
 
## References
 
Athid, R. (2026). _Building a European neighbourhood-level digital twin from open data_ [Lecture notes]. 3D Modelling for City Digital Twins, ITC, University of Twente.
 
Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to start with urban digital twins? Backward-chaining key indicators for cross-sector water, heat, and housing impact analysis. _Computers, Environment and Urban Systems, 131_, 102512. https://doi.org/10.1016/j.compenvurbsys.2026.102512
 
