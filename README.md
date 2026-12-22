# A machine learning framework for landscape-scale detection of iron-cycling bacteria in the Arctic tundra

This repository contains the code and data used to generate the results presented in our manuscript, **"A machine learning framework for landscape-scale detection of iron-cycling bacteria in the Arctic tundra."**

<!--
> **A machine learning framework for landscape-scale detection of iron-cycling bacteria in the Arctic tundra**
> *{{Author list — e.g., H. R. K. Real, A. B. Michaud, D. Liu, … }}*
> *Ecological Informatics* (in review). Manuscript no. ECOINF-D-26-02032.
> {{DOI once assigned}}

This repository contains the classification and accuracy-assessment pipeline used to map biogenic iron mats (BIMs) and metallic sheen from 2 cm unoccupied aerial vehicle (UAV) multispectral imagery near Toolik Field Station, Alaska, together with the reference data and scripts needed to reproduce the reported results.

---
-->
## Overview

We trained a per-pixel Random Forest (RF) classifier at our primary study site (Site 21A) on spectral, textural (GLCM on the first principal component), and topographic features, and applied the model to map three classes: biogenic iron mats (BIMs), metallic sheen, and background. To obtain an unbiased estimate of RF model generalization, we implemented a **spatial cross-validation framework** to avoid spatial autocorrelation leakage, and the transfer to independent study sites (21B, 19C, 19D) is assessed with **area-weighted accuracy estimators** following [Olofsson et al. (2014).](https://www.sciencedirect.com/science/article/pii/S0034425714000704?via=ihub)

**Key methodological elements:**
- Spatial block cross-validation (K-Means clustering of 10 m blocks into spatially contiguous folds).
- Independent expert validation and uncertainty estimation using binomial standard errors. 
- Multi-site, cross-year, cross-resolution transferability assessment.
- Area-adjusted error matrices and associated standard errors.

---

## Repository structure

```
.
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt            # pip environment
├── environment.yml             # conda environment
├── .gitignore
├── notebooks/
│   ├── 01_spatial_cv_rf_site21A.ipynb          # feature stack, spatial CV, hyperparameter tuning, and final model prediction;
│   ├── 02_spatial_cv_rf_transfer_sites.ipynb         # apply model to transfer sites;    
├── scripts/
│   └── olofsson_area_weighted.py       # stand-alone area-weighted accuracy/area estimators
├── data/
│   ├── validation/                     # per-site reference points
│   │   ├── Site_21B_validation.xlsx
│   │   ├── Site_19C_validation.xlsx
│   │   └── Site_19D_validation.xlsx
│   └── README.md                       # pointers to large raster data (Arctic Data Center)
├── models/                             # saved RF model (.joblib)
└── figures/                            # generated figures
```

Original Orthomosaics and DEMs are archived at the Arctic Data Center (see **Data availability**). Only model analysis data, lightweight reference data, and code are stored in this repository.

---

## Data availability

| Dataset | Repository | Identifier |
|---|---|---|
| UAV multispectral orthomosaics & DEMs (Sites 21A, 21B, 19C, 19D) | Arctic Data Center | Site 21A: [10.18739/A2X921M78](https://doi.org/10.18739/A2X921M78); Site 21B: [10.18739/A2SJ19T34](https://doi.org/10.18739/A2SJ19T34); Sites 19C & 19D: [10.18739/A25T3G26Q](https://doi.org/10.18739/A25T3G26Q) |
| Derived feature rasters (indices, GLCM, topographic) | Zenodo archive | {{Zenodo DOI to be added later}} |
| 16S rRNA gene sequences (microbial community) | NCBI SRA | NCBI Accession Number for sequence data deposit: PRJNA769663 |
| Reference (validation) points | This repository | `data/validation/` |
| Analysis code | This repository {{+ Zenodo archive DOI}} | {{Zenodo DOI to be added later}} |

<!-- To reproduce the full pipeline, download the raster data from the Arctic Data Center link above and set the data directory path within each notebook (`DATA_DIR`). -->

---

## Requirements

The analysis was run with **Python 3.9** in a conda environment. The geospatial
stack (`rasterio`, `geopandas`, `gdal`) installs most reliably from conda-forge,
so conda is the recommended route:

​```bash
conda env create -f environment.yml
conda activate arctic-iron-mats
​```

Two environment files are provided:
- **`environment.yml`** — portable specification (exact package versions, no
  platform-specific build strings) for recreating the analysis environment.
- **`environment-lock.yml`** — the full build-pinned snapshot of the original
  environment (Ohio Supercomputer Center, Linux x86-64), for exact reproduction
  on a matching platform.

A pip-only **`requirements.txt`** is also provided for the core analysis
packages. The conda route is preferred, because several geospatial libraries
(GDAL, rasterio, pyproj) are difficult to build correctly from pip alone.

<!-- ## Requirements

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

--- -->

## Usage

1. **Obtain the data.** Download rasters from the Arctic Data Center (see above) and note the local path.
2. **Set `DATA_DIR`** within each notebook to that path.
3. **Run the notebooks in order:**
   - `01_spatial_cv_rf_site21A.ipynb` — builds the feature stack, performs spatial block cross-validation and hyperparameter tuning, trains and saves the final model, and produces feature-importance plots, and final predicted model output for Site 21A.
   - `02_spatial_cv_rf_transfer_sites.ipynb` — run individually to apply the trained model to the each transfer site and produce final predicted maps.

---

<!-- ## How to cite

If you use this code or data, please cite the paper and the archived code release:

```
{{Author list}}. ({{year}}). A machine learning framework for landscape-scale
detection of iron-cycling bacteria in the Arctic tundra. Ecological Informatics,
{{volume}}, {{article/DOI}}.
```

See `CITATION.cff` for machine-readable citation metadata.

--- -->

## License

Code is released under the MIT License (see `LICENSE`).

---

## Acknowledgements

Funding for this project was provided by US National Science Foundation Division of Environmental Biology (Award #1754358 to DE). ROM was supported by the National Science Foundation for the Bigelow Laboratory REU program (NSF Grant OCE 1460861)-REU Site: Bigelow Laboratory for Ocean Sciences-Undergraduate Research Experience in the Gulf of Maine and the World Ocean. We thank the Toolik Field Station staff for support and logistics of this project and the Toolik Field Station GIS team for drone flight support. WB Bowden, P Villard, and FW Sutor assisted with field season planning and sampling. We thank T. Chudley for fruitful discussions on accuracy assessment metrics, D. Djoffon for initial expert validation programming, and S. Hossain for guidance in utilizing the computational resources of the Ohio Supercomputer Center (OSC). All computing was done using the Pitzer cluster of the Ohio Supercomputer Center (Ohio Supercomputer Center, 1987; Ohio Supercomputer Center, 2018).

## Contact

**PI:** Alexander B. Michaud, The Ohio State University School of Earth Sciences. <br> **Email: michaud.58@osu.edu** <br> <br>
**GeoAI Lead/Repository Maintainer:** H Rainak Khan Real, Department of Geography, The Ohio State University. <br> **GitHub: @hrkreal** <br> **Email: real.16@osu.edu**
