# Voltammetry and Machine Learning

A reproducible learning project that combines experimental electrochemistry, chemometrics, and predictive modeling.

The project uses open differential pulse voltammetry (DPV) data for ascorbic acid (AA) and dopamine (DA) to study individual calibration, simultaneous mixtures, sensor robustness, and real-sample transfer.

## Project objective

The central objective is to understand how an electrochemical sensor and a predictive model can operate as one analytical platform:

```text
Modified electrode
      ↓
Experimental voltammogram
      ↓
Electrochemical preprocessing and variable selection
      ↓
Analyte-specific or multianalyte predictive model
      ↓
Concentration estimate and analytical validation
```

## Notebooks

| Notebook | Purpose | Main finding |
|---|---|---|
| `01_exploratory_voltammetry_analysis.ipynb` | Predict AA while DA remains fixed | Ridge and PLS improve strongly when restricted to 0.00–0.45 V. Ridge achieved an exploratory nested-LOOCV MAE of approximately 36.99 µM. |
| `02_dopamine_concentration_prediction.ipynb` | Predict DA while AA remains fixed | A log-transformed Ridge model over 0.15–0.60 V produced the best balance across the wide concentration range, with an exploratory MAE of approximately 112.15 µM. |
| `03_simultaneous_multianalyte_analysis.ipynb` | Evaluate simultaneous AA–DA mixtures | AA and DA always increase together, producing a rank-one target design. The common mixture level can be predicted, but the analytes cannot be independently identified. Individual models fail when transferred to this new chemical design. |
| `04_sensor_robustness_validation.ipynb` | Evaluate selectivity, repeatability, reproducibility, and stability | Repeatability and reproducibility are strong. Stability is the largest source of variability, especially for AA. |
| `05_real_sample_and_project_synthesis.ipynb` | Evaluate a spiked real sample and integrate the project | Blank subtraction improves conventional estimation, but buffer-trained raw-profile ML models fail under matrix shift. Matrix-matched training is required. |

## Key scientific lessons

### 1. Each analyte may require a different model

AA and DA benefit from different potential windows and target transformations. A shared algorithm is not mandatory; the best analytical strategy can use separate analyte-specific models within the same software pipeline.

### 2. More variables are not always better

Removing potential regions with limited chemical information substantially improves prediction. Electrochemical knowledge should guide model input selection.

### 3. Good cross-validation does not prove multianalyte separation

When two target concentrations are perfectly correlated, a model can predict both labels numerically without learning to distinguish them. Independent concentration variation is required.

### 4. Calibration conditions define the application domain

Models trained with a fixed co-analyte concentration do not automatically generalize to simultaneous mixtures. Models trained in buffer do not automatically generalize to real samples.

### 5. Experimental validation and computational validation must be connected

Repeatability, electrode-to-electrode reproducibility, storage stability, interferents, measurement day, and matrix composition must be included in model design and data splitting.

## Repository structure

```text
voltammetry-machine-learning/
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
├── docs/
│   └── POSTDOCTORAL_LESSONS.md
├── figures/
│   ├── notebook_03/
│   ├── notebook_04/
│   └── notebook_05/
├── notebooks/
│   ├── 01_exploratory_voltammetry_analysis.ipynb
│   ├── 02_dopamine_concentration_prediction.ipynb
│   ├── 03_simultaneous_multianalyte_analysis.ipynb
│   ├── 04_sensor_robustness_validation.ipynb
│   └── 05_real_sample_and_project_synthesis.ipynb
├── results/
│   ├── notebook_03/
│   ├── notebook_04/
│   └── notebook_05/
├── .gitignore
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Dataset

The raw data are not redistributed in this repository.

Download the complete Dryad dataset:

> Ngac, Long Phi; Tran, Hoang Vinh; Nguyen, Tuan Khac; Tran, Luyen Thi (2026). Data from: *Synergistic effect of α-Fe2O3/CuO heterojunction nanocomposite for enhanced electrochemical simultaneous detection of dopamine and ascorbic acid*. Dryad. DOI: `10.5061/dryad.fxpnvx17k`

Place the ZIP file inside:

```text
data/raw/
```

Expected filename:

```text
doi_10_5061_dryad_fxpnvx17k__v20260701.zip
```

When a notebook is opened in Google Colab and the ZIP is not found, it requests a manual upload.

## Installation

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Methodological limitations

- Most concentration levels contain only one voltammogram.
- The simultaneous concentration dataset does not independently vary AA and DA.
- The real-sample dataset contains only one blank and one spiked measurement.
- Reported model metrics are exploratory and are not a substitute for full analytical validation.

A deployable system requires independent replicates, multiple electrodes, multiple days, matrix-matched samples, and an external test set.

## Relevance to future research

The project provides a methodological prototype for a machine-learning-assisted electroanalytical platform. The same logic can be transferred to a modified SPCE sensor for pharmaceutical contaminants, while replacing AA and DA with the target analytes and designing the experimental matrix correctly from the beginning.

## License

The code is released under the MIT License. The source dataset remains subject to the terms specified by Dryad.
