With topography is takes a while for the model to spin-up. ```se_nsplit``` was increased to 200 for a couple of days run as well as ```se_sponge_del4_lev=30```; and then reduced to 6:

```
se_sponge_del4_lev            = 4 !30 for spin-up
se_sponge_del4_nu_div_fac = 7.5
se_hypervis_subcycle_sponge = 4
se_statefreq       = 144
se_nu_top                = 1.0E5 ! Strong sponge for upper boundary
se_nsplit         = 6!200 or less for spin-up
``` 

Here is link to topography software with details on how to generate the Mars topography:

https://github.com/NCAR/Topo/wiki/Notes-on-Mars-topography

Here is a plot of max/min winds during the spin-up:

<img width="1319" height="771" alt="Screenshot 2026-02-14 at 12 24 01 PM" src="https://github.com/user-attachments/assets/403e6366-2398-47ed-9858-0f2db742e7ae" />
