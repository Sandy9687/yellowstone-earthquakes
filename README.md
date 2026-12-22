# Yellowstone earthquakes: live and since 1984

A live dashboard that loads the last 30 days of Yellowstone earthquakes from the USGS feed in the browser, set against 42 years of the USGS ComCat catalog: a 30-day baseline, the largest swarms, magnitude and depth patterns.

## Main results (1984 to 2025, 44.0 to 45.25° N, 111.33 to 109.75° W)

| Result | Value |
|---|---|
| Earthquakes in the catalog | 55,222 (470 events with placeholder magnitudes dropped) |
| Magnitude of completeness | 1.2 (maximum curvature, highest decade value) |
| M2+ / M3+ / M4+ | 3,191 (76 a year) / 232 (5.5 a year) / 12; none M5+ |
| Largest | M4.83, 30 March 2014, near Norris Geyser Basin |
| b-value | 0.90 ± 0.01 from M1.2; 1.12 ± 0.02 from M2.0 |
| Depth | median 7.0 km; 80% shallower than 10 km |
| Swarms (25+ quakes of M1.2+, DBSCAN 3 km / 2 days) | 52, holding 29% of M1.2+ quakes |
| Largest swarms | Yellowstone Lake 2008-09 (582), Madison Plateau 2010 (524), Yellowstone Lake 2021 (447), Maple Creek 2017 |
| 30-day count since 2015, any size | median 90, 90th percentile 232, 99th about 1,050 |

## Data

| Data | Source | Access |
|---|---|---|
| Earthquake catalog | USGS ANSS ComCat FDSN event service (University of Utah Seismograph Stations locations) | Public, no key |
| Live feed | Same service, queried by the browser | Public, no key |

## Run it

1. `pip install -r requirements.txt`
2. Run `yellowstone_quakes.ipynb`. Yearly CSVs are cached in `data/raw/`.
3. Open `index.html` from a web server. The history comes from `data/data.js` and the last 30 days come live from USGS.

## Method notes

- Mc by maximum curvature (+0.2) per decade; the highest decade value is used for trends and swarms.
- b-value by maximum likelihood with Utsu's binning correction. The slope steepens above M2, partly because the catalog mixes duration (md) and local (ml) magnitudes, so two cutoffs are reported.
- Swarms: DBSCAN with east and north scaled by 3 km and time by 2 days, eps 1, at least 25 quakes.
- The live panel compares the 30-day count of any size with the 2015 to 2025 distribution of 30-day windows.
- For official status, see the USGS Yellowstone Volcano Observatory.
