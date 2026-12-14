# 8136 Fundamentals of Geodata Management Systems (E&E B.Sc.), WS 2026/27

> **Build it in Python, see and check it in QGIS, keep it in PostGIS, animate it with the Temporal Controller.**

This repository holds the notebooks, QGIS checkpoint projects and small files for the course. New material appears session by session in the folders `sNN_date` (for example `s01_2026-10-06`). The schedule table at the bottom is updated with every release.

## What you will do

Session 1 starts in QGIS: you see what a GIS does. From session 2 on, every session has two parts on the same data: a **notebook part** on the JupyterHub, where you fetch, clean and analyse geodata with Python (building on pandas and matplotlib from Scientific Programming, 8125), and a **QGIS part** on your laptop, where you look at the result, check it and make maps. Later every dataset also learns to live in a database. You need no GIS background. Topics:

- layers, symbology, maps and layouts (NRW administrative boundaries, DWD stations)
- data types and formats, coordinate reference systems, georeferencing and digitizing your own data
- web services (WMS/WFS) from GDI NRW
- vector and raster analysis, terrain and hillshade
- simple remote sensing: NDVI and supervised classification in QGIS
- Python for geodata: requests, GeoPandas, shapely, rasterio; automation inside QGIS: PyQGIS scripts and a plugin (session 5), Model Designer and batch processing (self-study, demo in session 13)
- geodatabases: ERM, normalization, SQL, PostGIS, OpenHygrisC groundwater data, animated maps
- real-time sensor data on a map

## How a session works (Tuesdays, 180 minutes)

Retrieval quiz, two homework presentations (5 minutes each), short input, guided demo in QGIS or Jupyter that you follow step by step, break, exercise in pairs with a variant task, debrief, exit ticket. If you fall behind during a demo, use the checkpoint projects (`*_checkpoint.qgz`) and catch-up cells in the notebooks.

**Task sheets.** Every activity has a task sheet (`geoCCSA_Title.md`) in the session folder, and every notebook explains itself in its text cells. They hold all steps, hints, checks and the homework, often more than there is time to say in class. Read them before you ask, and come back to them when you are stuck. If you do not finish a guided demo or an exercise in class, complete it at home with the task sheet: the homework and the next session build on it.

## Working with this repository

1. **Open the session link in Moodle.** It logs you in to the JupyterHub and puts the repository into your home folder (`~/ee8136-ws2026`). The same kind of link works every week.
2. **Your changes are kept.** If you edit a notebook and I later update it, your version is not overwritten. Copy files before large experiments.
3. **Released files do not change silently.** Corrections come as a new file (`..._fix1.ipynb`) or as an entry in `errata.md`.
4. **QGIS on your laptop: clone once, pull every week.** In GitHub Desktop: *File → Clone repository → URL* `https://github.com/EOLab-HSRW/ee8136-ws2026`. Each week *Fetch origin → Pull origin* brings the new session folder. The clone is your course folder: work in it, there is no need to copy anything out. Large open data that you download yourself (e.g. the NRW boundaries DVG1, see session 1) go **once** into `data/` at the top of the clone; git ignores this folder, and the QGIS projects in the session folders find the data there (`../data/`). Small files that belong to one session are in `sNN_date/data/`. Database sessions use the shared PostGIS server.
   - **Never save over a released file.** Use *Save As…* and add `_mine` or `_my` to the name, e.g. `geo0241_Georeferencing_Castra_Vetera_mine.qgz`. Git ignores these names, and files you create under new names (results, GeoTIFFs) are left alone too, so *Pull* always works.
   - No git? *Code → Download ZIP* on GitHub works as well, but you download everything again each week and have to move your `data/` folder over.
5. **Data are provided.** Shared data are on the hub (read-only under `~/shared/data`).
6. **Solutions** are published after the homework deadline, not in this repository.

## Project and assessment

Graded project work in groups of 2 to 3 (details from the Examination Board).

- Guidelines, topic pool and assessment: folder [`project/`](project/) of this repository (updated during the semester).
- Project topics are announced in session 10 (2026-12-15). Your Moodle group is your project group; one member chooses the topic in Moodle as early as possible (topics I and J by **2026-12-20**).
- Project proposal (half a page) due **Monday 2027-01-04, 23:59**.
- Interim presentations (5 minutes plus questions) with peer feedback in session 14 (2027-01-26).
- Submission with a short video (method and results) in the exam period (date to be announced).

