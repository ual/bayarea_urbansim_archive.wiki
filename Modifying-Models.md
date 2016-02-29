Created by Sam [How to get familiar with the code](https://github.com/ual/bayarea_urbansim/wiki/How-to-get-familiar-with-the-code)

### 1.Regression Models
You'll need to register it in models.py along with creating a new yaml file.
 
[Reference](https://github.com/ual/bayarea_urbansim/blob/arb/arb_notebooks/Rental%20hedonics%20estimation.ipynb)

### 2.MNL Models

[Reference](https://github.com/ual/bayarea_urbansim/blob/arb/arb_notebooks/HLCM%20estimation.ipynb)

Note: Browse the folder to check out how models changed from hlcm->hlcm_li(separate model for low income households)->hlcm_owner + hlcm_renter(separate households between owner and renter, plus use income_quartile to segment households into 4 groups, and have a separate parameter estimation for each group)

*[Ipython Notebook with explanation of input data](https://github.com/ual/bayarea_urbansim/blob/DanqingZ-patch-1/danqing_notebooks/Updated.HLCM.estimation.ipynb)

*[SegmentedMNLDiscreteChoiceModel from urbansim.models](https://github.com/UDST/urbansim/blob/master/urbansim/models/dcm.py#L1216-L1835)