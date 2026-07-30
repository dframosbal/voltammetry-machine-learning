# Voltammetry and Machine Learning

A reproducible Python project for learning how electrochemical signals can be processed and used to build predictive models.

The first notebook analyzes differential pulse voltammetry (DPV) data for ascorbic acid (AA) while dopamine (DA) remains fixed.

## Notebook 01

`notebooks/01_exploratory_voltammetry_analysis.ipynb`

Workflow:

1. Load and reshape the raw DPV file.
2. Validate the potential grid and data quality.
3. Visualize experimental voltammograms.
4. Assess AA–DA peak overlap.
5. Build an exploratory univariate calibration.
6. Train Ridge and PLS regression models with nested LOOCV.
7. Compare the complete signal with the 0.00–0.45 V window.
8. Interpret Ridge coefficients by potential region.
9. Export figures, processed data, and result tables.

## Project structure

```text
voltammetry-machine-learning/
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
├── figures/
├── notebooks/
│   └── 01_exploratory_voltammetry_analysis.ipynb
├── results/
├── .gitignore
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Dataset

The raw file is not redistributed in this repository. Download the following file from Dryad and place it in `data/raw/`:

```text
Data_Figure_6A_DPV_individual_concentration_AA_vs_potential.csv
```

Dataset citation:

> Ngac, Long Phi; Tran, Hoang Vinh; Nguyen, Tuan Khac; Tran, Luyen Thi (2026). Data from: *Synergistic effect of α-Fe2O3/CuO heterojunction nanocomposite for enhanced electrochemical simultaneous detection of dopamine and ascorbic acid*. Dryad. https://doi.org/10.5061/dryad.fxpnvx17k

## Run in Google Colab

1. Open the notebook from the `notebooks/` folder.
2. Run the cells in order.
3. Upload the Figure 6A CSV file when requested.
4. Commit the notebook and generated outputs after reviewing them.

## Local installation

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Limitations

The dataset contains one voltammogram per concentration level. The reported metrics are exploratory and are not a complete analytical validation.

## Planned extension

`02_dopamine_concentration_prediction.ipynb`

## License

The project code is released under the MIT License. The dataset remains subject to the terms specified by Dryad.
