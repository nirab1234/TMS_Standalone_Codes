# Standalone TMS Performance Analysis

This repository contains Jupyter notebooks developed for a study of the standalone performance of the **Temporary Muon Spectrometer (TMS)** in the **DUNE Near Detector complex**. The analysis uses simulated TMS reconstruction files to study:

- fiducial-volume optimization;
- geometrical acceptance for muons and hadrons;
- reconstructed-track containment;
- muon-versus-hadron particle identification;
- range-based muon-energy reconstruction;
- hadron-energy reconstruction with regression models; and
- energy-resolution measurements using Crystal Ball fits.

The code was developed as part of a thesis analysis and is intended for research, validation, and reproducibility studies. It is not an official DUNE software release.

---

## Repository contents

| Notebook | Purpose |
|---|---|
| `FOMoptimize.ipynb` | Optimizes asymmetric TMS fiducial-volume margins using the figure of merit \(S/\sqrt{S+B}\). It compares reconstructed containment with truth containment and saves scan plots, masks, clearances, and summary tables. |
| `FutherSkimmedEvents.ipynb` | Produces three-dimensional event displays from a previously skimmed ROOT file. It plots `TrackHitPos` together with reconstructed start and end positions for the first 20 valid events. |
| `Acceptance_energy_fixed_cleanbins_muon_hadron_xlabel_fixed(1).ipynb` | Calculates one- and two-dimensional geometrical acceptance for both muons and hadrons as functions of true energy, direction, path length, and spatial coordinates. |
| `detailed_tabular_muon_hadron_pid_energy_reconstruction_RUNNED(2).ipynb` | Performs track-level feature extraction, data-quality checks, event-level dataset splitting, MLP particle identification, hadron-energy regression, and extensive performance evaluation. |
| `MuonresCut2_53.ipynb` | Reconstructs contained-muon energy from track range and evaluates the fractional energy resolution with global and energy-binned Crystal Ball fits for energies up to 6 GeV. |

---

## Analysis workflow

A typical analysis sequence is:

1. **Optimize the fiducial volume** with `FOMoptimize.ipynb`.
2. **Apply the chosen containment bounds** when creating or selecting the analysis sample.
3. **Inspect contained tracks** with `FutherSkimmedEvents.ipynb`.
4. **Calculate muon and hadron acceptance** with the acceptance notebook.
5. **Train and evaluate the particle-identification model** with the tabular PID notebook.
6. **Reconstruct particle energies** using class-dependent methods.
7. **Measure the muon energy resolution** with `MuonresCut2_53.ipynb`.

The notebooks are largely self-contained, but file paths and output directories must be configured before execution.

---

## Physics definitions

### Fiducial-volume figure of merit

The optimized selection is determined using

\[
\mathrm{FOM}=\frac{S}{\sqrt{S+B}},
\]

where:

- \(S\) is the number of reconstructed-contained tracks whose truth-matched start and end positions also satisfy the same fiducial-volume cut;
- \(B\) is the number of reconstructed-contained tracks whose truth-matched positions fail that cut.

### Geometrical acceptance

For a bin \(i\), the acceptance is

\[
A_i=\frac{N_i^{\mathrm{selected}}}{N_i^{\mathrm{denominator}}}.
\]

The denominator contains truth-matched particle candidates satisfying the event-level and truth requirements. The numerator additionally requires the reconstructed start and end positions to lie inside the selected TMS fiducial volume.

### Muon range-based energy

The reconstructed muon energy is estimated from the reconstructed three-dimensional track length:

\[
E_{\mu}^{\mathrm{reco}}
=
1.75\,
L_{\mu}^{\mathrm{reco}}(\mathrm{mm})
\times 10^{-3}\ \mathrm{GeV}.
\]

The factor \(1.75~\mathrm{MeV/mm}\) is used as an effective range-to-energy conversion.

### Fractional energy resolution

The fractional residual is defined as

\[
\frac{\Delta E}{E}
=
\frac{E^{\mathrm{reco}}-E^{\mathrm{true}}}
     {E^{\mathrm{true}}}.
\]

The core resolution is obtained from the width parameter of a Crystal Ball fit to this distribution.

---

## Data format

The notebooks read DUNE TMS reconstruction ROOT files with `uproot` and `awkward`. They primarily use the following trees.

### `Reco_Tree`

Commonly used branches include:

