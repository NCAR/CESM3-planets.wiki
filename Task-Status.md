# Task Status for A High-Top GCM for Mars

**NASA ISFM EIMM Project**
**Reporting Period:** [020626]

## Executive Summary
We have successfully established a proof-of-concept Mars GCM within the CESM3 framework. The model ("CESM3-Planets") is now capable of stable, multi-year integrations using realistic Martian topography, orbital parameters, and a coupled radiative-surface system.

## Task Completion Report

### **Task 1 & 2: Dynamics & Grid**
* **Objective:** Configure SE dycore for Mars.
* **Outcome:** Achieved. The model runs on a `ne16` cubed-sphere grid. A new 32-level vertical coordinate file was generated to resolve the scale height of the Martian atmosphere.
* **Verification:** Analytic "Held-Suarez" tests confirm conservation of mass and angular momentum.

### **Task 5: Radiative Coupling**
* **Objective:** Couple Radiation parameterization: ExoRT fully coupled and SOCRATES RT is compiling into a library and has a preliminary interface.
* **Outcome:** Achieved. The `exo_radiation_mod` is fully active. It correctly handles the spectral bands for CO2 and Dust. We successfully debugged negative flux issues at the surface interface.

### **Task 6: Land Component**
* **Objective:** Configure 'simple' land component.
* **Outcome:** Achieved. We successfully stripped CLM5 of Earth-centric dependencies. The model now initializes from a `mars_desert.nc` surface dataset and stably exchanges energy with the atmosphere.

### **Task 7: Gravity Wave Parameterization**
* **Objective:** Add orographic GWD.
* **Outcome:** Achieved. The interaction between the mean flow and Martian topography was causing instability. We tuned the `gw_oro` and Ridge Drag schemes to act as a "brake," stabilizing the polar jet and allowing for safe topographic equilibration.

## Upcoming Work (Tasks 3, 8)
* **Metal Chemistry:** We are preparing to augment the MOZART solver with Mg/Fe chemistry.
* **Meteoric Input:** A source function for meteoric ablation will be added to `mo_src_species.F90`.
* **CO2 Cycle:** We will implement a dry-mass adjustment routine to account for the condensation of 30% of the atmosphere onto the polar caps during winter.