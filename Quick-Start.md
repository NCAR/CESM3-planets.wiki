# Quick Start: Running a Mars Simulation

This guide covers how to set up, build, and run the standard **"Mars Desert"** case using the CESM3-Planets repository.

## 1. Prerequisites
Ensure you have checked out the repository and externals:
```bash
git clone https://github.com/NCAR/CESM3-planets.git
cd CESM3-planets
git checkout planets3
bin/git-fleximod update
```
## 2. Create and Configure a Case
The following script creates a Mars case using the FMARSEXORT compset (Atmosphere + Land + Radiation). It automatically applies the necessary XML changes and Namelist modifications for running a spun-up configuration.

Save this as create_mars_run.csh and run it.
```bash
#!/bin/csh -fv
# Case Name: Mars Desert
set CASETITLE=cesm3_mars_desert
set CESMDIR=/path/to/your/CESM3-planets
set CASEDIR=/path/to/your/CaseDirectory
set RES=ne16_ne16
set COMPSET=FMARSEXORT
set COMPILER=intel

# 1. Create Case
$CESMDIR/cime/scripts/create_newcase --compset $COMPSET --res $RES --compiler $COMPILER --case $CASEDIR/$CASETITLE --project your_project_number --run-unsupported

cd $CASEDIR/$CASETITLE

# 2. XML Configuration (Physics & Grid)
./xmlchange STOP_OPTION=ndays,STOP_N=10
./xmlchange --append CLM_BLDNML_OPTS=-ignore_warnings
./xmlchange JOB_WALLCLOCK_TIME="00:30:00"
./xmlchange DOUT_S=FALSE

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
# - Uses default settings for CAM
cat >> user_nl_cam << EOFcam
inithist = 'DAILY'
nhtfrq = -1, -3
mfilt  = 6,8
interpolate_output = .true.,.true.,.false.
interpolate_nlat   = 96,96,96
interpolate_nlon   = 144,144,144
write_nstep0 = .true.
avgflag_pertape(1) = 'I'
avgflag_pertape(2) = 'A'
fincl2 = 'PS','FT','FU','FV','OMEGA','U','V','T','Q','QRS','QRL','PHIS','PSL','HR','CO2','N2'
EOFcam

# 6. Land Namelist (CLM "Mars Desert" Mode)
# - All Earth vegetation, urban, and hydrology features disabled by default
cat >> user_nl_clm << EOFclm
hist_avgflag_pertape(1) = 'I'
hist_nhtfrq = 1
hist_mfilt = 48
hist_ndens = 2
EOFclm


# 7. Build and Submit
./case.build
./case.submit
```