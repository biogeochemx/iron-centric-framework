# An iron-centric framework for tracking redox biogeochemistry in paddy soils

Reproducible code and figures accompanying the paper **"An iron-centric framework for tracking redox biogeochemistry in paddy soils."** This repository provides the notebooks used to generate **Figures 1, 3, and 4** of the paper.

## Authors

Qianrui Huangfu<sup>1,2</sup>, Luoqin Shen<sup>1,3</sup>, Bang Ni<sup>1,2</sup>, Shuai Du<sup>1,2</sup>, Sha Zhang<sup>1,2,*</sup>

<sup>1</sup> State Key Laboratory of Regional and Urban Ecology, Ningbo Observation and Research Station, Institute of Urban Environment, Chinese Academy of Sciences, Xiamen 361021, China<br>
<sup>2</sup> Zhejiang Key Laboratory of Urban Environmental Processes and Pollution Control, Chinese Academy of Sciences Haixi Industrial Technology Innovation Center in Beilun, Ningbo 315830, China<br>
<sup>3</sup> College of Resources and Environment, University of Chinese Academy of Sciences, Beijing 100049, China

<sup>\*</sup> Corresponding author

### Corresponding author

**Sha Zhang** — Assistant Research Professor

- ORCID: [0000-0002-8080-5073](https://orcid.org/0000-0002-8080-5073)
- Email: biogeochemx@outlook.com · szhang@iue.ac.cn
- Tel: +86-17798590069
- Address: Ningbo Observation and Research Station, Institute of Urban Environment, Chinese Academy of Sciences

## Overview

The paper develops an **iron-centric framework** for tracking redox biogeochemistry in flooded paddy soils. Because dissolved Fe(II) integrates the progress of microbial reduction and rises monotonically along the redox ladder within the freshwater circumneutral envelope, total dissolved Fe (TDFe) serves as a process-window indicator of the iron- and arsenic-mobilising transition. The code in this repository reproduces the three quantitative figures that support the framework:

- the coupled **iron–arsenic release signal** in paddy porewater,
- the **ferric hydrolysis solubility ceiling** that anchors the Fe(II) interpretation, and
- the **applicability domain** of TDFe as a process-window indicator, including the sulfide-driven failure boundary.

## Figures and notebooks

| Notebook | Figure | Output | Description |
|----------|--------|--------|-------------|
| [`Fig1.ipynb`](Fig1.ipynb) | Fig. 1 | `figures/fig2_heatmaps_FeAs_tanteal.png` | Spatiotemporal heatmaps of dissolved Fe and As in paddy porewater (re-zeroed depth vs. day). Data source: Guo et al. (2024), *Soil & Environmental Health*. |
| [`Fig3.ipynb`](Fig3.ipynb) | Fig. 3 | `figures/fig3.svg`, `figures/fig3.tif` | Ferric hydrolysis solubility ceiling for paddy porewater, computed from the hydrolysis constants of Stefánsson (2007). |
| [`Fig4.ipynb`](Fig4.ipynb) | Fig. 4 | `figures/Fig4_v2_ads_sec.png` | Applicability domain of TDFe as a process-window indicator, from a zero-dimensional steady-state model with re-oxidation, sulfide precipitation, adsorption, secondary-mineral precipitation, and export. |

## Repository structure

```
.
├── Fig1.ipynb            # Porewater Fe/As heatmaps
├── Fig3.ipynb            # Ferric hydrolysis solubility ceiling
├── Fig4.ipynb            # TDFe applicability domain (steady-state model)
├── data/
│   ├── F2_Fe.csv         # Dissolved Fe grid for Fig. 1
│   └── F2_As.csv         # Dissolved As grid for Fig. 1
├── figures/              # Pre-rendered figure outputs
│   ├── fig2_heatmaps_FeAs_tanteal.png
│   ├── fig3.svg
│   ├── fig3.tif
│   └── Fig4_v2_ads_sec.png
├── requirements.txt
└── README.md
```

## Running the code

The notebooks run with **Python 3** and the standard scientific stack. Install the dependencies:

```bash
pip install -r requirements.txt
```

Then open any notebook in Jupyter (Lab or Notebook) and run all cells. The `data/` folder is included so that `Fig1.ipynb` runs out of the box using relative paths; `Fig3.ipynb` and `Fig4.ipynb` are self-contained (all parameters are hard-coded constants from the cited literature). Run the notebooks from the repository root.

## Data

- `data/F2_Fe.csv` and `data/F2_As.csv` are the dissolved Fe and As concentration grids used in Fig. 1, digitised/derived from the high-resolution porewater dataset of Guo et al. (2024), *Soil & Environmental Health* 2(1), 100057.
- Fig. 3 and Fig. 4 require no external data; all constants are sourced from the cited primary literature within each notebook.

## Citation

If you use this code in your work, please cite:

> Huangfu Q., Shen L., Ni B., Du S., Zhang S. *An iron-centric framework for tracking redox biogeochemistry in paddy soils.*

## License

MIT License. See [LICENSE](LICENSE) for details.
