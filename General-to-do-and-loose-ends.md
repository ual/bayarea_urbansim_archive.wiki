The `arb` branch adds some model steps to better account for processes of residential displacement, and in order to do this we had to switch from using buildings as the lowest level of land use abstraction to using individual housing units. This introduced changes throughout many of the model steps, and there are still some loose ends associated with this transition.

* We need to confirm that supply/demand adjustment is working properly at the unit level. (This is the step that uses logsums from the HLCM models to adjust housing prices. There's a description of how it works in the draft ARB report.)

* Need to add empirically calibrated parameter values for renter/owner relocation rates. 

* Need to clean up and test the developer model code that splits residential buildings into renter/owner types.

* Need to improve documentation of overall model flow and inputs/outputs. 