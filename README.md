# CO2_Hydration

This repository contains the data supporting the paper "Reaction-Compatible Solvent Preorganization Tracks Nonmonotonic CO2 Hydration Barriers across Confined Water States".

## Contents

- `MLP-model`: The machine-learning potentials (MLPs) used in this study and their DeePMD-kit training inputs.
  - `Bulk`: Bulk FT model (`.pth`) and bulk DT model (`.pb`).
  - `Nanoconfinement`: Confined FT model (`.pth`) and confined DT model (`.pb`).
  - The DT models (`.pb`) were used for all production simulations.
- `Scripts`: Input files for the calculations in the manuscript.
  - `DFT`: CP2K single-point inputs for the bulk system, the confined system, and the small confined system used for training.
  - `MD`: LAMMPS inputs for unbiased MD.
  - `Metadynamics`: LAMMPS and PLUMED inputs and HILLS files for well-tempered metadynamics initiated from CO2 and H2CO3.
  - `Umbrella`: LAMMPS and PLUMED inputs for umbrella sampling along CV1 and CV3. Each `plumed.dat` corresponds to one window, and other windows are obtained by changing `AT`.
- `Plot-data`: Data used to generate the figures in the manuscript (Figures 1 to 5).
- `Training-Data`: The MLP training data are available on Zenodo (DOI: [10.5281/zenodo.24812198](https://doi.org/10.5281/zenodo.24812198)). To retrain the models, replace `/your_path/DATA/` in the JSON files with the local path of the training data.

