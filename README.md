# Arabian Sea Joint Probability Density & Wave-Wind Explorer

An interactive browser tool for exploring the joint distribution of sea-wave and wind variables off the Kerala coast (10.00°N, 76.00°E), inspired by a Titanic joint-density explorer.

**Live app:** https://shaijusarah-sys.github.io/arabian-sea-wave-wind-explorer/

## Features
- **2D Gaussian KDE** of any two variables, with adjustable bandwidth (Scott's rule multiplier, 0.40x to 2.00x), iso-density contour levels and a peak marker (x*, y*).
- **Marginal panels:** top and right 1D KDE curves with histograms and group means, aligned to the axes.
- **Stratification:** compare swell-dominated vs wind-wave-active regimes, day vs night, or Beaufort wind-force classes.
- **Cursor probe:** hover to read the local density f(x, y) and the nearest hourly observation.
- **CSV support:** upload your own dataset or download the current one.

## Data
The bundled dataset has 168 hourly records (7 days, from 15 Dec 2026) across 34 variables (wave height, period and direction, swell components, wind speed and gusts, sea-surface temperature, pressure and more). It is **illustrative data modeled on the Open-Meteo Marine and Weather schema, not measured observations**. To analyse real data, pull it from the [Open-Meteo Marine API](https://open-meteo.com/en/docs/marine-weather-api) and upload the CSV in the app.

## Author
Sarah Shaiju, M.Sc. Statistics with Data Science, Rajagiri College of Social Sciences (Autonomous), Kalamassery.
