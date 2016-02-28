Created by Sam [How to get familiar with the code](https://github.com/ual/bayarea_urbansim/wiki/How-to-get-familiar-with-the-code)

## [1]Add a new model step using current orca.tables and orca.injectives 
You'll need to register it in models.py along with creating a new yaml file.
 
[Reference](https://github.com/ual/bayarea_urbansim/blob/arb/arb_notebooks/Rental%20hedonics%20estimation.ipynb)

## [2]Create a new variable, based on existing ones. Register it in variables.py and then use it in a model step.
Here comes an example of putting residual of linear regression into the "hlcm_owner_estimate" and "hlcm_renter_estimate" models.