- `EventNo`
- `nTracks`
- `StartPos`
- `EndPos`
- `Length`
- `Length_3D`
- `Momentum`
- `EnergyRange`
- `EnergyDeposit`
- `TrackHitPos`

### `Truth_Info`

Commonly used branches include:

- `EventNo`
- `RecoTrackPrimaryParticlePDG`
- `RecoTrackPrimaryParticleTrueMomentumEnteringTMS`
- `RecoTrackPrimaryParticleTruePositionStart`
- `RecoTrackPrimaryParticleTruePositionEnd`
- charged-current interaction information; and
- truth-vertex coordinates from `TrueVtxX/Y/Z` or `NeutrinoX4`, depending on availability.

Branch availability may differ between production versions. Several notebooks check for alternative branch names, but the input schema should still be verified before running the complete analysis.

---

## Configured data location

The notebooks are currently configured to read MiniProdN5p3 TMSRECO files from paths similar to:

```text
/exp/dune/data/users/nsharma1/MiniProdN5p3_TMS_FILES/tmsreco/**/*.root
```

The event-display notebook uses a merged, previously skimmed file:

```text
/exp/dune/data/users/nsharma1/MiniProdN5p3_TMS_FILES/merged/
MiniProdN5p3_NDComplex_FHC.tmsreco.full.sanddrift.AllTracksInsideTMS_Tight.root
```

These files are not included in this repository. Update `FILE_GLOB`, `INPUT_DIR`, or `input_file` in each notebook to match the local data location.

---

## Fiducial-volume configuration

The downstream acceptance, PID, and event-display notebooks currently use the following tight TMS bounds:

| Coordinate | Minimum [mm] | Maximum [mm] |
|---|---:|---:|
| \(x\) | -3369.0 | 3369.0 |
| \(y\) | -2926.0 | 241.8 |
| \(z\) | 11234.0 | 18335.0 |

The nominal bounds used in the FOM optimization notebook are:

| Coordinate | Minimum [mm] | Maximum [mm] |
|---|---:|---:|
| \(x\) | -3419.0 | 3419.0 |
| \(y\) | -2976.0 | 291.8 |
| \(z\) | 11134.0 | 18535.0 |

> **Reproducibility note:** The saved execution of `FOMoptimize.ipynb` reports an optimum with \(z_{\min}\) and \(z_{\max}\) margins of 50 mm and 170 mm, respectively, while the downstream notebooks use a separately fixed tight volume. For a fully consistent rerun, choose one optimized volume and update the constants in every notebook.

---

## Muon/hadron particle identification

The PID notebook extracts 11 reconstructed track features:

1. `StartX_mm`
2. `StartY_mm`
3. `StartZ_mm`
4. `EndX_mm`
5. `EndY_mm`
6. `EndZ_mm`
7. `Momentum_reco`
8. `Length_3D_mm`
9. `Length_mm`
10. `EnergyRange_reco`
11. `EnergyDeposit_reco`

Truth labels are defined as:

- `0`: hadron;
- `1`: muon.

The train, validation, and test split is performed at the **event level**, using `(file, event_no)`, so tracks from the same event are not divided across different subsets. The configured split is 70% training, 15% validation, and 15% testing.

The classifier is a PyTorch multilayer perceptron with:

- 11 input features;
- hidden layers of 64 and 32 nodes;
- batch normalization;
- ReLU activations;
- dropout;
- weighted cross-entropy loss; and
- AdamW optimization.

The best model state is selected using validation loss.

---

## Energy reconstruction

### Muons

Muon-like tracks use the range-based estimate derived from `Length_3D`.

### Hadrons

The PID and energy-reconstruction notebook compares three hadron-energy approaches:

1. a linear calibration of reconstructed energy deposit;
2. a histogram gradient-boosting regressor; and
3. a PyTorch MLP regressor.

The reconstructed energy assigned to a track depends on its predicted particle class.

---

## Saved-run results

The executed notebooks contain the following analysis snapshot. These values depend on the selected files, cuts, model configuration, and evaluation sample.

### Fiducial-volume optimization

For the saved FOM scan:

- baseline FOM: `65.8655`;
- optimized FOM: `71.8308`;
- optimized signal: `6499`;
- optimized background: `1687`.

### PID diagnostic

For the saved diagnostic evaluated over the entire reliable extracted sample:

- accuracy: approximately `0.78`;
- ROC AUC: `0.8786`;
- balanced accuracy: `0.7928`.

