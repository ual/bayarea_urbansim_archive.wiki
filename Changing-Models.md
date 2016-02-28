Created by Sam [How to get familiar with the code](https://github.com/ual/bayarea_urbansim/wiki/How-to-get-familiar-with-the-code)

## Re-estimate one of the regression models. 
Take a look at Rental hedonics estimation.ipynb for guidance. You will change the specification in a yaml file and run an estimation-only model step to update the fitted coefficients. Then run the simulation again and look for changes in the results of the appropriate step.

## Add a new model step. 
You'll need to register it in models.py along with creating a new yaml file.

## Create a new variable, based on existing ones. Register it in variables.py and then use it in a model step.