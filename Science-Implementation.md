
### **Science_Implementation.md**

# Science Implementation: From Earth to Mars

This page documents the specific scientific and engineering modifications made to convert CESM3 into a Mars GCM.

## 1. Dynamical Core Stability (The "Jet Brake")
**Problem:** The Martian atmosphere is thin and features a super-rotating polar night jet that can exceed 300 m/s. In the absence of drag, this jet creates hydraulic jumps over large topography (like Olympus Mons), causing the vertical grid to collapse (negative layer thickness).
**Solution:**
* **Orographic Gravity Wave Drag (GWD):** We enabled and tuned the `gw_oro` scheme. By setting `effgw_rdg_beta = 1.0` (or higher during spin-up), the topography exerts a mechanical drag on the flow, decelerating the jet to a stable ~150-200 m/s.
* **Ridge Drag:** For extreme topography (>8km), we utilize the Ridge Drag scheme. Debug logs confirm that this scheme identifies features like Tharsis and applies zonal stress of $\sim0.04$ Pa, providing critical momentum dumping in the mesosphere.
* **Timestepping:** We increased the dynamics sub-stepping (`se_nsplit=32`) to reduce the vertical remap interval to ~56 seconds, ensuring the grid can respond to rapid compression over mountains.

## 2. Metal Chemistry Roadmap
[**Implementation and Key Modifications**](https://github.com/NCAR/CESM3-planets/wiki/SI:-Metal%E2%80%90Chemistry%E2%80%90Roadmap)

## 3. Radiative Transfer (ExoRT / SOCRATES)
**Implementation:** We replaced the standard RRTMG radiation with ExoRT.
**Key Modifications:**
* **Solar Spectrum:** The model now loads a Mars-specific solar spectrum.
* **Flux Clamping:** Due to the thin atmosphere, the two-stream solver occasionally produces numerical noise (e.g., $-10^{-12}$ W/m² diffuse flux). We implemented a "clamp" in `radiation.F90` to enforce `max(0.0, flux)` before passing data to the land model, preventing crashes.
* **Cloud Units:** Fixed a unit conversion error where cloud water path was being multiplied by 10,000 (kg->g error).

## 4. The "Mars Desert" Surface (CLM5)
**Challenge:** CLM5 is designed for Earth, expecting plants, cities, and rivers.
**Solution:** We created a "sterilized" namelist configuration that turns CLM into a bare-soil physics engine:
* `use_crop = .false.`: Disables agriculture.
* `urban_hac = 'OFF'`: Disables urban heat island physics.
* `use_excess_ice = .false.`: Prevents the model from looking for Earth's glacial data.
* **Result:** The land model now correctly processes solar input and returns surface temperature (`TS`) and albedo based solely on the regolith properties defined in our custom `surfdata` file.
