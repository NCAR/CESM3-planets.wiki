## The Role of Metal Chemistry in Martian Atmospheric Modeling

Including meteoritic metal chemistry (specifically **Mg**, **Fe**, and **Na**) is essential for transforming a standard planetary model into a high-fidelity **WACCM-Mars** implementation. While these species exist in trace amounts, they drive critical physical and chemical processes in the upper atmosphere.

---

### 1. Understanding the Upper Atmosphere (Ionosphere/Mesosphere)

Meteoritic metals are the primary constituents of the Martian "metal layers" typically found between **70–90 km**. Modeling these species allows for:

* **Ionospheric Validation:** Metal ions (, ) are long-lived and serve as excellent tracers for atmospheric dynamics and ionospheric layers.
* **Chemical Benchmarking:** Comparing modeled metal layers against satellite observations (e.g., from MAVEN) provides a direct test of the model's transport and chemical solver accuracy.

### 2. Nucleation Sites for CO2 Ice Clouds

One of the most significant reasons to include metal chemistry is its link to the Martian climate.

* **Meteoric Smoke Particles (MSPs):** As metal vapors polymerize, they form "smoke" particles.
* **Cloud Seeding:** These particles are believed to act as the primary **nucleation nuclei** for high-altitude CO2 ice clouds. Without modeling the metal-to-smoke transition, the model cannot physically represent how these clouds form in the thin Martian mesosphere.

### 3. Long-term Surface and Soil Evolution

Metal chemistry provides a bridge between atmospheric science and geology.

* **Deposition Flux:** Metals delivered by meteors eventually deposit onto the surface.
* **Soil Composition:** Tracking this deposition through the land model (**CLM**) allows researchers to estimate the accumulation of meteoritic material in Martian soil over eons, providing insights into the planet's long-term geochemical history.

### 4. Strategic Implementation Path

To ensure model stability, the implementation follows a tiered approach:

* **Initial Phase:** Focus on **Magnesium (Mg)** due to its simple chemistry and reliable reaction rate data.
* **Expansion:** Once Mg layers are stabilized at the predicted **80 km** altitude, the more complex **Iron (Fe)** and **Sodium (Na)** chemistry can be integrated to complete the meteoritic input profile.

---

**Next Step:** Since you are currently on the [[Create new page](https://github.com/NCAR/CESM3-planets/wiki)](https://github.com/NCAR/CESM3-planets/wiki) screen, would you like me to help you integrate this executive summary into the [[Metal Chemistry Roadmap](https://github.com/NCAR/CESM3-planets/wiki)](https://github.com/NCAR/CESM3-planets/wiki) you are currently drafting?
---

# SI: Metal Chemistry Implementation

Adding meteoritic metal chemistry (Mg, Fe, Na) to the **WACCM/CAM** components of **CESM3-planets** (using the **MOZART** solver) is a standard extension for upper-atmosphere research. In this implementation, we are essentially building a custom version of WACCM-Mars specifically designed to resolve metal layers.

---

## 1. Augmenting the Chemical Mechanism (`chem_mech.in`)

The MOZART chemical solver reads a text-based mechanism file (located in `pp_waccm_mars_.../chem_mech.in`). To implement metal chemistry, you must append the metal families and their corresponding reactions directly to this file.

### Required Additions:

* **Solution Species:** Define the metal family. For Magnesium, this typically includes: `Mg`, `Mg+`, `MgO`, `MgO+`, `MgOH`, `MgOH+`, and `MgO2+`.
* **Reaction Rates:** Provide the Arrhenius coefficients optimized for Martian temperatures, which can reach significantly lower values than standard Earth profiles.
* **Ionization:** Because these processes occur in the ionosphere and mesosphere, you must include photo-ionization reactions. If Mars-specific cross-sections are unavailable, use a proxy scaled to the solar zenith angle.

> **Example Reaction:**
> `Mg + O3 -> MgO + O2`

---

## 2. The Meteoritic Input Function (MIF)

The MIF acts as the "source term" for the chemistry. Unlike Earth, where a static Gaussian distribution centered at 90 km is often used, the Martian ablation profile is highly dependent on the dynamic atmospheric density curve.

### Implementation Options:

* **Approach A (Simple/Static):** Create a vertical Gaussian profile centered at the Martian ablation altitude (approx. 70–90 km). Note that this is slightly lower pressure-wise than Earth due to differing entry velocities.
* **Approach B (Physics-Based):** Implement a subroutine (in `mo_meteors.F90` or a new module `mo_mars_ablation.F90`) that calculates ablation rates based on the incoming meteoroid mass flux (~2–3 tons/day global total) and the current model density `rho(i,k)`.

### Code Entry Point:

Look at `mo_ext_forcing.F90` or `mo_src_species.F90`. You will need to add a call there to inject the metals into the constituent array `q(i,k,m)` at every timestep.

---

## 3. The "Sink" (Meteoric Smoke)

If only gas-phase chemistry is added, metals will accumulate infinitely, eventually crashing the solver. You must define a physical sink where metals polymerize into **Meteoric Smoke Particles (MSP)** (e.g.,  equivalents).

* **Simplest Fix:** Create a "dummy" species called `MSP` and write a termination reaction: `MgO + ... -> MSP`.
* **Advanced Fix:** Couple this to an aerosol model (**CARMA** or **MAM**). This allows the treatment of MSPs as nucleation nuclei for **CO2 ice clouds**, a critical area of contemporary Martian atmospheric research.

---

## 4. Land Model Integration (CLM vs. CAM)

While the chemistry calculations occur entirely within the atmospheric component (**CAM**), long-term simulations of soil composition changes require coupling with the land model (**CLM/CTSM**).

To track the deposition of these metals onto the Martian surface over eons, you must modify **CLM** to accept a downward deposition flux of `MSP` (smoke) from the atmosphere.

---

## Implementation Recommendation

1. **Start with Magnesium (Mg):** It possesses the simplest chemistry and the most reliable reaction rate data available in literature.
2. **Validation:** Ensure a stable Mg layer forms around **80 km**.
3. **Expansion:** Once Mg is stable, proceed with adding **Iron (Fe)** and **Sodium (Na)**.

---

### Next Steps

Once you have appended the species to your mechanism file, would you like me to help you draft the **Source Module** logic for the physics-based ablation calculation?