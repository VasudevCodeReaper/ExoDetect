# ExoDetect

Finds planets in the light of stars. When a planet passes in front of its star, the star gets a little darker, again and again, always after the same time. ExoDetect looks for that rhythm.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/VasudevCodeReaper/ExoDetect/main/docs/img/planet.png">
  <img src="docs/img/planet.webp" width="100%" alt="26 days of starlight are cut every 3.6912 days and stacked. The dips line up, and a small black planet crosses the orange star while its light falls.">
</picture>

<sub>Real light from the star L 98-59, recorded by NASA's TESS telescope. Star and planet are drawn to scale. ExoDetect found a planet every 3.6912 days. The published value is 3.6907.</sub>

## Run it

You need Python 3.11 or newer.

```bash
git clone https://github.com/VasudevCodeReaper/ExoDetect.git
cd ExoDetect
pip install -e .
python -m streamlit run app.py
```

Upload [examples/l98-59.csv](examples/l98-59.csv), the star in the film, or any CSV with the columns `time` and `flux`. The app can also fetch a star from NASA's archive: enter its TIC number, for example `TIC 307210830`. This is its answer for the full recording. The example file holds ten-minute averages, so with that it finds the same planet but is less sure.

<img src="docs/img/app.webp" width="100%" alt="The app's answer for L 98-59: exoplanet-like, 83 percent sure, signal to noise 28.9, one orbit in 3.6912 days, with the folded light curve below.">

## How it decides

1. **Flatten.** A running median takes out the star's own slow changes.
2. **Search.** It tries 6,000 orbits from 0.5 to 15 days with 12 lengths of the dip (box least squares), and keeps the best fit.
3. **Doubt.** Two stars that circle each other make dips too. So it compares every second dip and looks for another one half an orbit later.
4. **Judge.** A random forest gives the chance that it's a planet. Weak or odd signals get a warning.

## How good is it?

The model learned from 72 stars. On 18 others it was right 15 times: it recognised 8 of 10 planets and 7 of 8 false alarms. That is a small test, so take an answer as a hint. It finds candidates, and only follow-up observations confirm a planet.

## From Python

```python
from exodetect.core import load_lightcurve, analyse

light, planet = analyse(load_lightcurve("examples/l98-59.csv"), "models/triage.joblib")
print(planet.predicted_class, planet.period_days)  # exoplanet_like 3.6912...
```

[MIT licence](LICENSE)