The class of 2026-12-08 was cancelled; the plan from session 10 on was moved and shortened to 14 sessions (last session 2027-01-26).

## Contact and course information

Course pages, announcements and deadlines are in Moodle. *(Add contact and Moodle link here.)*

## Course plan

<!-- SCHEDULE:BEGIN (generated by tools/release.py, do not edit) -->
**Preliminary plan.** Topics, order and dates may change as the course material is developed and adapted to the group. The current version is always the one in this repository; changes are announced in Moodle. The class of 8 December 2026 was cancelled: the plan from session 10 on was moved and shortened (last session 26 January 2027). The exam period is still to be confirmed. Last updated: 2026-12-14.

Each session lists the competences it introduces or practices. The competence table below shows the same information the other way round: for each competence, where you meet it first and where you practice it. Competences are grouped under the official learning outcomes of the module handbook (LO1-LO7); how the project is assessed is described at the end. From session 2 on, every session has a QGIS part (your laptop) and a notebook part (JupyterHub) working on the same data: build it in Python, see and check it in QGIS. Every activity has a task sheet (geoCCSA_Title.md) in the session folder with all steps, hints and checks; read it before you ask. If you do not finish a guided demo or an exercise in class, complete it at home with the task sheet: the homework and the next session build on it.

| # | Date | Topic | Competences | Homework / milestone | Material |
|---|---|---|---|---|---|
| 1 | 2026-10-06 | Kickoff, why GIS? Install QGIS, open data from NRW: administrative boundaries as layers, symbology, labels | Practised: B2.1<br>Introduced: B1.1, B3.1 | Map of your home county; log in to the JupyterHub once | [s01_2026-10-06](s01_2026-10-06/)<br>geo0061_QGIS_First_Steps.md, geo0121_Why_GIS.md, geo0321_NRW_Admin_Boundaries.md, geo0321_NRW_Admin_Boundaries.qgz, geo0321_NRW_Admin_Boundaries_checkpoint.qgz |
| 2 | 2026-10-13 | Data types and formats (vector, raster, attributes, GeoPackage); DWD climate stations: from the web to a CSV with Python, checked in QGIS; a first map layout | Practised: B1.1, B2.1, B3.1<br>Introduced: B5.1, B7.1 | Annotated station map with legend, scale bar and sources | [s02_2026-10-13](s02_2026-10-13/)<br>geo0160_Data_Models_Formats.pdf, geo0161_Vector_Raster_Attributes.md, geo0361_First_Map_Layout.md, geo0641_DWD_Station_Pipeline.ipynb, geo0646_DWD_Stations_To_CSV.ipynb, geo0647_DWD_Stations_Demo.ipynb |
| 3 | 2026-10-20 | Coordinate reference systems: the CRS mystery in QGIS, transformations and distance errors in Python; web map services (WMS) from Geobasis NRW | Practised: B2.2, B3.1, B7.1 | CRS mystery with DWD stations: identify the CRS of five files, justify and prove it (geo0223) | [s03_2026-10-20](s03_2026-10-20/)<br>geo0220_CRS_Projections.pdf, geo0221_CRS_in_Code.ipynb, geo0222_CRS_Mystery_QGIS.md, geo0222_CRS_Mystery_QGIS.qgz, geo0222_CRS_Mystery_QGIS_checkpoint.qgz, geo0223_CRS_Mystery_DWD.md, geo0920_WMS_WFS_WCS.pdf, geo0921_NRW_Web_Services.md, geo0921_NRW_Web_Services_checkpoint.qgz |
| 4 | 2026-10-27 | Georeferencing an old map (Castra Vetera, Xanten) and digitizing your own data in QGIS; creating geometries in Python (GeoPandas, shapely) | Practised: B2.2, B3.1, B5.1, B7.1 | Georeferenced map, camp polygon and RMS report; optional extension: georeference Lehner's excavation plan of 1930 (geo0242) | [s04_2026-10-27](s04_2026-10-27/)<br>geo0240_Georeferencing_Castra_Vetera.pdf, geo0241_Georeferencing_Castra_Vetera.md, geo0241_Georeferencing_Castra_Vetera.qgz, geo0242_Georeferencing_Lehner_Plan.md, geo0341_Digitizing_Own_Data.md, geo0341_Digitizing_Own_Data.qgz, geo0441_Geometries_Bounding_Boxes.ipynb |
| 5 | 2026-11-03 | Rasters and terrain: NRW elevation tiles found and downloaded with Python, merged and shaded in QGIS, raster calculator; burial mounds in the forest | Practised: B2.3, B3.1, B7.1 | Digitize burial mounds in the Uedemer Hochwald | [s05_2026-11-03](s05_2026-11-03/)<br>geo0442_DTM_Tile_Index_Scraper.ipynb, geo0443_DGM1_Tiles_QGIS_Console.md, geo0444_QGIS_Plugin_DGM1_NRW.md, geo0740_Raster_Map_Algebra.pdf, geo0741_Local_Relief_Model.md, geo1040_DTM_Processing_Tiles.pdf, geo1041_DTM_Tiles_Hillshade.md, geo1041_DTM_Tiles_Hillshade.qgz, geo1041_DTM_Tiles_Hillshade_checkpoint.qgz, geo1042_Burial_Mounds_Uedem.md |
| 6 | 2026-11-10 | Vector spatial analysis in QGIS and GeoPandas: buffer, intersection, spatial join, statistics by county | Practised: B2.3, B7.1 | Small analysis question with map | [s06_2026-11-10](s06_2026-11-10/)<br>geo0720_Vector_Analysis.pdf, geo0721_Vector_Analysis_QGIS.md, geo0721_Vector_Analysis_QGIS_checkpoint.qgz, geo0722_Vector_Analysis_GeoPandas.ipynb, geo0723_Small_Analysis_Question.md |
| 7 | 2026-11-17 | Simple remote sensing: bands, true and false colour composites, spectral signatures, NDVI and other indices, supervised classification with accuracy assessment (all in QGIS) | Practised: B6.1 | Land-cover map with your own training areas: confusion matrix, one improvement, comparison with WorldCover; optional self-study: NDVI in Python (notebook, short version) | [s07_2026-11-17](s07_2026-11-17/)<br>geo1220_RS_Fundamentals.pdf, geo1220_RS_Fundamentals_notes.pdf, geo1221_Composites_Spectral_Signatures.md, geo1241_NDVI_Raster_Calculator.md, geo1242_NDVI_in_Code.ipynb, geo1242_NDVI_in_Code.md, geo1281_Land_Cover_Classification.md |
| 8 | 2026-11-24 | Remote sensing continued: own training areas, confusion matrix, comparison with WorldCover (S07 tasks) | Practised: B6.1 | Land-cover map with own training areas (geo1281, due 2026-11-30) | [s08_2026-11-24](s08_2026-11-24/)<br>geo1220_RS_Fundamentals.pdf, geo1220_RS_Fundamentals_notes.pdf, geo1281_Land_Cover_Classification.md |
| 9 | 2026-12-01 | Time series: DWD annual temperatures, warming stripes, temperature and altitude; animated station maps with the QGIS Temporal Controller | Practised: B1.1, B2.1, B3.1, B7.1 | Warming stripes for three stations and temperature vs altitude (due 2026-12-14) | [s09_2026-12-01](s09_2026-12-01/)<br>geo0181_Temporal_Controller.md, geo0181_Temporal_Controller_checkpoint.qgz, geo0642_DWD_Warming_Stripes.ipynb, geo0643_DWD_Temperature_vs_Altitude.ipynb, geo0646_DWD_Stations_To_CSV.ipynb |
| – | 2026-12-08 | *No session (Christmas break, to be confirmed)* | | | |
| 10 | 2026-12-15 | Databases 1: entity-relationship model and normalization (DWD station report, groundwater sampling database). Project work: topics, groups and the proposal task | Practised: B4.1 | Normalization exercise geo0822 (due 2026-12-20); choose your project topic in Moodle (as early as possible; topics I and J by 2026-12-20); project proposal (due 2027-01-04, 23:59); optional: second normalization exercise with self-check (geo0823), automation without code with the QGIS Model Designer and batch processing (geo0541)<br>**Project topics announced, proposal handed out (due 2027-01-05)** | [s10_2026-12-15](s10_2026-12-15/)<br>geo0541_QGIS_Model_Designer_Batch.md, geo0820_Relational_Model.pdf, geo0820_Relational_Model_notes.pdf, geo0822_Functional_Dependencies_NF.md, geo0823_GW_Sampling_Normalisation.md |
| – | 2026-12-22, 2026-12-29 | *No session (Christmas break, to be confirmed)* | | | |
| 11 | 2027-01-05 | Databases 2: relational algebra and your first SQL queries in Jupyter (SQLite): create tables with keys, select, join, group | Practised: B4.1 | SQL notebook: views and constraints<br>**Project proposal due** | – |
| 12 | 2027-01-12 | Databases 3: the course PostGIS server, the QGIS DB Manager and a spatial join (wells and groundwater bodies); groundwater nitrate (OpenHygrisC) as a view, animated with the Temporal Controller | Practised: B2.1, B4.2 | Spatial SQL task; project work | – |
| 13 | 2027-01-19 | Real-time sensor data on a map (web API, auto-refresh); project clinic with a short demo: a reproducible workflow with the QGIS Model Designer | Practised: B5.2, B7.1 | Project work: prepare the interim presentation | – |
| 14 | 2027-01-26 | Interim project presentations with peer feedback, course review, exam briefing | Assessed: B1.1, B2.1, B2.2, B2.3<br>Assessed if your topic uses them: B3.1, B4.1, B4.2, B5.1, B5.2, B6.1, B7.1 | Final project<br>**Interim project presentations** | – |

