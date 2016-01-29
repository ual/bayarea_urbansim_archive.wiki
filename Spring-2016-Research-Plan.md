# Semester Work plan. 

## Background
Transit-oriented development projects. Urban displacement project: low income households. Unexpected effect of affordable housing policies.  

## Goal
Complete improvements to UrbanSim. 1. Households. 2. Developer behavior.

## 1. HH. (Danqing)

HH relocation (move out) model. Task 1. relocation probability as Binary Logit Model, (move=1, stay=0), with Renters and owners considered separately. Calibrated from: ACS micro-sample, yes/no if moved in the last year, and what rent is paid now (ideally must use longitudinal data, panel household). Sam has some documentation with explanations and model structures.

1.2. Household location choice model. 

### Incorporate a constraint in the choice set for housing units that are affordable by regulation 

(only households below a certain income are allowed to purchase or to rent them).  These units do not allow higher income households to locate there.


### Remove the bias on the price (or rent) parameter by coding the Control Function Method (adapt from previously implemented version in the OPUS code).    Here are a couple of references:

Christian Guevara's dissertation, which contains the control function method in a chapter.
https://www.researchgate.net/publication/260021234_Endogeneity_and_Sampling_of_Alternatives_in_Spatial_Choice_Models

A more recent critical assessment of several methods to address the same problem
https://www.researchgate.net/publication/282909292_Critical_Assessment_of_Five_Methods_to_Correct_for_Endogeneity_in_Discrete-Choice_Models

An alternative to the Control Function method that Christian Guevara just published should also be considered:
https://www.researchgate.net/publication/291790737_Correcting_For_Endogeneity_Due_to_Omitted_Attributes_in_Discrete-Choice_Models_The_Multiple_Indicator_Solution_MIS


### Budget constraints

Improve the way we represent budget constraints in the Household Location Choice Model (HLCM).  

We can not oversimplify - lots of HH have 100% or even higher cost burden in the data. Interaction terms for income/prices have been used in previous HLCM applications, but are not sufficient to keep from over-predicting the number of households choosing locations that are excessively high cost for their income (more than we see in the observed data).  We can work on improving the specification of how we interact household income and housing cost to improve this, and compare the predictions to observed distributions of cost burdens.  If needed, we can add calibration constants for high cost burden categories and calibrate these so that they produce a very high disutility of choosing an excessively expensive housing unit.

### Price - Demand Equilibration

HH is a price taker - no market effect, but there is a price equalization in which we aggregate the location choice probabilities across households for each location (or submarket aggregation of locations) and change the price to reflect excess demand or excess supply at each location (submarket).  The current approach could be improved and made less ad-hoc. We have done prior work on an Availability constraints. No bidding on price now (first come first served), but there is another ad-hoc mechanism somehow included into the equalization. Research needed to account for rents and landlords adjusting prices.



2. Developers. (Max) - we had less time to discuss this, so it's shorter.

Developer model. ‘Messiest' of the models in UrbanSim.

Next Friday: Sam to schedule and give us a code walk through.

Task 1. Affordable housing policy ID table. IDs of policies that apply to the parcel. Inclusionary zoning. RS means. Hedonic regression on rents.

Task 2. 100% subsidized units with a different model. Funds availability in each jurisdiction. Factor in building costs, etc.

Research task: better modeling framework of developers' behaviors needed, cause data are not available to formulate a DCM, etc.