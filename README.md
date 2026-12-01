# Physics-Guided Symbolic Regression for Discovering Closed-Form Force-Displacement Laws of V-Shaped Electrothermal Actuators

## Project overview and objectives

This research compares physics-constrained polynomial regression (PR) and symbolic regression (SR) for predicting the force–displacement response of V-shaped electrothermal actuators using ANSYS finite-element simulation data. The objectives are to discover compact dimensionless force laws, enforce the zero-displacement force condition, quantify accuracy versus complexity, and assess generalisation against held-out geometries and analytical first- and second-kind solutions.

## Dataset and methodology

The saved notebook reports 70 actuator designs, 75 sweep points per design and 5,250 observations. The design-level split is 56 training, 7 validation and 7 test designs (4,200 / 525 / 525 rows). Each split includes all three slenderness classes and both stability classes. The notebook adopts Q ≥ 3.2 as its bistability screen. Hull anchors are reserved for training in the main split. The imported two-beam reaction force is divided by two.

The five inputs are $\Delta=d/h$, $Q=h/t$, $\lambda=L/t$, $\beta=b/t$, and $\bar V^2=v^2\alpha L^2/(\rho_0 k_p t^2)$. The target is $\bar F=fL^3/(EIh)$, where $I=bt^3/12$. Both constrained models use the envelope $\bar F=\Delta g(x)$ so predicted force is exactly zero at zero displacement. PR uses training-set standardisation and ridge regularisation; the selected degree is 5, ridge alpha 10, and 126 fitted coefficients. SR uses genetic programming, constant refinement by Levenberg–Marquardt, and a one-standard-error selection rule; the selected tree has 22 nodes under a cap of 28. The notebook also evaluates residuals, stiffness, stability, analytical predictions, extrapolation, and complexity.

## Existing results

| Model | Test R² | Test RMSE | Test MAE | Complexity |
| --- | ---: | ---: | ---: | --- |
| Constrained PR | 0.98376 | 119.5678 | 70.5196 | 126 coefficients |
| Constrained SR | 0.98477 | 115.8201 | 64.2901 | 22 expression nodes |

RMSE and MAE in this table refer to dimensionless force. The saved dimensional test RMSE is 8454.0819 µN for PR and 23273.4214 µN for SR. See the [archived results](results/README.md) for the displayed equation, split, tables and figures. No new numerical results were computed for this repository.

## Repository contents

- [`V_beam_PR_SR_executed_(10) (2).ipynb`](<V_beam_PR_SR_executed_(10) (2).ipynb>): original executed notebook, unchanged, with code, Markdown and saved outputs.
- `requirements.txt`: Python dependencies and local notebook interface.
- `data/`: original data access and placement instructions.
- `models/`: original model-cache placement instructions.
- `results/`: extracted figures (20 embedded images), displayed text, equation, metrics and split.
- `NOTEBOOK_SHA256.txt`: checksum for verifying the original file.
- `.gitignore`: temporary files and regenerated outputs excluded.

## Installation and execution

### View the submitted results (no training)

Open the notebook on GitHub or in JupyterLab without running cells. All original outputs are retained. Standalone images and textual outputs are available under `results/`.

### Local execution (optional, recomputes results)

Use Python 3.11, open a terminal in the repository root, and run:

```bash
python -m venv .venv
```

Activate with `source .venv/bin/activate` on Linux/macOS or `.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Supply the original Excel data as described in [data/README.md](data/README.md). Supply original trusted search caches if available as described in [models/README.md](models/README.md). Open the notebook and select the Python environment just created. Run cells in order only if recomputation is desired. In Google Colab, upload the original notebook and supply the dataset ZIP when prompted; the notebook includes package checks. For cache reuse, put the cache files in a location searched by the notebook.

**Important:** the supplied notebook sets `RUN_SEARCH = False`, but missing caches trigger fresh symbolic searches. Polynomial fitting and other calculations still run even with caches present. Full execution is not necessary for reviewing the submitted results and may take substantial compute time. Only NumPy 2.4.6 and pandas 2.2.3 versions are recorded; exact versions of the other dependencies and the original runtime are unknown. Full numerical reproducibility has not been verified because the original Excel files and pickle caches were not supplied and the notebook was not run.

## Notebook integrity

The notebook is copied byte-for-byte, retaining its original filename. SHA-256: `1b576564a0a2a7863591ad9e3f130bc1b7d95f768ed172a8238f68b7804e4f1b`. To verify, run `sha256sum -c NOTEBOOK_SHA256.txt` on systems with that utility, or use PowerShell `Get-FileHash -Algorithm SHA256` on the notebook and compare the digest.

## Submission

Extract the ZIP and upload the contents of the repository root to GitHub, including `.gitignore`. Add original data and caches only if available and permitted to share. No license is assigned here because no licensing instructions were supplied.
