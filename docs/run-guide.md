# Reproduction guide

## Python

From the repository root, with Python 3 installed:

```sh
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python python/verify_selected_models.py
python python/reproduce_advanced_models.py
```

The verification script checks the three selected RMSE values against the archived references. The supplementary script reproduces a subset of models, not all 30 specifications or native SPSS outputs. Dependency versions are not pinned because the original environment is not documented.

## IBM SPSS Statistics 26

Download a compatible original SAV file from the [artifact index](artifact-index.md). Open it in SPSS, check chronological quarterly ordering, the Residential, Commercial and Agricultural variables, and the active dataset name DataSet1. Use a clean copy for each script. Open the relevant SPS file from the index and run it. The archived syntax uses 36 training quarters; the Holt–Winters script predicts through the end of the data. Review existing SPV files using the SPSS Viewer. See the [illustrated guide](SPSS-guide.md) for details. The original additive Holt–Winters SPS is missing; the guide contains a documented example. No native SPSS rerun was performed during migration.

## Excel

Open the original workbooks listed in the [artifact index](artifact-index.md). Preserve the archived copies when recalculating or editing. The historical indices are index points, not SAR prices.
