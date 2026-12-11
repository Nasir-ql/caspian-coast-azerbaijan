# caspian-coast-azerbaijan
Mapping Azerbaijan's retreating Caspian coastline with satellite altimetry and a geospatial foundation model.

The Caspian Sea has no outlet, so its level is set by what flows in (mostly the Volga) minus what evaporates. Since the mid-2000s it has been falling, and over the last decade the fall has sped up to about 15 cm a year. On a flat coast a small vertical drop moves the shoreline a long way. This project measures how fast the sea is falling, how far Azerbaijan's shoreline has already moved, where it is likely to be in 2031 and 2050, and how sure we can be.

![Projected shoreline retreat by site](figures/04_projected_retreat.png)

## Key results

- **The fall has accelerated.** Two independent satellite altimetry records (DAHITI and NASA G-REALM) agree closely: 542 matched pairs, correlation 0.994, scatter 7.5 cm. The level fell by about 7 cm/yr over the whole record (1992–2026) and by about 15–16 cm/yr over the last ten years.
- **The shoreline has already moved more than half a kilometre since 2016 at the flattest site.** The NASA/IBM Prithvi-EO-2.0 foundation model was run on Sentinel-2 summer composites of six 10 × 10 km coastal tiles. The same fall moves the shore about ten times further at shallow Gizilagach Bay than at steeper Sangachal Bay. Baku's embanked waterfront does not move at all.
- **The foundation model earns its place.** On hand-labelled points where the methods disagree, Prithvi is right 80% of the time (95% CI 70–89%) and the classic MNDWI index only 20%. On easy, random points all methods score about 95–97%.
- **2031: a further fall of about 1.1 m.** A simple drift-plus-season model beat SARIMA, gradient boosting and an ensemble in rolling-origin backtests. It was chosen on pre-2016 data and confirmed on later data. Its forecast is corrected for a consistent bias: in backtests it underestimated the five-year fall by about 30–40 cm (median 38 cm).
- **By 2031 the five open sites retreat a further 50–560 m, and by 2050 (if the last decade's trend continues) 180 m to about 2 km.** Within the mapped tiles that exposes roughly 25 km² of seabed by 2031 and about 88 km² by 2050.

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

## Notebooks

| Notebook | Question | Methods |
|---|---|---|
| [01 Water levels](notebooks/01_water_levels.ipynb) | How fast is the Caspian falling, and can the measurements be trusted? | Two altimetry sources cross-validated; monthly series; trends over several windows; seasonal decomposition; check of official figures |
| [02 Shoreline mapping](notebooks/02_shoreline_mapping.ipynb) | How far has the shoreline moved since 2016, per metre of fall? | Sentinel-2 composites (Earth Engine); Prithvi-EO-2.0, MNDWI, Dynamic World, ESA WorldCover; manual validation; distance- and area-based retreat; regression on level fall |
| [03 Level forecast](notebooks/03_level_forecast.ipynb) | Where will the level be in five years, and how uncertain is that? | Six methods compared by rolling-origin backtesting (82 origins, validation before 2016, test after); conformal prediction intervals |
| [04 Retreat projections](notebooks/04_retreat_projections.ipynb) | Where will each shoreline be in 2031 and 2050? | Monte Carlo (10 000 runs) over level fall and retreat rate; exposed seabed; sensitivity to falls up to 10 m; folium map |

Each notebook writes clean files to `data/processed/` and the next one reads them.

## Limitations

- **The 90% intervals are a minimum.** On post-2016 test forecasts, the bias-aware intervals contained the outcome only about 53–64% of the time at 3–5 years ahead. Forecasts made months apart overlap, so this rests on roughly two independent five-year windows.
- **2050 is a scenario, not a forecast.** It continues the 2016–2026 trend (−15.2 cm/yr) and implies a 3.65 m fall, about 2.7 times the 1.33 m over which retreat rates were measured. The rates assume a constant nearshore slope, and no bathymetry is used. The Caspian rose between 1978 and 1995, so the decline is not guaranteed to continue.
- **10 m pixels.** Changes under about 10 m are invisible, which is why Baku is "below detection" rather than zero.
- **Tiles, not whole bays.** Results describe 10 × 10 km windows, and projected retreat is applied uniformly along each tile's shoreline.
- **Summer composites.** July–September medians reduce, but cannot remove, wind-driven surges on flat coasts.
- **Manual labels are one person's judgement.** Uncertain points were excluded.

## Data and reproduction

All data are public: DAHITI (target 39), NASA G-REALM (lake 270), Sentinel-2 through Google Earth Engine, Dynamic World, ESA WorldCover, and the [Prithvi-EO-2.0 Sen1Floods11 model](https://huggingface.co/ibm-nasa-geospatial/Prithvi-EO-2.0-300M-TL-Sen1Floods11). Data are not stored in this repository.

- **Google Colab:** the notebooks use `MyDrive/caspian-coast/` on Google Drive. Keys are read from Colab Secrets (`DAHITI_API_KEY`, and `GITHUB_TOKEN` for publishing) and never written into code.
- **Locally:** each notebook falls back to `local_data/caspian-coast/`, or to the folder named in the `CASPIAN_PROJECT` environment variable. The local copy needs the same `data/raw` and `data/processed` layout as the Drive folder. Earth Engine is only contacted when a Sentinel-2 composite is not cached. Prithvi water probabilities are cached after the first run. On Apple silicon it runs on the GPU (MPS) in about two minutes for all 42 site-years.

## Next steps

- Add bathymetry to replace the constant-slope assumption.
- Extend the mapping from six tiles to the whole Azerbaijani coast.
- Distil Prithvi into a small, fast student model (planned notebook 05).
