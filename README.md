# caspian-coast-azerbaijan
Mapping Azerbaijan's retreating Caspian coastline with satellite altimetry and a geospatial foundation model.

The Caspian Sea has no outlet, so its level is set by what flows in (mostly the Volga) minus what evaporates. Since the mid-2000s it has been falling, and over the last decade the fall has sped up to about 15 cm a year. On a flat coast a small vertical drop moves the shoreline a long way. This project measures how fast the sea is falling, how far Azerbaijan's shoreline has already moved, where it is likely to be in 2031 and 2050, and how sure we can be.

## Why I worked on this

Every year, I hear people talking about how the Caspian Sea is retreating. Over time, it became something almost familiar to hear in Azerbaijan. But I also started noticing it myself during beach seasons. The water seemed to be getting further away from places where it used to be, and areas I remembered being closer to the shoreline were now noticeably farther from it. It made me wonder just how much the sea was actually falling and what these changes meant for Azerbaijan's coastline.

I wanted to go beyond hearing about the problem and actually measure it. How much has the sea level changed? How far has the shoreline moved in different parts of Azerbaijan? Are some coastal areas more vulnerable than others? And, based on the available data, what could the coastline look like in the coming years?

These questions led me to this project, where I used satellite observations, geospatial analysis, forecasting methods, and machine learning to investigate the problem. Along the way, I also wanted to test whether more complex AI models really performed better than simpler approaches. Some of the results challenged my initial expectations, which made the process even more interesting.

Ultimately, this project started with something I had heard about for years and gradually began noticing myself. I wanted to understand it through data, quantify its scale, and explore what might happen if the current trend continues.

![Projected shoreline retreat by site](figures/04_projected_retreat.png)

## Key results

