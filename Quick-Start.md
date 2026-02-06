# Quick Start: Running a Mars Simulation

This guide covers how to set up, build, and run the standard **"Mars Desert"** case using the CESM3-Planets repository.

## 1. Prerequisites
Ensure you have checked out the repository and externals:
```bash
git clone [https://github.com/NCAR/CESM3-Planets.git](https://github.com/NCAR/CESM3-Planets.git)
cd CESM3-Planets
./manage_externals/checkout_externals
```
## 2. Create and Configure a Case
The following script creates a Mars case using the FMARSEXORT compset (Atmosphere + Land + Radiation). It automatically applies the necessary XML changes and Namelist modifications for the "safe" spin-up configuration.

The "Safe Spin-Up" Script
Save this as create_mars_run.csh and run it.
```bash
#!/bin/csh -fv
# Case Name: Mars Desert Spin-Up (0.6 PHIS Topography)
set CASETITLE=cesm3_mars_desert.spinup
set CESMDIR=/path/to/your/CESM3-Planets
set CASEDIR=/glade/scratch/$USER/cases
set RES=ne16_ne16
set COMPSET=FMARSEXORT
set COMPILER=intel

# 1. Create Case
$CESMDIR/cime/scripts/create_newcase --compset $COMPSET --res $RES --compiler $COMPILER --case $CASEDIR/$CASETITLE --run-unsupported

cd $CASEDIR/$CASETITLE

# 2. XML Configuration (Physics & Grid)
./xmlchange RUN_TYPE=startup
./xmlchange STOP_OPTION=ndays,STOP_N=10
./xmlchange CAM_CONFIG_OPTS='-nlev 32 -phys cam6 -chem none -nadv=2' 
./xmlchange CLM_FORCE_COLDSTART=on

# 3. Orbital Parameters (Mars)
cat >> user_nl_cpl << EOF
orb_mode   = 'fixed_parameters'
orb_obliq  = 25.19
orb_eccen  = 0.0934
orb_mvelp  = 251.0
EOF

# 4. Atmosphere Namelist (CAM)
# - Enables Orographic Drag to brake the jet
# - Uses "safe" timesteps to prevent vertical grid crossing
cat >> user_nl_cam << EOF
ncdata    = '/path/to/mars_initial_condition.nc'
bnd_topo  = '/path/to/ne16np4_mars_topo.nc'
use_gw_oro      = .true.
effgw_oro       = 1.0D0
se_nsplit       = 32       ! Small timestep (~56s) for stability
se_nu_top       = 0.50E+07 ! Strong sponge for upper boundary
do_exo_rt_spectral = .false.
EOF

# 5. Land Namelist (CLM "Mars Desert" Mode)
# - Disables all Earth vegetation, urban, and hydrology features
cat >> user_nl_clm << EOF
fsurdat = "/path/to/surfdata_ne16np4_mars_desert.nc"
use_init_interp = .false.
use_bedrock     = .true.
! --- Disable Earth Physics ---
use_crop        = .false.
urban_hac       = 'OFF'
use_excess_ice  = .false.
do_sno_oc       = .false.
snicar_use_aerosol = .false.
EOF

# 6. Build and Submit
./case.setup
./case.build
./case.submit
```