Because these numbers are reported for the complete reliable sample rather than exclusively for an untouched test sample, they should be treated as analysis diagnostics rather than final held-out performance estimates.

### Muon energy resolution

For selected contained muons with both reconstructed and true energies below 6 GeV, the saved global Crystal Ball fit gives a core resolution of approximately:

\[
\sigma_{\mathrm{CB}} = 10.6\%.
\]

---

## Software requirements

The notebooks were run with Python 3.9 and require the following packages:

```text
numpy
pandas
matplotlib
scipy
scikit-learn
uproot
awkward
torch
jupyter
ipython
```

Install the main dependencies with:

```bash
python -m pip install numpy pandas matplotlib scipy scikit-learn uproot awkward torch jupyter ipython
```

A CUDA-capable GPU is optional. The PyTorch notebook automatically uses CUDA when available and otherwise runs on the CPU.

---

## Running the notebooks

Clone the repository:

```bash
git clone https://github.com/USERNAME/REPOSITORY-NAME.git
cd REPOSITORY-NAME
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib scipy scikit-learn uproot awkward torch jupyter ipython
```

Start Jupyter:

```bash
jupyter lab
```

Before running a notebook:

1. update its input ROOT-file path;
2. verify the required trees and branches;
3. verify the fiducial-volume constants;
4. choose the number of files to process;
5. set the output directory; and
6. remove an old cache file when changing the input sample or feature-selection logic.

In particular, the PID notebook defaults to:

```python
MAX_FILES = 100
```

Set it to `None` to process every file matched by `INPUT_GLOB`.

---

## Main generated outputs

Depending on the notebook, generated products include:

- fiducial-margin scan CSV files;
- FOM, signal, and background plots;
- optimized masks and clearance arrays in NPZ format;
- three-dimensional track-hit event displays;
- muon and hadron acceptance plots;
- acceptance arrays in NPZ format;
- extracted track-feature tables;
- trained PyTorch model files;
- training-history CSV files;
- confusion matrices;
- ROC and precision-recall curves;
- threshold and probability-calibration plots;
- permutation-importance plots;
- reconstructed-versus-true energy plots;
- fractional energy-resolution distributions; and
- global and energy-binned Crystal Ball fit plots.

Most products are written into notebook-specific output directories rather than the repository root.

---

## Reproducibility notes

- Random seeds are set in the PID notebook for NumPy and PyTorch.
- Tracks are split by event rather than independently by row.
- The feature cache should be deleted whenever input files, fiducial cuts, branch choices, or feature definitions change.
- ROOT files and large generated outputs should not be committed directly to Git.
- Results can change when production versions or reconstruction branches change.
- Verify whether truth position branches are stored in millimetres or metres before changing `TRUTH_POS_SCALE`.
- Acceptance and resolution results should always be quoted together with the relevant event selection, fiducial volume, energy range, and minimum-statistics requirements.

---

## Suggested `.gitignore`

```gitignore
# Jupyter
.ipynb_checkpoints/

# Python
__pycache__/
*.py[cod]
.venv/
venv/

# Large analysis files
*.root
*.pkl
*.pt
*.npz

# Generated tables and plots
*.csv
*.png
*.pdf

# Notebook output directories
tabular_pid_output/
trackhitpos_3d_1event_plots/
muon_energy_resolution_crystalball_Emax6GeV/
tms_acceptance_plots_*/
```

Remove individual patterns from `.gitignore` when selected figures or summary tables are intentionally tracked.

---

## Citation

When using this repository in a thesis, publication, or presentation, cite the associated thesis or analysis note and include the GitHub repository URL.

A repository citation can be written as:

```text
N. Sharma, “Standalone TMS Performance Analysis,” GitHub repository,
https://github.com/USERNAME/REPOSITORY-NAME, accessed YYYY-MM-DD.
```

Replace the placeholder username, repository name, and access date before use.

---

## Acknowledgements

This work uses simulated data and reconstruction products developed within the DUNE collaboration. The analysis relies on the scientific Python ecosystem, including NumPy, pandas, Matplotlib, SciPy, scikit-learn, Uproot, Awkward Array, and PyTorch.

---

## License

Add the license that applies to this repository and the underlying collaboration software. Do not assume that simulation files, collaboration-internal data products, or DUNE software are redistributable merely because the analysis notebooks are hosted publicly.

---

## Contact

For questions about this analysis, open a GitHub issue or contact the repository author.