### Competences: what you will be able to do

| ID | You can ... | Outcome | Introduced | Practised |
|---|---|---|---|---|
| B1.1 | explain what a GIS is and does, distinguish vector and raster data, attribute types and common formats (Shapefile, GeoPackage, GeoTIFF, CSV with coordinates), and choose a suitable one for an environmental question | LO1 | 1 | 2, 9 |
| B2.1 | build a QGIS project from several layers with meaningful symbology and labels and produce a complete map (legend, scale bar, north arrow, sources, licence, CRS) | LO2 | 1 | 1, 2, 9, 12 |
| B2.2 | identify, assign and transform coordinate reference systems, georeference a scanned map with control points and judge the result by its RMS error | LO2 | – | 3, 4 |
| B2.3 | answer spatial questions with vector tools (buffer, overlay, spatial join, statistics by area) and raster tools (terrain model, hillshade, raster calculator) and interpret the result | LO2 | – | 5, 6 |
| B3.1 | use OGC web services (WMS/WMTS, WFS/OGC API, WCS) and open data portals as data sources and explain what each service delivers and where its limits are | LO3 | 1 | 2, 3, 4, 5, 9 |
| B4.1 | model a small environmental data set as an entity-relationship model, normalize it to third normal form and query it with SQL | LO4 | – | 10, 11 |
| B4.2 | store, query and join spatial data in PostgreSQL/PostGIS, use QGIS as database client and animate time-dependent data from a view with the Temporal Controller | LO4 | – | 12 |
| B5.1 | create GeoPackage layers with a suitable CRS and attribute schema and digitize features correctly (snapping, valid geometries) | LO5 | 2 | 4 |
| B5.2 | bring live sensor data (MQTT or web API) onto a map and keep it up to date (auto-refresh, temporal view) | LO5 | 13 | 13 |
| B6.1 | display multispectral images as true and false colour composites, compute vegetation indices such as NDVI and perform a supervised classification in QGIS | LO6 | 7, 8 | 7, 8 |
| B7.1 | automate geodata processing with Python in Jupyter (pandas, GeoPandas) and in QGIS (PyQGIS console scripts and plugins, Model Designer, batch processing) | LO7 | 2 | 3, 4, 5, 6, 9, 13 |

### Learning outcomes of the module (module handbook)

After the module you can:

- **LO1**: describe the fundamental concepts of Geographic Information Science and Technology (B1.1)
- **LO2**: have demonstrated proficiency in the basic functions of geospatial software including map creation, map projection and spatial analysis (B2.1, B2.2, B2.3)
- **LO3**: understand the potential of geospatial data related web services (B3.1)
- **LO4**: know the concept of geospatial databases and have gained experience in using relational databases for storing attribute data (B4.1, B4.2)
- **LO5**: are able to create own spatial data and to integrate real-time sensor data (B5.1, B5.2)
- **LO6**: are aware of fundamental remote sensing and related spatial analysis techniques (B6.1)
- **LO7**: can create scripts to automate geospatial data processing (B7.1)

### Assessment

Graded examination: project work (details are announced by the Examination Board at the beginning of the semester). The project is done in groups of 2 to 3 and ends with an interim presentation in the last session (2027-01-26) and a submission with a short video (method and results) in the exam period. Guidelines, topics and the proposal task are in the folder project/ of this repository. Every project must show the core competences B1.1, B2.1, B2.2 and B2.3 and at least two further competences, depending on your topic.
<!-- SCHEDULE:END -->
