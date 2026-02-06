# Quick Start: Running a Mars Simulation

This guide covers how to set up, build, and run the standard **"Mars Desert"** case using the CESM3-Planets repository.

## 1. Prerequisites
Ensure you have checked out the repository and externals:
```bash
git clone https://github.com/NCAR/CESM3-Planets.git
cd CESM3-Planets
git checkout planets3-gwdiff
bin/git-fleximod update
```
## 2. Create and Configure a Case
The following script creates a Mars case using the FMARSEXORT compset (Atmosphere + Land + Radiation). It automatically applies the necessary XML changes and Namelist modifications for running a spun-up configuration.

Save this as create_mars_run.csh and run it.
```bash
#!/bin/csh -fv
# Case Name: Mars Desert
set CASETITLE=cesm3_mars_desert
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
./xmlchange --append CAM_CONFIG_OPTS='-nlev 32' 
./xmlchange --append CLM_BLDNML_OPTS=-ignore_warnings
./xmlchange CLM_FORCE_COLDSTART=on

# 3. Case Setup
./case.setup

# 4. Orbital Parameters (Mars)
cat >> user_nl_cpl << EOF
orb_mode   = 'fixed_parameters'
orb_obliq  = 25.19
orb_eccen  = 0.0934
orb_mvelp  = 251.0
EOF

# 5. Atmosphere Namelist (CAM)
# - Enables Orographic Drag to brake the jet
# - Uses "safe" timesteps to prevent vertical grid crossing
cat >> user_nl_cam << EOF
ncdata    = '/path/to/mars_initial_condition.nc'
bnd_topo = '/path/to/inputdata/atm/cam/topo/se/ne16np4_mars_nc3000_Laplace0300_20260129.nc'
use_gw_oro        = .true.
effgw_oro         = 1.0D0
use_topo_file           = .true.
se_nsplit         = 8
use_gw_rdg_beta          = .true.
effgw_rdg_beta           = 1.0      ! Start here, increase if jet grows
rdg_beta_cd_llb          = 1.0      ! Low level blocking
se_sponge_del4_lev            = 8
se_sponge_del4_nu_div_fac = 7.5
se_hypervis_subcycle_sponge = 4
se_statefreq       = 1
se_nu_top                = 0.50E+07 ! Strong sponge for upper boundary
do_exo_rt_spectral              = .false.
inithist = 'DAILY'
nhtfrq = -24
interpolate_output = .false.,.false.,.false.
interpolate_nlat   = 96,96,96
interpolate_nlon   = 144,144,144
mfilt = 10
write_nstep0 = .true.
avgflag_pertape(1) = 'I'
se_nsplit       = 32       ! Small timestep (~56s) for stability
se_nu_top       = 0.50E+07 ! Strong sponge for upper boundary
EOF

# 6. Land Namelist (CLM "Mars Desert" Mode)
# - Disables all Earth vegetation, urban, and hydrology features
cat >> user_nl_clm << EOF
fsurdat = "/path/to/inputdata/lnd/clm2/surfdata_esmf/ctsm5.4.0/surfdata_ne16np4_mars_desert.c250204.nc"

! Disable interpolation since we are cold-starting
use_init_interp = .false.

! --- Disable Earth-Centric Physics ---
! Turn off dynamic vegetation and photosynthesis
use_luna        = .false.  ! Leaf Utilization of Nitrogen
use_hydrstress  = .false.  ! Plant hydraulic stress
use_bedrock     = .true.   ! Keep true (Mars has regolith depth)

! Turn off Urban models
urban_hac       = 'OFF'    ! No AC/Heating
urban_traffic   = .false.

! Turn off Hydrology features irrelevant for desert
irrigate        = .false.
use_excess_ice  = .true.   ! Keep TRUE. Allows ground ice to form/persist.

! --- Tuning ---
! Reduce roughness length (z0) to bare soil defaults
! (Optional, helps stability in high winds)
z0param_method = 'ZengWang2007'
dust_emis_method= 'Zender_2003'
calc_human_stress_indices='NONE'

! --- Turn off Earth-specific Hydrology/Glaciology ---
use_excess_ice          = .false.   ! Disables reading Earth 'exice_init' file [cite: 1083]
use_excess_ice_streams  = .false.   ! Stop the stream reading [cite: 1099]

! --- Turn off Earth Human Systems ---
!create_crop_landunit    = .false.   ! No agriculture on Mars [cite: 1076]
use_crop                = .false.   ! Ensure crop model is off [cite: 1083]
urban_hac               = 'OFF'     ! Disable urban air conditioning/heating [cite: 1093]
urban_traffic           = .false.   ! No traffic flux [cite: 1093]
collapse_urban          = .true.    ! Collapse urban patches to avoid reading urban data

! --- Disable Earth Data Streams ---
! Setting these to empty strings prevents the model from trying to open Earth files
cropcals_rx = .false.
cropcals_rx_adapt = .false.
! --- Disable Plant/Canopy Physics ---
! Even if PFTs=0, these flags consume compute or memory
use_clm5_fpi            = .false.   ! Turn off foliage interception [cite: 1089]
use_biomass_heat_storage = .false.  ! No biomass to store heat [cite: 1092]
modifyphoto_and_lmr_forcrop = .false. !  [cite: 1098]

! --- Disable Earth Aerosols on Snow ---
! SNICAR expects Earth dust/black carbon.
!snicar_use_aerosol      = .false.   ! Disable aerosol deposition on snow/ice [cite: 1082]
do_sno_oc               = .false.   ! No organic carbon in snow [cite: 1077]
snicar_snobc_intmix     = .false.   ! No black carbon mixing [cite: 1081]
EOFclm

# 7. Build and Submit
./case.build
./case.submit
```