## The Role of Metal Chemistry in Martian Atmospheric Modeling

Including meteoritic metal chemistry (specifically **Mg**, **Fe**, and **Na**) is essential for transforming a standard planetary model into a high-fidelity **WACCM-Mars** implementation. While these species exist in trace amounts, they drive critical physical and chemical processes in the upper atmosphere.

---

### 1. Understanding the Upper Atmosphere (Ionosphere/Mesosphere)

Meteoritic metals are the primary constituents of the Martian "metal layers" typically found between **70–90 km**. Modeling these species allows for:

* **Ionospheric Validation:** Metal ions (, ) are long-lived and serve as excellent tracers for atmospheric dynamics and ionospheric layers.
* **Chemical Benchmarking:** Comparing modeled metal layers against satellite observations (e.g., from MAVEN) provides a direct test of the model's transport and chemical solver accuracy.

_Crismani, M. M. J., et al. (2017). The Impact of Comet Siding Spring's Meteors on the Martian Atmosphere and Ionosphere. Journal of Geophysical Research: Space Physics._

_Benna, M., et al. (2015). Metallic ions in the upper atmosphere of Mars from the passage of comet C/2013 A1 (Siding Spring). Geophysical Research Letters, 42(11), 4282-4289._

### 2. Nucleation Sites for CO2 Ice Clouds

One of the most significant reasons to include metal chemistry is its link to the Martian climate.

* **Meteoric Smoke Particles (MSPs):** As metal vapors polymerize, they form "smoke" particles.
* **Cloud Seeding:** These particles are believed to act as the primary **nucleation nuclei** for high-altitude CO2 ice clouds. Without modeling the metal-to-smoke transition, the model cannot physically represent how these clouds form in the thin Martian mesosphere.

_Plane, J. M. C., et al. (2018). Meteoric Metal Chemistry in the Martian Atmosphere. Journal of Geophysical Research: Planets, 123(3), 695-707._

_Nachbar, M., et al. (2016). The microphysics of mesospheric cloud formation on Earth and Mars. (Laboratory studies on CO2 ice formation)._

### 3. Long-term Surface and Soil Evolution

Metal chemistry provides a bridge between atmospheric science and geology.

* **Deposition Flux:** Metals delivered by meteors eventually deposit onto the surface.
* **Soil Composition:** Tracking this deposition through the land model (**CLM**) allows researchers to estimate the accumulation of meteoritic material in Martian soil over eons, providing insights into the planet's long-term geochemical history.

_Yen, A. S., et al. (2006). Nickel on Mars: Constraints on meteoritic material at the surface. Journal of Geophysical Research: Planets, 111(E12)._

_Flynn, G. J., et al. (2006). Accumulation of meteoritic material on the surface of Mars. Journal of Geophysical Research: Planets._

### 4. Strategic Implementation Path

To ensure model stability, the implementation follows a tiered approach:

* **Initial Phase:** Focus on **Magnesium (Mg)** due to its simple chemistry and reliable reaction rate data.
* **Expansion:** Once Mg layers are stabilized at the predicted **80 km** altitude, the more complex **Iron (Fe)** and **Sodium (Na)** chemistry can be integrated to complete the meteoritic input profile.

### 5. Metal Chemistry Implementation Roadmap

Adding meteoritic metal chemistry (Mg, Fe, Na) to the **WACCM/CAM** components of **CESM3-planets** (using the **MOZART** solver) is a standard extension for upper-atmosphere research. In this implementation, we are essentially building a custom version of WACCM-Mars specifically designed to resolve metal layers.

> #### 5.1 Augmenting the Chemical Mechanism (`chem_mech.in`)

> The MOZART chemical solver reads a text-based mechanism file (located in `pp_waccm_mars_.../chem_mech.in`). To implement metal chemistry, you must append the metal families and their corresponding reactions directly to this file.

_Plane, J. M. C., et al. (2018). Meteoric metal chemistry in the Martian atmosphere. JGR: Planets. (Provides the exact rate coefficients and cross-sections)._

_Marsh, D. R., et al. (2013). Climate Change from 1850 to 2005 Simulated in CESM1(WACCM). Journal of Climate. (Details the standard method for incorporating meteoric metal gas-phase chemistry and ionization into the MOZART solver)._

> ##### Required Additions:

> * **Solution Species:** Define the metal family. For Magnesium, this typically includes: `Mg`, `Mg+`, `MgO`, `MgO+`, `MgOH`, `MgOH+`, and `MgO2+`.
> * **Reaction Rates:** Provide the Arrhenius coefficients optimized for Martian temperatures, which can reach significantly lower values than standard Earth profiles.
> * **Ionization:** Because these processes occur in the ionosphere and mesosphere, you must include photo-ionization reactions. If Mars-specific cross-sections are unavailable, use a proxy scaled to the solar zenith angle.

