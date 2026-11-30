# geo0181 Animated station map: 175 years of annual temperatures with the QGIS Temporal Controller

**Tool:** QGIS layer properties (*Temporal*), *Temporal Controller* panel, *Title Label* decoration, *Export Animation* · **Time:** guided 15 min + exercise 20 min · **Twin notebook:** geo0642 §5 (writes the GeoPackage you animate here)

A map shows *where*, a time series shows *when*. The **Temporal Controller** of QGIS combines both: every feature gets a date, and QGIS draws only the
features that belong to the time window you choose, one year after the other. Our features are DWD climate stations in North Rhine-Westphalia, **one point per station and year**
(4 269 points, 90 stations, 1835–2025), coloured by the annual mean temperature.

Questions for today:
1. How did the station network change since the 19th century?
2. Can you **see** the warming on the map, and where is it always colder?

Work in pairs, one laptop, swap the mouse after each part.

## Files
| File | Use |
|---|---|
| `data/derived/dwd_kl_nrw_annual.gpkg` (your geo0642 result, *Download* from JupyterLab) **or** `data/geo0181/dwd_kl_nrw_annual.gpkg` (prepared copy, DWD files of 2026-07) | layer `annual_temperature`: one point per station and year with `station_id` (text), `name`, `altitude`, `year`, `date_from` (1 January), `date_to` (31 December), `tt` (annual mean temperature, °C), `tx`/`tn` (mean daily maximum/minimum), `rr` (precipitation, mm), `ref_mean` and `anomaly` (difference to the station's mean 1971–2000, K; only for 33 stations with ≥ 25 reference years); layer `stations`: one point per station with `first_year`, `last_year`, `n_years` |
| `geo0181_Temporal_Controller_checkpoint.qgz` | **checkpoint after Part 2** (layers styled, temporal settings and the year label done): open it if you fall behind, then continue with Part 3 |

The checkpoint project and the steps below use the prepared copy in `data/geo0181/`. If you use your own file, put it there under the same name, or change the paths.

**Sources and licences:** Deutscher Wetterdienst (DWD), Climate Data Center, annual climate data, CC BY 4.0; basemap © OpenStreetMap contributors, ODbL.

## Part 1 – Points with a date (guided, 5 min)
1. **New project, CRS first.** *Project ▸ New*, then *Project ▸ Properties ▸ CRS*: EPSG:25832. Save the project as `temporal_mine.qgz` in your session folder.
2. **Basemap.** In the *Browser*, *XYZ Tiles ▸ OpenStreetMap* into the map; *Layer Properties ▸ Transparency*: opacity 50 %.
3. **Load both layers.** *Layer ▸ Add Layer ▸ Add Vector Layer…*, file `data/geo0181/dwd_kl_nrw_annual.gpkg`, *Add*, select both layers (`annual_temperature`, `stations`).
4. **Look before you animate.** Open the attribute table of `annual_temperature`, sort by `station_id`: one row per year. Then *Zoom to Layer*:
   all 4 269 points are drawn on top of each other, 90 positions. **Predict:** what will the map show when QGIS draws only the points of 1900?

## Part 2 – Style and time (guided, 10 min)
5. **Colour by temperature.** *Layer Properties ▸ Symbology* of `annual_temperature`: *Graduated*, *Value* `tt`, *Color ramp* *RdYlBu*, then *Invert Color Ramp* (cold = blue).
   *Mode* *Fixed Interval*, interval size 1, *Classes*: edit to 4–6, 6–7, … 11–12, 12–14 °C (double-click a value to change it). Symbol size 4.
   Use the **same classes for all years**: with *Equal Count (Quantile)* the colours would change their meaning from frame to frame.
6. **Stations as rings.** Style `stations` as a small circle with no fill and a grey outline (size 2), so you see where a station *was* when it has no value in a year.
   Optional: label it with `name`.
7. **Give the points a time.** *Layer Properties ▸ Temporal* of `annual_temperature`: tick **Dynamic Temporal Control**,
   *Configuration* **Single Field with Date/Time**, *Field* `date_from`, *Event duration* **1 Years**. *OK*.
   A clock symbol appears next to the layer in the *Layers* panel.
8. **Open the controller.** *View ▸ Panels ▸ Temporal Controller*. Click **Animated temporal navigation** (the play-button icon).
   *Range*: click **Set to full range** (the circular-arrows icon next to the dates); QGIS reads 1835-01-01 to 2025-12-31 from the layer.
   *Step*: **1 years**. Drag the slider: only the points of one year stay on the map.
9. **The year on the map.** *View ▸ Decorations ▸ Title Label…*: tick *Enable Title Label*, click *Insert or Edit an Expression…* and enter
   ```
   [% format_date(@map_start_time, 'yyyy') %]
   ```
   Font size 24, placement *Top left*. `@map_start_time` is the start of the time window that the map shows right now.
10. **Play.** Click ▶ (*Play*); in the controller *Settings* (gear icon) set *Frame rate* to 4 frames per second. Save the project.

*(Fallen behind? Open `geo0181_Temporal_Controller_checkpoint.qgz` now and save it under your own name with *Project ▸ Save As…* `temporal_mine.qgz`.)*

## Part 3 – Read the animation (exercise in pairs, 15 min)
Use the slider or the step buttons. Write short answers in a text file `geo0181_answers.md` in your session folder.

11. **The network.** How many stations have a value in **1900**, in **1945** and in **1960**? (Tip: count the coloured points, or use *Select Features by Expression* with `year("date_from") = 1900`: the status bar shows the number selected.) Why does the network shrink in the 1940s?
12. **Always cold.** Which station is blue in almost every year? Find its altitude (`altitude`) and explain the colour.
13. **Warming.** Step through **1961**, **1991**, **2014** and **2022** (keep the classes!). Describe in two sentences how the colours change.
    Which years would you show in a presentation, and which single year would mislead?
14. **Anomaly instead of temperature.** Duplicate the layer (*Duplicate Layer*), style the copy *Graduated* on `anomaly` with a diverging ramp *RdBu* (inverted),
    classes −3 to −1.5, −1.5 to −0.5, −0.5 to 0.5, 0.5 to 1.5, 1.5 to 3.5 K, and hide the `tt` layer. Now altitude no longer dominates the colours: why?
    Which stations vanish from the map, and why (look at `ref_mean`)?

## Part 4 – Export (5 min, finish at home if needed)
15. Set the range to **1951-01-01 – 2025-12-31** and *Step* 1 years. Click **Export Animation** (the save icon of the *Temporal Controller*):
    *Output directory* a new folder `frames` in your session folder, *Template* `frame####.png`, *Map extent*: *Map Canvas Extent*, *Output width* 1200.
    QGIS writes one PNG per year (75 files). Open two of them side by side.
16. *Optional:* turn the frames into a GIF or video, e.g. with `ffmpeg -framerate 4 -i frame%04d.png stations.mp4`, or upload them to an online GIF maker you trust.

## Exercise (pairs)
* **Variant A:** animate `tx` (mean daily maximum) instead of `tt`. From which year on does the layer have values, and why are the earlier points missing?
* **Variant B:** *Configuration* **Separate Fields for Start and End Date/Time** with `date_from` and `date_to`: does the animation change? When would you need two fields
  (think of a sensor that was replaced, or a protection zone valid from 1998 to 2019)?
* **Variant C:** tick *Accumulate features over time* in the layer's *Temporal* tab. What does the map show now, and when is that useful?

## Check yourself
* In 1900 the map shows **13** stations, in 1945 only **7**, in 1960 **36**, in 2025 **37**.
* The Kahler Asten (`02483`, 839 m) stays in the two coldest classes (below 7 °C) every year until 2017; 2018 is its first year above 7 °C.
* The anomaly layer has values for **33** stations (not all in every year); in 2022 all 16 stations with a value are in the warmest class (≥ 1.5 K).

## Tutorials
* QGIS User Guide: [Temporal Controller panel](https://docs.qgis.org/latest/en/docs/user_manual/map_views/map_view.html#temporal-controller-panel), [Temporal properties of vector layers](https://docs.qgis.org/latest/en/docs/user_manual/working_with_vector/vector_properties.html#temporal-properties)
* Ed Hawkins: [#ShowYourStripes](https://showyourstripes.info/) (warming stripes for every country, CC BY 4.0)
* DWD Climate Data Center: [annual station data](https://opendata.dwd.de/climate_environment/CDC/observations_germany/climate/annual/kl/) and the dataset description in the same folder
