#### Here are some exercises to get familiar with the different elements of UrbanSim

1. Get the current model running on your machine. Use the UAL/arb branch and make sure Simulation.py runs to completion; should take about 10 min.

2. Make a new branch for yourself (easiest to do this in the Github web interface).

3. Run a simulation with fewer years or model steps, by editing `Simulation.py`.

4. Re-estimate one of the regression models. Take a look at `Rental hedonics estimation.ipynb` for guidance. You will change the specification in a yaml file and run an estimation-only model step to update the fitted coefficients. Then run the simulation again and look for changes in the results of the appropriate step.

5. Add a new model step. You'll need to register it in `models.py` along with creating a new yaml file.

6. Create a new variable, based on existing ones. Register it in `variables.py` and then use it in a model step.

When you get errors, take a look at `Data structure diagnostics.ipynb` and `Model diagnostics.ipynb` for troubleshooting. Remember that everything in UrbanSim is evaluated lazily. If there's a problem with a variable, you won't find out until running a model step that tries to use it. 