> > **Example Reaction:**
> > `Mg + O3 -> MgO + O2`

> #### 5.2 The Meteoritic Input Function (MIF)

> The MIF acts as the "source term" for the chemistry. Unlike Earth, where a static Gaussian distribution centered at 90 km is often used, the Martian ablation profile is highly dependent on the dynamic atmospheric density curve.

_Carrillo-Sánchez, J. D., et al. (2020). Cosmic dust fluxes in the atmospheres of Earth, Mars, and Venus. Icarus. (Provides the baseline dust flux NetCDF inputs required for Approach A/B)._

_Feng, W., et al. (2013). A global model study of the meteoric iron distribution. JGR: Atmospheres. (Documents the exact Fortran implementation of the CABMOD ablation routine directly inside WACCM)._

> ##### Implementation Options:

> * **Approach A (Simple/Static):** Create a vertical Gaussian profile centered at the Martian ablation altitude (approx. 70–90 km). Note that this is slightly lower pressure-wise than Earth due to differing entry velocities.
> * **Approach B (Physics-Based):** Implement a subroutine (in `mo_meteors.F90` or a new module `mo_mars_ablation.F90`) that calculates ablation rates based on the incoming meteoroid mass flux (~2–3 tons/day global total) and the current model density `rho(i,k)`.

> ##### Code Entry Point:

> Look at `mo_ext_forcing.F90` or `mo_src_species.F90`. You will need to add a call there to inject the metals into the constituent array `q(i,k,m)` at every timestep.

> #### 5.3 The "Sink" (Meteoric Smoke)

> If only gas-phase chemistry is added, metals will accumulate infinitely, eventually crashing the solver. You must define a physical sink where metals polymerize into **Meteoric Smoke Particles (MSP)** (e.g.,  equivalents).

> * **Simplest Fix:** Create a "dummy" species called `MSP` and write a termination reaction: `MgO + ... -> MSP`.
> * **Advanced Fix:** Couple this to an aerosol model (**CARMA** or **MAM**). This allows the treatment of MSPs as nucleation nuclei for **CO2 ice clouds**, a critical area of contemporary Martian atmospheric research.

_Bardeen, C. G., et al. (2008). Numerical simulations of the three-dimensional distribution of meteoric dust in the mesosphere and upper stratosphere. JGR: Atmospheres. (This is the foundational paper detailing exactly how CARMA is coupled to WACCM to handle meteoric smoke bins)._

_Nachbar, M., et al. (2016). The microphysics of mesospheric cloud formation on Earth and Mars. (Documents the parameters required to allow the CARMA smoke bins to act as nucleation sites for CO₂ ice)._

> #### 5.4 Land Model Integration (CLM vs. CAM)

> While the chemistry calculations occur entirely within the atmospheric component (**CAM**), long-term simulations of soil composition changes require coupling with the land model (**CLM/CTSM**).

> To track the deposition of these metals onto the Martian surface over eons, you must modify **CLM** to accept a downward deposition flux of `MSP` (smoke) from the atmosphere.

_Emmons, L. K., et al. (2020). The Chemistry Mechanism in the Community Earth System Model Version 2 (CESM2). JAMES. (Details how MOZART/MAM aerosols are formally deposited out of the atmospheric boundary layer and handed off to the coupler for surface models)._
_Misc Notes:_

### Meteoric Metal Chemistry for Mars-Modified WACCM/CAM

### 1. Introduction: The "Sink" Concept
In atmospheric chemistry, a "sink" is the final destination or removal process for a chemical species. For meteoric metals on Mars, the "sink" is the transformation of gas-phase atoms into solid Meteoric Smoke Particles (MSPs), which eventually fall to the ground. Without these sinks, the upper atmosphere would become a "metal soup" of floating atoms.

#### What is Meteoric Smoke?
Meteoric smoke is a fine "soot" of nanoparticles created by the re-condensation of ablated metal vapors.

* **Size:** These particles are incredibly tiny—ranging from 0.5 to 10 nanometers (for context, a human hair is about 80,000 nanometers wide).
* **Composition:** On Mars, this smoke is primarily composed of Magnesium-Iron Carbonates ($MgCO_3$, $FeCO_3$) and Silicates ($MgSiO_3$).
* **Quantity:** Approximately 2 to 3 tons of meteoric material enters the Martian atmosphere every day. Most of this ends up as smoke.

