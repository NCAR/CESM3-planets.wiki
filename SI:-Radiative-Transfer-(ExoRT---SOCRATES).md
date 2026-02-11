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

We have implemented a seamless bridge between the CAM physics buffer and the ExoRT library. The interface logic resides in `src/physics/exo-rt/`.

### Directory Structure & Files
* **`src/physics/exo-rt/radconstants.F90`**: Defines the fundamental physical constants, spectral band indices, and unit conversion factors required to map CESM types to ExoRT types.
* **`src/physics/exo-rt/radiation.F90`**: The primary driver module. It handles the data marshalling between the CAM physics state (pbuf) and the radiative solver.
* **`src/physics/exo-rt/ext/`**: This subdirectory contains the **ExoRT external gitmodule**. The core radiative transfer code and the associated correlated-k data tables reside here, kept separate from the interface to allow for easy upstream updates from the ExoRT repository.

### Interface Logic
The `radiation.F90` module performs the following steps during every radiation timestep:
1.  **State Mapping:** Converts CAM internal units (mks) to ExoRT cgs units and maps the hybrid vertical grid ($P_{mid}$) to the ExoRT column layers.
2.  **Aerosol Optical Properties:** Ingests dust and water ice mixing ratios from prognostic tracers and calls Mie scattering subroutines to generate single scattering albedo ($\omega$) and asymmetry parameters ($g$).
3.  **Driving the Column:** Loops over CESM chunks (threaded via OpenMP) and feeds 1D vertical profiles of $T$, $P$, and $q$ to the solver in `ext/`.
4.  **Heating Rates:** Calculates the heating rate ($\frac{dT}{dt}_{rad}$) from the returned SW/LW fluxes and applies it to the thermodynamic tendency.

---

## 3. Framework Integration (CIME/CAM)

Beyond a simple interface, we have modified the **CESM3/CIME/CAM framework** to treat ExoRT as a "First-Class Citizen." It is not a hardcoded hack; it is a fully integrated configuration option.

* **Build Selectability:** ExoRT can be selected at build time via the `CAM_CONFIG_OPTS` or `configure` command line, exactly like the default Earth schemes (`rrtmg`, `rrtmgp`, `camrt`).
* **Namelist Control:** We updated the CIME build scripts to recognize `rad_scheme = 'exort'`. This triggers the automatic generation of the required namelist parameters and path setups for the Mars k-tables.
* **mod_phys compatibility:** The high-level physics driver (`phys_pkg`) was updated to route calls to `src/physics/exo-rt/radiation.F90` when the ExoRT configuration is active, ensuring cleaner separation from Earth physics logic.

---

## 4. High-Top Modifications (The "Vacuum" Limit)

A major hurdle encountered during integration was the **vertical extent** of our Mars model.

### The Physics Background
Radiative transfer models use **Correlated-K** tables—lookup tables of absorption coefficients as a function of Temperature ($T$) and Pressure ($P$). The standard ExoRT k-tables were generated for pressures down to roughly $10^{-2}$ Pa. However, our WACCM-Mars configuration extends to $10^{-5}$ Pa.

### The Library Fix
When the model queried the k-table for $P = 10^{-4}$ Pa, the interpolation routines originally failed (segmentation faults or negative optical depths). We modified the core `gas_optics` routines in `ext/` to implement a "Clamp and Hold" strategy.

**Logic Change:**
Instead of allowing the interpolation to extrapolate (which causes wild errors in log-space), we enforce a floor on the pressure grid used for lookups.

```fortran
! Pseudo-code of the modification in ExoRT gas_optics
if (P_model < P_grid_min) then
    ! We are in the "Vacuum" regime.
    ! Do not extrapolate. Clamp to the lowest available pressure in the table.
    P_lookup = P_grid_min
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