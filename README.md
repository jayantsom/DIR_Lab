# Initial DIR research notebooks

## Python 3.12 libraries to install manually

```bash
uv add jupyterlab ipykernel ipywidgets papermill nbformat pydicom SimpleITK numpy scipy matplotlib pandas
```

Start JupyterLab from the project root:

```bash
uv run jupyter lab
```

## Setup

1. Put this folder's five notebooks in `<project-root>/notebooks/`.
2. Keep your data under `<project-root>/Data/raw/patient_01/`.
3. Expected patient folders: `planning/`, `moving/`, and optional `primary/`.
4. Put the RTSTRUCT DICOM file (usually named `RS...`) in `planning/`.
5. Each moving date folder should contain one CBCT DICOM series.
6. Open and run `01_master_orchestrator.ipynb`.

## Notes / current limitations

- The first version processes one planning CT and one moving CBCT per run.
- The preprocessing notebook selects the first CT/CBCT series found in each selected folder. If multiple image series exist, inspect the printed list and refine the selection.
- RTSTRUCT metadata and ROI names are read, but contour-to-mask conversion and structure-guided registration are not implemented yet.
- Rigid, affine and B-Spline use SimpleITK's registration framework. Demons uses SimpleITK's Demons filter.
- The initial evaluation reports image MSE, mutual information, displacement statistics and Jacobian statistics.
- DSC, HD95 and TRE are deliberately not calculated without independent moving-image contours or corresponding landmarks.
- Treat all settings and results as research outputs, not clinical treatment guidance. Validate image geometry, transform direction and field conventions before interpreting results.