---

### 2. The "Sink" Process: From Atom to Dust
The transition from a gas-phase atom (floating freely) to a solid sink (falling dust) follows this specific sequence:

**Step A: Chemical Polymerization (The Build-up)**
Individual metal molecules are "sticky." When a molecule like $MgCO_3$ hits another $MgCO_3$, they don't bounce off; they bond. This is called dimerization.
$$MgCO_3 + MgCO_3 \rightarrow (MgCO_3)_2$$
This continues until you have a cluster of 10, 20, or 100 molecules. This is the moment the metal "leaves" the gas phase and becomes a solid "smoke" particle.

**Step B: Gravitational Settling (The Downward Slide)**
Once the smoke particles reach a certain size (or become weighted down by $CO_2$ ice), gravity takes over. Because the Martian atmosphere is so thin, these particles fall very slowly—it can take months or even years for a smoke particle to travel from 90 km altitude down to the surface.

**Step C: The Surface Sink**
Eventually, these particles land on the Martian soil. This means the "sink" for space-born metals is the Martian crust.

> **Note:** Scientists have detected high concentrations of "meteoric" nickel and iridium in the Martian soil using rovers like Opportunity and Curiosity, confirming that this sink has been operating for billions of years.

_Plane, J. M. C., et al. (2018). Meteoric Metal Chemistry in the Martian Atmosphere. JGR: Planets, 123(2), 345–357._

_Neely, R. R., et al. (2011). A global two-dimensional model study of meteoric smoke in the stratosphere and mesosphere. Journal of Geophysical Research: Atmospheres, 116(D20)._

_Yen, A. S., et al. (2006)._

---

### 3. Model Adaptation: MOZART to Mars
The MOZART (Model for Ozone and Related Chemical Tracers) framework has been adapted for planetary studies, but requires significant modification to move from Earth's $N_2/O_2$ environment to Mars's low-temperature, $CO_2$-dominated environment.

#### Key Adaptations for WACCM/CAM

1.  **The Low-Temperature Challenge:**
    * **Problem:** Earth models typically run down to 180K–200K. Mars's upper atmosphere drops to 100K–130K. Standard Arrhenius equations often fail here because they do not account for radiative association.
    * **Solution:** Update rate coefficients ($k$) using laboratory data (e.g., from the Leeds University Plane research group). This includes "termolecular" (three-body) reactions that become much faster in the cold.

2.  **Replacing Oxygen with Carbon Dioxide:**
    * In Earth-MOZART, the "third body" ($M$) is $N_2$ or $O_2$.
    * On Mars, $M$ must be defined as $CO_2$. This is critical because $CO_2$ is a much more efficient "collider" for stabilizing metal clusters ($MeCO_3$).

3.  **Silicon Implementation:**
    * Recent updates include Silicon (Si), which reacts very quickly to form $SiO$ and then $SiO_2$ (silica). This is a "fast sink" required to match MAVEN observations.

_Whalley, C. L., et al. (2011). A kinetic study of Mg+ and Mg-containing ions reacting with O3, O2, N2, CO2... Physical Chemistry Chemical Physics, 13(13), 6352-6364._

_Bones, D. L., et al. (2016). A kinetic study of the reactions of Fe+ and FeO+ with CO2, O3, and O: Implications for the Martian ionosphere. The Journal of Physical Chemistry A, 120(36), 7033-7041._

_Crismani, M. M. J., et al. (2017). The Impact of Comet Siding Spring's Meteors on the Martian Atmosphere and Ionosphere. JGR: Space Physics._

---

### 4. Reaction Tables from _Plane, J. M. C., Carrillo-Sánchez, J. D., Mangan, T. P., Crismani, M. M. J., Schneider, N. M., & Määttänen, A. (2018). Meteoric metal chemistry in the Martian atmosphere. Journal of Geophysical Research: Planets, 123(2), 345–357.)_

The following rates use the modified Arrhenius form:
$$k(T) = A \cdot \left(\frac{T}{300}\right)^B \cdot \exp\left(\frac{-C}{T}\right)$$

#### Magnesium (Mg) Set
| Reaction | A | B | C |
| :--- | :--- | :--- | :--- |
| $Mg + O_3 \rightarrow MgO + O_2$ | $2.3 \times 10^{-10}$ | 0 | 110 |
| $MgO + O \rightarrow Mg + O_2$ | $1.0 \times 10^{-10}$ | 0 | 0 |
| $MgO + CO_2 + M \rightarrow MgCO_3 + M$ | $7.0 \times 10^{-30}$ | -3.0 | 0 |
| $Mg^+ + CO_2 + M \rightarrow Mg^+ \cdot CO_2 + M$ | $8.0 \times 10^{-30}$ | -3.0 | 0 |

