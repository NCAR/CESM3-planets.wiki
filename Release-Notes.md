# CESM3-Planets Release Notes

## Version 0.1 (Proof of Concept)
* **Base:** CESM 2.2 / 3.0 alpha
* **Dycore:** Spectral Element (SE)
* **New Features:**
    * Mars orbital parameters (`user_nl_cpl`).
    * "Mars Desert" CLM configuration.
    * ExoRT/SOCRATES Radiation Interface.
    * Ridge Drag debug diagnostics for high-altitude topography.
* **Known Issues:**
    * CO2 condensation is not yet modifying atmospheric mass (pressure is constant).
    * Diffuse solar flux is zero in the absence of dust loading (Aerosol module placeholder).