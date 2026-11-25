# Yelp Restaurant Success Metrics

An independent practice project exploring restaurant engagement patterns in the Yelp dataset with Python, SQL, and Jupyter notebooks.

This repository contains notebook analysis and a presentation. The results are descriptive and exploratory: the analysis does not establish that any engagement measure causes business success, and the custom score below is not a measure of revenue or business outcomes.

## Project files

- [Main analysis notebook](notebooks/Yelp%20Data%20Analysis%20Restaurant%20Success%20Metrics.ipynb)
- [JSON-to-SQLite loading notebook](notebooks/SQL_Dataload_Yelp.ipynb)
- [Project presentation](presentation/Yelp-Data-Analysis-Restaurant-Success-Metrics.pptx)

## Analysis scope

The notebooks inspect Yelp business, review, user, tip, and check-in tables. The analysis includes restaurant-category filtering, descriptive summaries, engagement comparisons, correlations, user segmentation, geographic summaries, and time-based exploration. It also defines a custom score using average rating and the logarithm of review count. That score is an exploratory ranking created for this analysis; it should not be interpreted as a validated business success measure.

## Dataset and provenance

The project README attributes the source to the [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/). Raw dataset files and the generated SQLite database are not included in this repository. Obtain the dataset from its source and review its terms before use. No dataset version or download date is recorded here.

## Reproducibility status

A clean rerun is not currently documented or verified:

- The loading notebook uses local absolute paths beginning with `D:/hp/`; these must be changed to match your environment.
- The loader creates `yelp.db` in its current working directory. The analysis notebook expects `yelp.db` in its current working directory as well.
- The README previously described a `data/yelp.db` file, but no database or `data/` directory is tracked here.
- The notebooks do not include a pinned dependency file or complete environment specification.
- Saved notebook outputs are present, but they do not demonstrate that the notebooks can be rerun from a fresh checkout.

To reproduce the work, obtain the source JSON files, update the paths in the loader notebook, create the SQLite database, and then run the analysis notebook from a working directory where it can access that database. The current notebook setup may need further repair before it runs end to end.

## Technical review notes

- The analysis defines `success_score = avg_rating × ln(review_count)`; this is a project-defined exploratory score, not a validated outcome.
- The README previously claimed standard IQR outlier removal. The notebook's displayed bounds use `q3 - q1 * iqr` and `q3 + q1 * iqr`, so the method needs correction or more precise documentation before calling it standard IQR filtering.
- A seasonal decomposition call in the notebook uses the model string `multiplicatice`. Review and correct it before claiming the time-series workflow reruns successfully.
- Correlations and group comparisons in this observational dataset describe associations; they do not establish causal effects or support the business-impact recommendations previously listed.

## Technology shown in the notebooks

Python, pandas, NumPy, SQLite, SQLAlchemy, Matplotlib, Seaborn, Folium, GeoPy, and Statsmodels.

## Next improvements

1. Replace machine-specific paths with configurable relative paths.
2. Add a data dictionary for the fields and tables used.
3. Add a dependency file and concise setup instructions.
4. Correct and document the outlier rule and seasonal decomposition call.
5. Rerun both notebooks from a clean checkout using the sourced data, then capture a real output screenshot and update this status.
6. Reconcile any numerical results against the rerun before publishing them.

---

Independent practice project; not client work.
