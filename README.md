# Supporting Data and Materials for
**"Exploring Evolutionary Trajectories of Drug Resistance" (Hu et al., PNAS, 2025)**

## Overview
This repository contains representative datasets, input files, and notebooks 
associated with the PNAS publication *Exploring Evolutionary Trajectories of Drug Resistance*.

All experimental and reference data sources are described in the main text and Supporting Information (SI).  
The files provided here serve as examples for reproducing major analyses and figures.

---

## Contents

### `data/`
- `HIVP_MSA_example.fasta`: Example subset (≈10k sequences) of the HIV protease alignment used for MaxEnt model fitting.
- `HCVP_MSA_example.fasta`: Example subset of the HCV protease alignment.
- `HIVP_Kcat_final.xlsx`: Experimental kcat values collected from prior kinetic studies.
- `HCVP_DeltaG_final.xlsx`: Energy differences and kinetic data for HCV variants.
- `HIVP_foldn_final.xlsx`: Summary of folding stability and E_MaxEnt results.

### `notebooks/`
Jupyter notebooks used to generate figures shown in the SI, labeled as `example_Fig(S)*.ipynb`.

### `scripts/`
- `parameter_example.txt`: Example parameter file for MaxEnt model runs.
- `input_example.txt`: Template input file used by the MEME Fortran code.

---

## Data Availability Statement
All study data are included in the article, its Supporting Information, or in this repository.  
Raw simulation outputs and complete input files are available from the authors upon reasonable request.

## Dependencies

Software dependencies are listed in the original MEME repository  ([https://github.com/Wenjun-Xie/MEME](https://github.com/Wenjun-Xie/MEME)).  
Preparing the Intel HPC Toolkit environment is recommended for compiling  Fortran-based MEME code across different systems.  
Some notebook scripts may require users to adjust file paths accordingly.

---

## Reference
The MaxEnt parameterization code (MEME) is available at  
[https://github.com/Wenjun-Xie/MEME](https://github.com/Wenjun-Xie/MEME)