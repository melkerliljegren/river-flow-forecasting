# river-flow-forecasting

Project in FMS051/MASM17 Time Series Analysis (2026): modelling and predicting the
daily water flow of Emån at Emsfors, using air temperature and precipitation in
Målilla as external inputs.

## Layout

| Path | Contents |
|---|---|
| `notebooks/project.ipynb` | The final analysis, parts A–D |
| `notebooks/melker.ipynb`, `notebooks/wilhelm.ipynb` | One working copy each, same layout as `project.ipynb` |
| `data/projectData26.mat` | Water flow, temperature and precipitation, 1988–1993 |
| `docs/proj26.pdf` | Project description |
| `submission/` | Prediction code for the examination server, and the practice benchmark |
| `figures/` | Figures exported for the report |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

This also installs the course library `tsa_lth` from the course repository.
Select `.venv` as the kernel when opening the notebook.

## Practice benchmark

```bash
python submission/tsa26_benchmark.py submission/example_submission.py
```

## Working together

- Each of us works only in our own notebook, so the two never conflict in a merge.
- All three notebooks have the same sections. When a part is done, we copy the
  version we are happiest with into `project.ipynb`.
- Say so before editing `project.ipynb`, and pull first, so only one of us changes it at a time.