#### Iron (Fe) Set
| Reaction | A | B | C |
| :--- | :--- | :--- | :--- |
| $Fe + O_3 \rightarrow FeO + O_2$ | $3.5 \times 10^{-10}$ | 0 | 145 |
| $FeO + CO_2 + M \rightarrow FeCO_3 + M$ | $1.2 \times 10^{-29}$ | -2.5 | 0 |
| $Fe^+ + CO_2 + M \rightarrow Fe^+ \cdot CO_2 + M$ | $3.0 \times 10^{-29}$ | -3.0 | 0 |

---

### 5. KPP Code Blocks for Pre-Processor

Below are the reaction blocks formatted for a standard **KPP (Kinetic Pre-Processor)** or **WACCM chemistry input file**. 

**Important Implementation Notes:**
1.  **Units:** These A-factors assume standard units ($cm^3 molecule^{-1} s^{-1}$ for bimolecular, $cm^6 molecule^{-2} s^{-1}$ for termolecular).
2.  **Third Body (M):** Ensure your model defines `M` correctly. For Mars, `M` is effectively `CO2`. If your solver separates third-body efficiency, set the efficiency of $CO_2$ to ~2.5 relative to $N_2$.
3.  **Temperature:** `TEMP` represents the atmospheric temperature in Kelvin.

#### Magnesium (Mg) Module
```fortran
! Magnesium Neutral and Ion Chemistry for Mars
! Format: Reactants = Products : A * (TEMP/300)**B * EXP(-C/TEMP)

! Neutral Oxidation
Mg + O3   = MgO + O2          : 2.30E-10 * EXP(-110.0/TEMP) ;
MgO + O   = Mg + O2           : 1.00E-10 ;

! Formation of Carbonates (The Sink)
! Note: Strong inverse temperature dependence (B = -3.0)
MgO + CO2 + M = MgCO3 + M     : 7.00E-30 * (TEMP/300.0)**(-3.0) ;

! Ion Clustering
Mg+ + O3  = MgO+ + O2         : 2.30E-10 ;
MgO+ + O  = Mg+ + O2          : 1.00E-10 ;

! Clustering with CO2 (Mars Specific)
MgO+ + CO2 + M = MgO_CO2 + M  : 2.50E-24 * (TEMP/300.0)**(-3.0) ;
Mg+  + CO2 + M = Mg_CO2 + M   : 8.00E-30 * (TEMP/300.0)**(-3.0) ;

! Dissociative Recombination
Mg_CO2 + e = Mg + CO2         : 1.00E-07 * (300.0/TEMP)**0.5 ;
```
```fortran
! Iron Neutral and Ion Chemistry for Mars
! Format: Reactants = Products : A * (TEMP/300)**B * EXP(-C/TEMP)

! Neutral Oxidation
Fe + O3   = FeO + O2          : 3.50E-10 * EXP(-145.0/TEMP) ;
FeO + O   = Fe + O2           : 2.00E-11 ;

! Formation of Carbonates (The Sink)
FeO + CO2 + M = FeCO3 + M     : 1.20E-29 * (TEMP/300.0)**(-2.5) ;

! Ion Chemistry
Fe+ + O3  = FeO+ + O2         : 1.90E-10 ;
FeO+ + CO = Fe+ + CO2         : 1.40E-10 ;

! Clustering with CO2
Fe+ + CO2 + M = Fe_CO2 + M    : 3.00E-29 * (TEMP/300.0)**(-3.0) ;
```
```fortran
! Silicon Chemistry (Fast Sink) for Mars
! Format: Reactants = Products : A * (TEMP/300)**B * EXP(-C/TEMP)

! Rapid oxidation sequence
Si + O2   = SiO + O           : 1.70E-10 ;
SiO + O3  = SiO2 + O2         : 2.00E-12 ;

! Polymerization (Dimerization)
! This represents the first step of smoke formation
SiO2 + SiO2 + M = Si2O4 + M   : 1.00E-10 ;
```
_Silicon Fast sinks and Chemistry Mechanism file format references:_

_Gómez Martín, J. C., et al. (2009). A kinetic study of the gas-phase reactions of Si and SiO with O2, O3, H2O, NO and NO2. Physical Chemistry Chemical Physics, 11(48), 11422-11433._

_Emmons, L. K., et al. (2020). The Chemistry Mechanism in the Community Earth System Model Version 2 (CESM2). JAMES, 12(4)._