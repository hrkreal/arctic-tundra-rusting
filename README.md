# A machine learning framework for landscape-scale detection of iron-cycling bacteria in the Arctic tundra

This repository contains the code and data used to generate the results presented in the manuscript: **A machine learning framework for landscape-scale detection of iron-cycling bacteria in the Arctic tundra**.

<!--
> **A machine learning framework for landscape-scale detection of iron-cycling bacteria in the Arctic tundra**
> *{{Author list — e.g., H. R. K. Real, A. B. Michaud, D. Liu, … }}*
> *Ecological Informatics* (in review). Manuscript no. ECOINF-D-26-02032.
> {{DOI once assigned}}

This repository contains the classification and accuracy-assessment pipeline used to map biogenic iron mats (BIMs) and metallic sheen from 2 cm unoccupied aerial vehicle (UAV) multispectral imagery near Toolik Field Station, Alaska, together with the reference data and scripts needed to reproduce the reported results.

---
-->
## Overview

We trained a per-pixel Random Forest (RF) classifier is at our primary study site (Site 21A) on spectral, textural (GLCM on the first principal component), and topographic features, and applied the model to map three classes: biogenic iron mats (BIMs), metallic sheen, and background. To obtain an unbiased estimate of RF model generalization, we implemented a **spatial cross-validation framework** to avoid spatial autocorrelation leakage, and the transfer to independent study sites (21B, 19C, 19D) is assessed with **design-based, area-weighted accuracy estimators** following [Olofsson et al. (2014).](https://www.sciencedirect.com/science/article/pii/S0034425714000704?via=ihub)

Key methodological elements:
- Spatial block cross-validation (KMeans clustering of 10 m blocks into spatially contiguous folds).
- Area-weighted (stratified) accuracy and area estimation with standard errors.
- Multi-site, cross-year, cross-resolution transferability assessment.

---

## Repository structure

```
.
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt            # pip environment
├── environment.yml             # conda environment (recommended for the geospatial stack)
├── .gitignore
├── notebooks/
│   ├── 01_spatial_cv_rf.ipynb          # feature stack, spatial CV, tuning, final model
│   ├── 02_model_transfer.ipynb         # apply model to transfer sites; probability maps & thresholding
│   └── 03_accuracy_assessment.ipynb    # area-weighted (Olofsson) estimators, tables
├── scripts/
│   └── olofsson_area_weighted.py       # stand-alone area-weighted accuracy/area estimators
├── data/
│   ├── validation/                     # per-site reference points (small; included here)
│   │   ├── Site_21B_validation.xlsx
│   │   ├── Site_19C_validation.xlsx
│   │   └── Site_19D_validation.xlsx
│   └── README.md                       # pointers to large raster data (Arctic Data Center)
├── models/                             # saved RF model(s) (.joblib) — optional, see note
└── figures/                            # generated figures
```

> **Large raster data are not stored in this repository.** Orthomosaics, DEMs, and derived feature rasters are archived at the Arctic Data Center (see **Data availability**). Only lightweight reference data and code live here.

---

## Data availability

| Dataset | Repository | Identifier |
|---|---|---|
| UAV multispectral orthomosaics & DEMs (Sites 21A, 21B, 19C, 19D) | Arctic Data Center | {{DOI — e.g., doi:10.18739/XXXXXXX}} |
| Derived feature rasters (indices, GLCM, topographic) | Arctic Data Center | {{DOI or "available on request / same package"}} |
| 16S rRNA gene sequences (microbial community) | {{NCBI SRA / BioProject}} | {{Accession — e.g., PRJNAXXXXXX}} |
| Reference (validation) points | This repository | `data/validation/` |
| Analysis code | This repository {{+ Zenodo archive DOI}} | {{Zenodo DOI}} |

To reproduce the full pipeline, download the raster data from the Arctic Data Center link above and set the data directory path at the top of each notebook (`DATA_DIR`).

---

## Requirements

Python ≥ 3.10. The geospatial stack (`rasterio`, `geopandas`) installs most reliably via conda:

```bash
conda env create -f environment.yml
conda activate arctic-iron-mats
```

or with pip:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Exact versions used for the published results are pinned in `requirements.txt`; see that file to reproduce the original environment.

---

## Usage

1. **Obtain the data.** Download rasters from the Arctic Data Center (see above) and note the local path.
2. **Set `DATA_DIR`** at the top of each notebook to that path.
3. **Run the notebooks in order:**
   - `01_spatial_cv_rf.ipynb` — builds the feature stack, performs spatial block cross-validation and hyperparameter tuning, trains and saves the final model, and produces feature-importance plots.
   - `02_model_transfer.ipynb` — applies the trained model to the transfer sites, writes classified and class-probability rasters, and supports probability thresholding.
   - `03_accuracy_assessment.ipynb` — computes area-weighted accuracy and area estimates with standard errors from the reference points, and reproduces the accuracy tables.

The stand-alone estimators in `scripts/olofsson_area_weighted.py` can be called directly on any confusion matrix plus per-class mapped areas.

---

## How to cite

If you use this code or data, please cite the paper and the archived code release:

```
{{Author list}}. ({{year}}). A machine learning framework for landscape-scale
detection of iron-cycling bacteria in the Arctic tundra. Ecological Informatics,
{{volume}}, {{article/DOI}}.
```

See `CITATION.cff` for machine-readable citation metadata.

---

## License

Code is released under the MIT License (see `LICENSE`). Reference data in `data/` are released under {{CC-BY-4.0 — confirm}}. Raster data are governed by the license of the Arctic Data Center archive.

---

## Acknowledgements

Fieldwork was conducted at/near Toolik Field Station, Alaska. {{Funding sources and grant numbers}}. Computation was performed on the Ohio Supercomputer Center ({{allocation}}). {{Any additional acknowledgements}}.

## Contact

{{Corresponding author name}} — {{email}}
{{Lead analyst / repository maintainer: GitHub @{{handle}}}}