- **The fall has accelerated.** Two independent satellite altimetry records (DAHITI and NASA G-REALM) agree closely: 542 matched pairs, correlation 0.994, scatter 7.5 cm. The level fell by about 7 cm/yr over the whole record (1992–2026) and by about 15–16 cm/yr over the last ten years.
- **The shoreline has already moved more than half a kilometre since 2016 at the flattest site.** The NASA/IBM Prithvi-EO-2.0 foundation model was run on Sentinel-2 summer composites of six 10 × 10 km coastal tiles. The same fall moves the shore about ten times further at shallow Gizilagach Bay than at steeper Sangachal Bay. Baku's embanked waterfront does not move at all.
- **The foundation model earns its place.** On hand-labelled points where the methods disagree, Prithvi is right 80% of the time (95% CI 70–89%) and the classic MNDWI index only 20%. On easy, random points all methods score about 95–97%.
- **2031: a further fall of about 1.1 m.** A simple drift-plus-season model beat SARIMA, gradient boosting and an ensemble in rolling-origin backtests. It was chosen on pre-2016 data and confirmed on later data. Its forecast is corrected for a consistent bias: in backtests it underestimated the five-year fall by about 30–40 cm (median 38 cm).
- **By 2031 the five open sites retreat a further 50–560 m, and by 2050 (if the last decade's trend continues) 180 m to about 2 km.** Within the mapped tiles that exposes roughly 25 km² of seabed by 2031 and about 88 km² by 2050.
- **The big AI model can be shrunk about 2,600 times.** A small U-Net (121 thousand parameters, 0.5 MB) was trained to copy Prithvi (319 million parameters, about 1.3 GB). It runs about 45 times faster on a laptop CPU. Tested only on coastlines it never saw in training, it gives retreat rates within about 7% of Prithvi's on average (14% at worst). Two honest baselines: training on plain 0/1 masks worked just as well as the "soft label" method, and a simple water index gets retreat rates roughly right but fails on the hard pixels (20% against 77%).

| Site | Retreat 2016→2026 (m) | m of retreat per 1 m of fall (95% CI) | 2031 forecast (m, 90% range) | 2050 trend scenario (m, 90% range) |
|---|---|---|---|---|
| Baku Bay | < 10 (embanked) | below detection | < 10 | < 10 |
| Sangachal Bay | 55 | 40 (30–50) | 52 (28–78) | 176 (129–243) |
| Sumgayit–Novkhani coast | 108 | 77 (61–93) | 84 (46–112) | 283 (225–345) |
| Kura delta | 185 | 146 (99–192) | 137 (70–209) | 471 (323–652) |
| Alat (Port of Baku) | 165 | 121 (108–133) | 142 (77–203) | 481 (377–627) |
| Gizilagach Bay | 555 | 391 (348–435) | 561 (294–1,358) | 1,979 (1,304–4,303) |

The 2031 and 2050 columns are additional retreat from the 2026 shoreline, as Monte Carlo medians with 90% intervals (N = 10 000). They combine uncertainty in the level fall, the retreat-rate fit, the estimator and the mapping method.

An interactive map with the 2016, 2026, 2031 and 2050 shorelines is in [`figures/caspian_shoreline_map.html`](figures/caspian_shoreline_map.html). Download it and open it in a browser.

![Shorelines in 2016 and 2026](figures/02_shoreline_change.png)

## Notebooks

| Notebook | Question | Methods |
|---|---|---|
| [01 Water levels](notebooks/01_water_levels.ipynb) | How fast is the Caspian falling, and can the measurements be trusted? | Two altimetry sources cross-validated; monthly series; trends over several windows; seasonal decomposition; check of official figures |
| [02 Shoreline mapping](notebooks/02_shoreline_mapping.ipynb) | How far has the shoreline moved since 2016, per metre of fall? | Sentinel-2 composites (Earth Engine); Prithvi-EO-2.0, MNDWI, Dynamic World, ESA WorldCover; manual validation; distance- and area-based retreat; regression on level fall |
| [03 Level forecast](notebooks/03_level_forecast.ipynb) | Where will the level be in five years, and how uncertain is that? | Six methods compared by rolling-origin backtesting (82 origins, validation before 2016, test after); conformal prediction intervals |
| [04 Retreat projections](notebooks/04_retreat_projections.ipynb) | Where will each shoreline be in 2031 and 2050? | Monte Carlo (10 000 runs) over level fall and retreat rate; exposed seabed; sensitivity to falls up to 10 m; folium map |
| [05 Distillation](notebooks/05_distillation.ipynb) | Can a tiny model replace the big one and give the same answer? | Knowledge distillation into three small U-Nets; spatial cross-validation (whole sites held out); hand-label tests (McNemar); retreat rates recomputed; hard-label and MNDWI baselines; size and speed |

Each notebook writes clean files to `data/processed/` and the next one reads them.

## Limitations

- **The 90% intervals are a minimum.** On post-2016 test forecasts, the bias-aware intervals contained the outcome only about 53–64% of the time at 3–5 years ahead. Forecasts made months apart overlap, so this rests on roughly two independent five-year windows.
- **2050 is a scenario, not a forecast.** It continues the 2016–2026 trend (−15.2 cm/yr) and implies a 3.65 m fall, about 2.7 times the 1.33 m over which retreat rates were measured. The rates assume a constant nearshore slope, and no bathymetry is used. The Caspian rose between 1978 and 1995, so the decline is not guaranteed to continue.
- **10 m pixels.** Changes under about 10 m are invisible, which is why Baku is "below detection" rather than zero.
- **Tiles, not whole bays.** Results describe 10 × 10 km windows, and projected retreat is applied uniformly along each tile's shoreline.
- **Summer composites.** July–September medians reduce, but cannot remove, wind-driven surges on flat coasts.
- **Manual labels are one person's judgement.** Uncertain points were excluded.
- **The small model copies the big one, including its mistakes.** It was checked against the hand labels, but only 56 of them are hard cases, so small differences cannot be detected.

## Future work

- **Seabed depth data.** Using real depth maps of the shallow seabed instead of assuming a constant slope would make the 2050 projections much more reliable.
- **The whole coast.** Run the small model along all of Azerbaijan's Caspian coast instead of six tiles. It is now fast enough to do this on a laptop.
- **A second opinion on the labels.** Have another person label the same points, and add labels from another year, to check the accuracy numbers.

## Data

All data are public and free to use:

- **Sea level:** satellite altimetry from DAHITI (Technical University of Munich) and NASA G-REALM
- **Satellite images:** Sentinel-2 (European Space Agency, Copernicus programme), accessed through Google Earth Engine
- **Land-cover maps:** Google Dynamic World and ESA WorldCover
- **AI model:** [Prithvi-EO-2.0](https://huggingface.co/ibm-nasa-geospatial/Prithvi-EO-2.0-300M-TL-Sen1Floods11) by NASA and IBM

The notebooks download the data from these sources, so none of it is stored in this repository.
