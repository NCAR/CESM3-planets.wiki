**This work was funded by NASA (award number. 80NSSC22K0696; 2022-0032) and NSF NCAR.**


# Welcome to CESM3-Planets

**CESM3-Planets** is an advanced adaptation of the Community Earth System Model (CESM3) designed to simulate the atmospheric and surface environments of terrestrial exoplanets, with an initial focus on **Mars**.

This project builds upon the legacy of CESM-Planets but fully integrates with the modern CESM3 framework, utilizing the NUOPC driver, the Spectral Element dynamical core (SE), and the Community Land Model (CTSM/CLM5).

## Current Capability: The "Mars Desert" Configuration
The current stable release provides a "proof of concept" Mars General Circulation Model (GCM) featuring:
* **Dynamical Core:** Spectral Element (SE) dycore running on a cubed-sphere grid (`ne16` ~1.8° resolution), adapted for Martian radius, gravity, and rotation rate.
* **Vertical Grid:** A custom 32-level vertical coordinate system hybridizing pressure and terrain-following coordinates, designed to resolve the deep Martian boundary layer and extend to the mesosphere (~80-100 km).
* **Physics:**
    * **Radiation:** ExoRT coupled via a custom CAM interface, calculating heating rates from CO2, Dust, and Water Vapor.
    * **Gravity Wave Drag:** A Mars-tuned orographic gravity wave drag scheme ("The Brake") to stabilize the 200+ m/s polar night jet.
    * **Surface:** A "sterilized" configuration of CTSM (CLM5) representing a barren Martian regolith, handling surface energy balance and thermal inertia without Earth-centric vegetation or hydrology.

## Project Roadmap & Status

| Task ID | Description | Status | Notes |
| :--- | :--- | :--- | :--- |
| **1** | **Dynamics Configuration** | ✅ Complete | `ne16` grid, Mars orbital parameters, 32-level vertical grid. |
| **2** | **Radiative Transfer** | ✅ Complete | ExoRT coupled. Heating rates verified. |
| **3** | **Surface Model** | ✅ Complete | "Mars Desert" CLM configuration active. Earth processes disabled. |
| **4** | **Gravity Wave Drag** | ✅ Complete | Orographic drag tuned to prevent jet runaway. Ridge scheme active for high peaks (Olympus Mons). |
| **5** | **Constituent Advection** | ✅ Complete | 95% CO2 / N2 tracers advected. Mass conservation verified. |
| **6** | **CO2 Condensation** | 🚧 In Progress | Dry mass adjustment for CO2 cycle (Polar Caps) pending. |
| **7** | **Chemistry (MOZART)** | 📅 Planned | Adding Mg/Fe metal chemistry for ionospheric layers. |
| **8** | **Meteoric Input** | 📅 Planned | Developing Meteor Input Function (MIF) source term. |
