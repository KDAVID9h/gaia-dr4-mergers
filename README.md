# Searching for past galaxy mergers in Gaia DR4

Long ago the Milky Way swallowed smaller galaxies. The stars they brought have since spread all
over the sky, but they keep nearly the same **energy E** and **vertical angular momentum Lz**, so
debris from one merger can show up as a clump in the (Lz, E) plane. The Galactic **bar** can also
create clumps and ridges there, which look like mergers but are not.

This project builds a complete pipeline that
1. downloads halo-enriched stars from **Gaia DR4**,
2. computes E and Lz with [galpy](https://docs.galpy.org),
3. finds over-densities and measures how often **chance alone** would produce them (false-alarm probability),
4. checks whether a candidate looks like a **bar feature** instead of a merger,
5. adds a small **convolutional neural network** trained to separate compact clumps from bar-like ridges.

> **Status.** The code is tested on simulated data with a known truth (see *Validation*).
> It has **not yet been run on the real Gaia DR4 sample**; the *Results* section below is
> intentionally empty until it is.

## Quick start

```bash
pip install -r requirements.txt
python -m gaia_mergers --demo --out results/demo --with-nn      # simulated data, works offline
python -m gaia_mergers --download --out results/dr4 --with-bar --with-nn   # real Gaia DR4 (needs network)
python -m pytest -q tests                                       # 9 tests
python scripts/validate.py                                      # regenerates results/validation.json
```

Google Colab: open `notebooks/run_in_colab.ipynb`. Instead of `--download` you can pass
`--input my_stars.csv` (columns `ra, dec, parallax, pmra, pmdec, radial_velocity`).

## Method in five steps

| Step | What is done | Code |
|---|---|---|
| 1. Data | Stars within 3 kpc, parallax/error > 10, with radial velocity and tangential velocity > 200 km/s (favours the halo) | `data.py` |
| 2. Kinematics | Distance = 1/parallax; Galactocentric velocities, E and Lz in `MWPotential2014` (R0 = 8 kpc, v0 = 220 km/s). Halo cut: speed relative to disc rotation > 210 km/s | `kinematics.py`, `selection.py` |
| 3. Detection | Work in x = Lz·L0/Lc(E), which removes the V shape of the plane. Local background from neighbouring cells (centre excluded, bias-corrected), excess z-score on 3×3 windows, DBSCAN groups the stars in significant windows | `detection.py` |
| 4. False alarms | The *same* detector is run on 200 mock data sets drawn from the smooth background. p = fraction of mocks whose best group is at least as significant as the observed one | `detection.calibrate` |
| 5. Bar | (a) shape: a bar moves stars along E − Ω_b·Lz = const, so a group elongated along slope ≈ 30–50 km/s/kpc is flagged *bar-like*; (b) orbits of group members are integrated for 2 Gyr in a potential with a Dehnen (2000) bar and compared with control stars | `detection.shape_features`, `bar.py` |
| + Neural network | CNN on 15×15 patches of the residual map, trained on simulated clumps vs ridges vs background; applied to the real map | `neural.py` |

### Reading the output table (`clusters.csv`)

* `n`: stars in the group's cells (includes background stars in those cells); `excess`: observed minus expected stars there, a better estimate of the number of extra stars.
* `significance`: peak excess z-score of the group. `p_value`: false-alarm probability from the mocks (smallest possible value is 1/(n_mocks+1)).
* `elongation`, `slope`, `bar_like`: shape in the (Lz, E) plane.
* `verdict`: *merger candidate* (p < 0.01 and not bar-like), *significant but bar-like*, or *not significant*.
* `bar_frac_moved` vs `bar_control_frac_moved`: share of members whose Lz changes by more than the group's width in the barred potential, compared with control stars.

## Validation on simulated data

Simulations have a known truth (a compact clump of N stars and, for the network, elongated bar-like ridges)
injected in a smooth 14 000-star halo. Numbers come from `scripts/validate.py` (20 runs per row, 100 mocks each).

| Stars in the injected clump | 0 (no clump) | 30 | 45 | 60 | 90 | 120 |
|---|---|---|---|---|---|---|
| Declared significant at p < 0.05 | 0/20 | 0/20 | 1/20 | 2/20 | 18/20 | 20/20 |

Reading: no false alarm in 20 structure-free data sets, and a clump of this size (σ_Lz = 70 kpc km/s, σ_E = 1500 km²/s²)
needs roughly 90 stars in a 14 000-star sample to be found reliably.

Neural network vs a simple baseline (peak of the excess map), both set to flag 5 % of background patches:

| | Compact clumps found | Bar-like ridges wrongly flagged | AUC (clump vs rest) |
|---|---|---|---|
| CNN | 83 % | 0 % | 0.95 |
| Baseline | 64 % | 56 % | 0.87 |

These numbers measure how well each method separates the shapes **we simulated**; they say nothing yet about real mergers.

## Results on Gaia DR4

*To be completed after running the pipeline on the real sample: number of halo stars, table of candidate groups,
comparison with known structures (e.g. Gaia-Sausage-Enceladus, Sequoia, Helmi streams), robustness checks
(vary `--vpec`, the grid and the DBSCAN parameters).*

## Limitations (read before interpreting results)

* **Selection bias.** Requiring a high tangential velocity removes halo stars that move mostly along the line of sight. The sample is local (< 3 kpc) and does not cover the whole halo.
* **Distances** are 1/parallax with no error propagation; E and Lz depend on the adopted potential and solar parameters.
* **The detector looks for compact structure.** Broad structures such as Gaia-Sausage-Enceladus, which spread over a large part of the plane, are absorbed by the background model and will not appear as a group.
* **Background model.** The smooth-background null is a modelling choice; groups close to the edge of the occupied region are ignored.
* **Bar diagnostic is first-order.** It uses a simple bar model and present-day positions; it cannot prove or exclude a bar origin.
* **The network is trained on simulated shapes** and inherits their assumptions.
* A statistical overdensity is a *candidate*; confirming a merger needs chemistry (metallicity, abundances) or ages, which are not used here.

## Project layout

```
gaia_mergers/   data.py kinematics.py selection.py detection.py bar.py neural.py mock.py synthetic.py plots.py pipeline.py
tests/          9 tests (round trip with galpy, detection, bar physics, network, end-to-end on a synthetic catalogue)
scripts/        run_pipeline.py, validate.py
notebooks/      run_in_colab.ipynb
docs/           report template and oral-defence questions (French)
results/        demo outputs and validation.json
```

## References (please check the exact citations before reusing them)

* Gaia Collaboration, Gaia DR4 documentation, ESA Gaia archive (cosmos.esa.int/web/gaia).
* Helmi et al. 2018, *Nature* 563, 85 (Gaia-Enceladus). Belokurov et al. 2018, *MNRAS* 478, 611 (Gaia-Sausage). Myeong et al. 2019, *MNRAS* 488, 1235 (Sequoia). Helmi et al. 1999, *Nature* 402, 53 (Helmi streams).
* Dehnen 2000, *AJ* 119, 800 (effect of the bar on local velocities). Bovy 2015, *ApJS* 216, 29 (galpy).
* Ester et al. 1996, KDD (DBSCAN). Pedregosa et al. 2011, *JMLR* 12, 2825 (scikit-learn). Ginsburg et al. 2019, *AJ* 157, 98 (astroquery).

## Author and licence

<YOUR NAME>, <YOUR UNIVERSITY>. MIT licence (see `LICENSE`).
AI assistance: this code was developed with the help of an AI assistant (Claude); the author is responsible for checking and understanding it.
