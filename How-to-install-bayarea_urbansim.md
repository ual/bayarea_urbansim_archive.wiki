The installation instructions in `README.md` seem to leave out some steps.  
Here's what I've done to set up `bayarea_urbansim` on a new machine.

* Install the [Anaconda python distribution](https://www.continuum.io/downloads)

* Install [udst/orca](https://github.com/udst/orca/), the orchestration manager for simulations:  
`conda install --channel jiffyclub orca`

* Install [udst/pandana](https://github.com/udst/pandana) for network aggregation:  
`conda install --channel synthicity pandana `

* Clone the [udst/urbansim](https://github.com/udst/urbansim/) repo and run the setup script:  
`python setup.py develop`

* Clone the development repos, or your forks of them:  
[ual/urbansim_defaults](https://github.com/ual/urbansim_defaults)  
[ual/bayarea_urbansim](https://github.com/ual/bayarea_urbansim)

* Add the cloned repos to your Python path

* Add these files into bayarea_urbansim's data directory:  
[2015_06_01_bayarea_v3.h5](https://www.dropbox.com/s/hcfe5fay6zfu9y6/2015_06_01_bayarea_v3.h5?dl=0)  
[2015_06_01_osm_bayarea4326.h5](https://www.dropbox.com/s/a02r8hrq7bcy14m/2015_06_01_osm_bayarea4326.h5?dl=0)  
[2015_08_13_zoning_parcels.csv](https://www.dropbox.com/s/f6pojfv9yj6t9ap/2015_08_13_zoning_parcels.csv?dl=0)  
[2015_08_13_parcels_geography.csv](https://www.dropbox.com/s/lpnhpbpu57whm7w/2015_08_13_parcels_geography.csv?dl=0)  
(Contact Sam Maurer if those links break)

* Switch to the `arb` branch of `bayarea_urbansim` and `urbansim_defaults`

* Try running `Simulation.py` from `bayarea_urbansim`. It it doesn't crash, then everything is set up correctly
