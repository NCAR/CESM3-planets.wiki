# Project Tasking and Status: CAM-Mars (CESM3-Planets)

**Project Goal:** To co-develop an open-source 3-D coupled chemistry Global Circulation Model (GCM) of the upper atmosphere of Mars, including metal chemistry, by augmenting the CESM2 (WACCM) configuration.  
**Outcome:** We have successfully established a proof-of-concept Mars GCM within the CESM3 framework. The model ("CESM3-Planets") is now capable of stable, multi-year integrations using realistic Martian topography, orbital parameters, and a coupled radiative-surface system.

## Project Task Status

| Task # | Description | Status | Implementation Notes |
| :--- | :--- | :--- | :--- |
| **0** | Coordinate model development with NASA project partners. Ensure timely distribution of model prototypes. Document model configuration & support of its use. | 🟡 **In Progress** | GitHub Wiki established; Quick Start guide published. |
| **1** | Configure spectral element dynamical core with dry atmosphere on LMD-Mars vertical grid. Specify Mars surface pressure, gravity, rotation rate, orbital geometry. Relax temperature field to zonal mean Mars T. "Spin up" dynamics. | ✅ **Complete** | `ne16` grid, Mars orbital parameters, 32-level vertical grid, stable spin-up achieved. |
| **2** | Build CESM-CAM2.0 interface to SOCRATES radiative transfer. Configure SOCRATES for Martian atmosphere. Prescribe radiatively active gases and dust distributions. | ✅ **Complete** | ExoRT coupled. CO2 and Dust optical properties active. Fluxes verified against benchmarks. |
| **3** | Configure MOZART chemical solver for Martian chemistry (neutral and ionized). Compute photolysis/photoionization rates. Prescribe boundary conditions. | 🟡 **In Progress** | Configuring solver for neutral/ionized Mars chemistry. |
| **4** | Add constituent transport using CSLAM. Add vertical diffusion of constituents. | ✅ **Complete** | Advection of 95% CO2 / 5% N2 tracers verified in SE dycore. |
| **5** | Couple radiatively active prognostic constituents to SOCRATES RT. Add non-LTE cooling rate calculation. | 🟠 **Partial** | Prognostic CO2/Dust coupled. **Pending:** Non-LTE cooling & CO2 condensation cycle. |
| **6** | Configure 'simple' land component for a Mars-like surface. Couple to atmosphere component. | ✅ **Complete** | "Mars Desert" CLM configuration active. Earth vegetation/hydrology disabled. |
| **7** | Add an orographic gravity wave parameterization. | ✅ **Complete** | `gw_oro` and Ridge Drag active. Tuned to brake the super-rotating jet. |
| **8** | Augment MOZART chemical scheme with Mars metal chemistry. Add a meteoritic input function. | 🟡 **In Progress** | Developing Meteor Input Function (MIF) and Mg/Fe chemistry. |
| **9** | Add variability of the solar forcing. | 📅 **Planned** | Implementation of variable solar forcing scheduled. |
| **10** | Mars model visualization tools and validation. | 🟡 **In Progress** | Jupyter Validation Notebook created; comparing against Viking and standard GCM benchmarks. |

## Project Milestones

1.  **Release a "dynamics-only" version of WACCM-Mars**
    * **Status:** ✅ **Complete** (v0.1 Proof of Concept released)
2.  **Release version with coupled major constituent chemistry**
    * **Status:** 📅 **Upcoming**
3.  **Release version with Martian metal chemistry**
    * **Status:** 📅 **Future Goal**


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
* **Objective:** Couple Radiation parameterization: ExoRT fully coupled and producing realistic heating rates.  TheSOCRATES RT library is available as an external and can be added as another radiation parameterization with the completion of the SOCRATES-CAM radiation interface.
* **Outcome:** Achieved. The `exo_radiation_mod` is fully active. It correctly handles the spectral bands for CO2 and H20.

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