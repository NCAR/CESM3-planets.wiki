# 0.8*PHIS:

Spin-up run 1:

<img width="1400" height="800" alt="0 8PHIS-spinup1" src="https://github.com/user-attachments/assets/463b8f49-a50f-409e-a5f7-0613324d9bd6" />

Spin-up run 2:

<img width="1319" height="765" alt="Screenshot 2026-02-09 at 7 38 28 PM" src="https://github.com/user-attachments/assets/f00c280c-bfe7-45b7-83b0-83302de30545" />


```
bnd_topo = '/glade/p/cesmdata/inputdata/atm/cam/topo/se/ne16np4_mars_nc3000_Laplace0300_20260129.nc'
use_gw_oro        = .false.! default is false - was set to true
effgw_oro         = 1.0D0
use_topo_file           = .true.

use_gw_rdg_beta          = .true.
effgw_rdg_beta           = 0.5      ! Start here, increase if jet grows - default 0.5
rdg_beta_cd_llb          = 1.0      ! Low level blocking

se_sponge_del4_lev            = 4
se_sponge_del4_nu_div_fac = 7.5
se_hypervis_subcycle_sponge = 4
se_statefreq       = 1
se_nu_top                = 1.0E6 ! Strong sponge for upper boundary
se_nsplit         = 6
```