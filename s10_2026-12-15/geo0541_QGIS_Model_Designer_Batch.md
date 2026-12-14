# geo0541 Automation without code: Model Designer and batch processing

**Tool:** QGIS Processing: Model Designer, *Execute as Batch Process* · **Time:** self-study about 45 min (demo in session 14: 15 min) · **Optional** · **Builds on:** geo0721 Part 1 (session 6, the same steps by hand), geo0443 (session 5, PyQGIS in the console)

In session 6 you answered *"How well do the DWD climate stations cover NRW?"* with five tools, one after the other, by hand: reproject, count points in polygon, buffer, difference, field calculator. If you want the same answer for 10 km instead of 20 km, or with next year's station list, you have to click through all of it again. A **model** stores the chain once. It appears in the Processing Toolbox like any other tool, runs with one dialog, and can run many times in a row as a **batch**. At the end you export the model as Python and you are back where session 5 ended: a script.

For your project: a model (or a script, or a notebook) that runs your workflow from the input data to the result is how you show competence **B7.1** (automation).

## Files

| File | What it is |
|---|---|
| `../s06_2026-11-10/data/geo0721/dwd_kl_stations_nrw_active.csv` (+ `.csvt`) | active DWD climate stations in NRW, `lon`/`lat` in EPSG:4326, `station_id` as text |
| `../data/dvg1_EPSG25832_Shape/dvg1krs_nw.shp` | the 53 counties from DVG1 (your download from geo0061) |
| `../s06_2026-11-10/data/geo0721/geo0721_checkpoint.gpkg` | the results of session 6 by hand: compare your model with them |

Save the model as **`geo0541_station_gaps.model3`** in this session folder and the results in **`model_runs.gpkg`**.

## Part 1 – Build the model (25 min)

1. **Prepare.** New project, CRS EPSG:25832. Add the counties and the station CSV exactly as in geo0721 steps 2 and 4 (*Add Delimited Text Layer*, `;`, X `lon`, Y `lat`, CRS **EPSG:4326**). Save the project.
2. **Open the designer.** *Processing ▸ Graphical Modeler…* (Model Designer). In the *Model Properties* panel: name `Station gaps`, group `ee8136`.
3. **Three inputs.** From the *Inputs* panel drag onto the canvas (or double-click):
   - *Vector Features* → description `Stations`, geometry type *Point*
   - *Vector Layer* → description `Counties`, geometry type *Polygon*
   - *Number* → description `Buffer distance (km)`, type *Float*, default `20`, minimum `1`

   Inputs are what the user chooses when the model runs. Nothing in the model refers to *your* files.
4. **Algorithms.** Switch to the *Algorithms* panel and add five steps. In each dialog, choose the source of each parameter with the small button next to it: *Model Input* or *Algorithm Output* (the result of an earlier step). Give every step a clear description: it is what you see on the canvas.

   | # | Algorithm (search in the panel) | Settings |
   |---|---|---|
   | A | *Reproject layer* | input: *Model Input* `Stations`; target CRS EPSG:25832 |
   | B | *Field calculator* | input: *Model Input* `Counties`; field `area_km2`, *Decimal (double)*, formula `area(@geometry) / 1e6` |
   | C | *Count points in polygon* | polygons: output of B; points: output of A; count field `n_stations` |
   | D | *Buffer* | input: output of A; distance: see step 5; **Dissolve result** ticked |
   | E | *Difference* | input: output of C; overlay: output of D |
   | F | *Field calculator* | input: output of E; field `gap_pct`, *Decimal (double)*, formula `100 * area(@geometry) / 1e6 / "area_km2"` |

5. **The distance in kilometres.** The buffer distance is in layer units: metres after step A. Set the source of *Distance* in D to **Pre-calculated Value** and click the expression button. Under the group *Model* you find your input as a variable, e.g. `@buffer_distance_km`. Expression: `@buffer_distance_km * 1000`. (Compare geo0721 step 5: in which units would the distance be without step A?)
6. **Outputs.** In C and F, type a name into the output field: `Counties with stations` and `Gaps`. Only named outputs become results of the model; all other steps stay temporary layers.
7. **Save.** *Save Model* (disk icon) → `geo0541_station_gaps.model3`. With *Save Model in Project* instead, the model travels inside the `.qgz` (useful for a project hand-in). Look at the canvas: every arrow is a dependency. Which steps could run in parallel?

## Part 2 – Run and check (10 min)

8. **Run** (green triangle in the designer, or double-click *Station gaps* in the Processing Toolbox under *Models*). Inputs: the station CSV layer, the counties, `20`. Outputs: *Save to GeoPackage…* → `model_runs.gpkg`, layers `counties_20km` and `gaps_20km`.
9. **Check against session 6.** Your model is right if it reproduces the hand-made results in `geo0721_checkpoint.gpkg`:
   - `counties_20km`: **23** of 53 counties have `n_stations` = 0.
   - `gaps_20km`: about **12.2 %** of NRW (34 097 km²) is more than 20 km from an active station (*Basic statistics for fields* on `area(@geometry)`).

   Different numbers? Check the units of D, the *Dissolve* box, and the order of the inputs in E.
10. **Debug.** Break the model on purpose: remove the *Dissolve* tick, run again, compare the gap area. Which check from geo0721 does this answer?

## Part 3 – Batch (5 min)

11. In the Processing Toolbox, right-click *Station gaps* ▸ **Execute as Batch Process…**. Every row is one run.
12. Three rows: the same stations and counties, distances `10`, `20`, `30`. For the output columns, use *Autofill… ▸ Fill with Parameter Values* (based on the distance) so that every run writes its own file, e.g. `gaps_10.gpkg`, `gaps_20.gpkg`, `gaps_30.gpkg`. *Run*.
13. Fill in: share of NRW more than *d* km from an active station, for *d* = 10, 20, 30 km. You answered this question by hand in the geo0721 exercise. How long did it take then, and how long now?

The batch dialog works for every tool, not only models: e.g. *Reproject layer* for ten files at once, or *Hillshade* for all tiles of session 5.

## Part 4 – From model to script (5 min)

14. In the designer: *Export ▸ Export as Script Algorithm…*. QGIS writes the model as Python and opens it in the script editor.
15. Find the five `processing.run("native:…", {…})` calls, the `'DISTANCE'` expression and `'OUTPUT'`. Compare with geo0443 (session 5): there you wrote PyQGIS yourself; here QGIS writes it for you. What would you have to change to run the model for another federal state?

## Check yourself
- What is the difference between a *Model Input* and a value typed directly into a step?
- Why does the buffer step need a *Pre-calculated Value* rather than the input itself?
- Which outputs of a model are kept, which are temporary?
- When is a model better than a notebook for your project, and when is a notebook better?

## Tutorials
- QGIS user manual, The graphical modeler: https://docs.qgis.org/latest/en/docs/user_manual/processing/modeler.html
- QGIS user manual, The batch processing interface: https://docs.qgis.org/latest/en/docs/user_manual/processing/batch.html
- QGIS Training Manual, Using the Graphical Modeler: https://docs.qgis.org/latest/en/docs/training_manual/processing/modeler.html
