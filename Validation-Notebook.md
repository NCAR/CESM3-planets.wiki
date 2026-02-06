# Validation & Plotting Strategy

To verify the fidelity of CESM3-Planets, we are developing a standard diagnostic Jupyter Notebook.

## Planned Comparison Plots
1.  **Zonal Mean Temperature:**
    * *Plot:* Latitude vs. Pressure cross-section of Temperature.
    * *Target:* Verify the structure of the polar warming and the detached dust layers.
2.  **Zonal Mean Wind:**
    * *Plot:* Latitude vs. Pressure cross-section of U-Wind.
    * *Target:* Verify the magnitude and closure of the Polar Night Jet (should be < 180 m/s with drag enabled).
3.  **Surface Pressure Cycle:**
    * *Plot:* Time series of global mean surface pressure.
    * *Target:* Once the CO2 condensation cycle is active, this should show the characteristic annual "Vikings" pressure curve.
4.  **Tidal Decomposition:**
    * *Plot:* Amplitude of the semi-diurnal tide.
    * *Target:* Mars has massive thermal tides; verifying their amplitude proves the radiative time-stepping is correct.

*(Link to the Jupyter Notebook repository will be added here)*