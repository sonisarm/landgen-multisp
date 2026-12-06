## Code for publication "*Do co-occurring species share common drivers of connectivity? Insights from a multi-species landscape genetic analysis of alpine ecosystems*" 
This repository provides the code and analytical workflow for a multi-species landscape genetics study of eight high-mountain endemic plant species from Teide and Caldera de Taburiente National Parks, Canary Islands. The study corresponds to the third chapter of Sonia Sarmiento’s PhD thesis and is part of GENCLIMA project, which aims to evaluate functional connectivity among high-mountain and laurel forest species in the Canary Islands. This study corresponds to the third chapter of Sonia Sarmiento’s PhD thesis.

The study aims to: (*i*) characterise environmental niches and habitat suitability, (*ii*) compare fine-scale spatial genetic structure between short- and long-distance seed dispersers, (*iii*) evaluate how topography, wind and climate shape genetic differentiation, and (*iv*) identify landscape connectivity corridors relevant for territorial planning. 

Methodologically, the workflow integrates environmental PCA, species distribution modelling (BIOMOD2), polyploid-appropriate microsatellite analyses, population genetic structure inference (STRUCTURE, TESS3, DAPC), fine-scale spatial genetic structure metrics (Sp statistic), and optimised resistance surface modelling (ResistanceGA) to relate genetic patterns to topo-climatic gradients and to forecast habitat suitability and connectivity.

A workflow diagram (below) summarises the analytical pipeline. Highlighted steps indicate components implemented in this repository; code is organised into folders that correspond to major analytical modules.
<img src="Supp_framework.png" alt="framework" width="1000">



### Repository structure and analytical modules

The repository is organised into modular directories that mirror the main analytical components of the study. Each folder contains the scripts, helper functions, and (where applicable) lightweight documentation required to reproduce that module.

#### Core analytical modules (aligned with manuscript objectives)

- **`polyploid analysis/`**  
  Polyploid-specific processing, analyses, and documentation supporting downstream population genetic inference (e.g., isolocus assignment)

- **`spatial genetic structure/`**  
  Fine-scale spatial genetic structure analyses to quantify spatial patterning in genetic variation

- **`structure/`**  
  Population genetic structure and clustering workflows (STRUCTURE, DAPC, TESS)

- **`SDMs/`**  
  Species distribution modelling workflows using BIOMOD2, including occurrence/predictor preparation, model calibration and evaluation, and export of habitat suitability predictions used for interpretation and downstream connectivity modelling

- **`environmental PCA/`**  
  Environmental ordination pipeline that extracts environmental predictors at individual or population coordinates and transforms them into orthogonal axes (PCA). Outputs are used for visualisation and niche comparison

- **`resistance surface modeling/`**  
  Landscape resistance modelling workflows in ResistanceGA linking genetic differentiation to hypotheses derived from topography, wind, and climate. Includes scripts to build resistance surfaces, optimise parameters, compare candidate models, and export resistance/connectivity products

#### Supporting utilities and data preparation

- **`file preparation/`**  
  Helper scripts to convert raw microsatellite (SSR) into formats commonly used in population genetic analyses
- **`extract wind data/`**  
  Tools to extract, process, and rasterise wind predictors for the study region from publicly available sources


### Citation
When using this repository in academic work, please cite:
*Sarmiento-Cabello, S., Y. Rico, L. Curbelo, P. A. Sosa, and P. Rodríguez-Rodríguez. 2026. “ Do Co-Occurring Species Share Common Drivers of Connectivity? Insights From a Multi-Species Landscape Genetic Analysis of Alpine Ecosystems.” Molecular Ecology 35, no. 22: e70677. https://doi.org/10.1111/mec.70677.*
