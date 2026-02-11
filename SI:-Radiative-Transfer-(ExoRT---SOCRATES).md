# 2. Radiative Transfer (ExoRT / SOCRATES)

This page details the implementation of the **ExoRT** radiative transfer scheme into CESM3-Planets for the Mars configuration, the specific modifications required to handle the Martian upper atmosphere ("High Top" mode), and the roadmap for future spectral integration using SOCRATES.

---

## 1. The Challenge: Why Replace RRTMG?

The standard CESM radiative transfer model, **RRTMG** (Rapid Radiative Transfer Model for GCMs), is highly optimized for Earth's atmosphere. It relies on "k-distributions" (lookup tables for gas absorption) that are tuned for:
1.  **Earth Species:** Primarily $H_2O$, $CO_2$, $O_3$, $N_2O$, $CH_4$.
2.  **Earth Pressures:** $1013$ hPa down to $\sim 0.01$ hPa.
3.  **Earth Broadening:** Line shapes dominated by air-broadening ($N_2/O_2$ background).

**The Mars Problem:**
* **Composition:** Mars is 95% $CO_2$. This changes the spectral line broadening significantly (self-broadening of $CO_2$ is different from air-broadening).
* **Pressure Regime:** The Mars model extends from a surface of $\sim 600$ Pa (6 hPa) up to $10^{-5}$ Pa. This is effectively "vacuum" physics compared to standard Earth models.
* **Optical Thickness:** The massive $CO_2$ path length requires specific spectral bands that RRTMG does not resolve with sufficient granularity.

To solve this, we integrated **ExoRT**, a flexible radiative transfer library developed by Eric Wolf, capable of handling diverse planetary atmospheres.

---

## 2. The ExoRT-CAM Interface

We implemented a new "bridge" module in the CESM Physics package (`phys_pkg`) to translate the atmospheric state into a format ExoRT understands.

### Interface Logic
The interface, located in `src/physics/cam/exort_interface.F90`, performs the following steps during every radiation timestep:

1.  **State Mapping:**
    * Converts CAM internal units (mks) to ExoRT cgs units (required by the legacy Fortran backend of ExoRT).
    * Maps the hybrid vertical grid ($P_{mid}$) to the ExoRT column layers.
2.  **Aerosol Optical Properties:**
    * Ingests the dust and water ice mixing ratios from the prognostic tracers.
    * Calls the Mie scattering subroutines to generate single scattering albedo ($\omega$) and asymmetry parameters ($g$) specific to Martian dust particle sizes.
3.  **Driving the Column:**
    * ExoRT is a column model. We loop over the CESM chunk columns (using OpenMP threading) and feed 1D vertical profiles of $T$, $P$, and $q$ (specific humidity equivalent) to the solver.
4.  **Heating Rates:**
    * The shortwave (SW) and longwave (LW) fluxes returned by ExoRT are differentiated to calculate the heating rate ($\frac{dT}{dt}_{rad}$) applied to the thermodynamic tendency.

---

## 3. High-Top Modifications (The "Vacuum" Limit)

A major hurdle encountered during integration was the **vertical extent** of our Mars model.

### The Physics Background
Radiative transfer models use **Correlated-K** tables. These are pre-calculated lookup tables of absorption coefficients as a function of Temperature ($T$) and Pressure ($P$).
* **Pressure Broadening (Lorentz):** At high pressures (surface), spectral lines are fat and wide.
* **Doppler Broadening:** At low pressures (upper atmosphere), spectral lines are thin and sharp.

**The Failure Mode:** The standard ExoRT k-tables were generated for pressures down to roughly $10^{-2}$ Pa. However, our WACCM-Mars configuration extends to $10^{-5}$ Pa. When the model queried the k-table for $P = 10^{-4}$ Pa, the interpolation routines failed, leading to segmentation faults or negative optical depths.

### The Library Fix
We modified the core `gas_optics` routines in the ExoRT library (pulled into CESM as an external component) to implement a "Clamp and Hold" strategy.

**Logic Change:**
Instead of allowing the interpolation to extrapolate (which causes wild errors in log-space), we enforce a floor on the pressure grid used for lookups.

```fortran
! Pseudo-code of the modification in ExoRT gas_optics
if (P_model < P_grid_min) then
    ! We are in the "Vacuum" regime.
    ! Do not extrapolate. Clamp to the lowest available pressure in the table.
    P_lookup = P_grid_min
    
    ! PHYSICS JUSTIFICATION:
    ! At these extremely low pressures (Mesosphere/Thermosphere), 
    ! the mass path is so small that the optical depth (tau) is nearly zero anyway.
    ! Errors from using the "wrong" pressure broadening are negligible compared
    ! to the numerical instability of extrapolation.
else
    P_lookup = P_model
endif
```
This ensures that above the mesopause, the model sees a constant "low pressure" absorption profile. While this ignores non-LTE effects (see SOCRATES section below), it provides a stable radiative solution that allows the dynamical core to function without crashing.

---

## 4. Future Work: The ExoRT Refactor

We are currently collaborating with Eric Wolf (ExoRT creator) on a major refactor of the library to better support the CESM3-Planets architecture.

### Current Issues
* **Hardcoded Limits:** Spectral bands and k-table limits are currently hardcoded in `parameter` statements, requiring recompilation to change planetary configurations.
* **Memory Footprint:** The static allocation of large lookup tables limits the number of MPI tasks we can run on some clusters.

### Refactor Plan
* **Dynamic Allocation:** Move all table arrays to allocatable structures initialized at runtime.
* **Flexible Spectral Grid:** Allow the spectral bands to be defined via a NetCDF input file (similar to `RRTMG_SW/LW`) rather than compiled in.
* **Interface Modernization:** Update the call signature to accept standard Fortran `iso_c_binding` types, making it easier to couple with the C++ components of CESM3 if needed.

---

## 5. Non-LTE and SOCRATES

While ExoRT handles the Local Thermodynamic Equilibrium (LTE) regime well, the Martian upper atmosphere (above ~80 km) is dominated by **Non-LTE** effects. In this region, $CO_2$ molecules emit radiation based on collisions rather than the local temperature, effectively "cooling" the thermosphere much more efficiently than LTE laws predict.

### SOCRATES Integration
To address this, we have included the **SOCRATES** (Suite of Community RAdiative Transfer codes based on Edwards and Slingo) library in the source tree.

* **Status:** The library is compiled and linked.
* **Development:** We are currently writing a "Non-LTE Bridge" that will hand off the calculation from ExoRT to SOCRATES in the upper model levels.
* **Goal:** SOCRATES will use the **Correlated-K with CAlculated Populations (CKCAP)** method to solve the breakdown of Boltzmann distribution in the Martian thermosphere.

> **Note to Users:** Until the SOCRATES interface is live, the upper atmosphere temperatures in this configuration may be warmer than MAVEN observations due to the lack of Non-LTE $CO_2$ cooling.