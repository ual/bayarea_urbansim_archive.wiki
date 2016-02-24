URBANSIM MODEL FLOWCHARTS(created by Samuel on Aug 3, 2015)

# [1] Data Structure
## 1.1 Data
### 1.1.1 from "2015_06_01_bayarea_v3.h5" file
parcels, buildings,households,jobs,zones


```python
#Putting tables in the HDF5 file
store = pd.HDFStore(h5_path)
store['parcels'] = parcels # http://urbansim.org/Documentation/Parcel/ParcelTable
store['buildings'] = buildings # http://urbansim.org/Documentation/Parcel/BuildingsTable
store['households'] = hh # http://urbansim.org/Documentation/Parcel/HouseholdsTable
store['jobs'] = jobs # http://urbansim.org/Documentation/Parcel/JobsTable
store['zones'] = zones # http://urbansim.org/Documentation/Parcel/ZonesTable
store.close()
```
### 1.1.2 from datasources and variables
datasources.py is used to load local data into orca table.Then variables.py is used to generate new columns
of existent orca tables.Below orca tables are **either created from above 5 tables or created by reading a outside csv file** located in data folder.

```python
@orca.table('zoning_np', cache=True)
def zoning_np(parcels_geography):
    scenario_zoning = pd.read_csv(os.path.join(misc.data_dir(),
                                                 'zoning_mods_np.csv'))
    return pd.merge(parcels_geography.to_frame(),
                    scenario_zoning,
                    on=['jurisdiction', 'pda_id', 'tpp_id', 'exp_id'],
                    how='left')
```

['residential_units',
 'zoning_np',
 'household_controls',
 'craigslist',
 'parcels_geography',
 'development_projects',
 'costar',
 'household_extras',
 'homesales',
 'zoning_lookup',
 'employment_controls',
 'logsums',
 'zoning_baseline',]

### 1.1.3 "Nodes":from orca steps defined by neighborhood_vars.yaml and price_vars.yaml
**Adding columns to "nodes" orca table**
columns added by neighborhood_vars.yaml:
```python
Index([u'sum_residential_units', u'sum_nonresidential_units',
       u'ave_sqft_per_unit', u'ave_lot_size_per_unit', u'population', u'poor',
       u'blacks', u'whites', u'nonwhites', u'hispanics', u'asians', u'renters',
       u'singles', u'two_persons', u'three_plus', u'sfdu', u'ave_hhsize',
       u'jobs', u'jobs3k', u'ave_income', u'pct_nonwhite', u'pct_renters',
       u'pct_hisp', u'pct_three_plus', u'poverty_rate', u'pct_singles',
       u'pct_white', u'pct_black', u'pct_asian', u'pct_two_persons'],
      dtype='object')
```
columns added by prices_vars.yaml:
```python
Index([u'residential_price', u'residential_rent', u'retail', u'office',
       u'industrial'],
      dtype='object')
```
## 1.2 Aggregations
### 1.2.1 Definition
Defined in settings.yaml file in bayarea_urbansim, and is loaded by datasources.py in urbansim_defaults.

```python
aggregation_tables:
  - nodes
  - logsums


unit_aggregation_tables:
  - buildings
  - nodes
  - logsums
```

### 1.2.2 Usage
```python
# creating a residential rental hedonic
@orca.step('rrh_estimate')
def rh_cl_estimate(craigslist, aggregations):
    return utils.hedonic_estimate("rrh.yaml", craigslist, aggregations)
```

```python
utils.hedonic_estimate("rrh_new.yaml", orca.get_table('craigslist'), orca.get_injectable('aggregations'))
```



## 1.3 Table Descriptions
Below is a compilation of all the tables used in the parcel version of UrbanSim. Each table name links to a description of the columns within the table. The tables are listed alphabetically.



| **Table Name** | **Required** | **Brief Description** |
| ------------- |:-------------:| -----:|
| annual_employment_control_totals |  Y  | Control totals containing the aggregate targets for employment by sector |
| annual_household_control_totals |  Y  | Control totals containing the aggregate targets for households by type |
| annual_household_relocation_rates |  Y  | Annual relocation rates for households by category |
| annual_job_relocation_rates |  Y  | Annual relocation rates for jobs by employment sector |
| buildings |  Y  | Individual buildings on a parcel |
| building_sqft_per_job |  Y  | Non-residential sqft used by each job |
| building_types |  Y  | Building types as classified by the user, usually at least 2 residential types and several non-residential types |
| cities |  N  | List of cities within the region, primarily for indicators |
| counties |  N  | List of counties within the region, primarily for indicators |
| demolition_cost_per_sqft |  Y  | Demolition cost per square foot, for redevelopment of existing structures |
| development_constraints |  Y  | Regulatory constraints on development, from comprehensive plans or other sources |
| development_event_history |  N  | Development projects that have been built over a historical period of (for example) 10 years. Not used in Development Proposal Choice Model |
| development_project_proposals |  Y  | Proposals for development projects, either user-specified or simulated |
| development_templates |  Y  | User-provided templates describing different types of development projects |
| development_template_components |  Y  | Descriptions of components of development templates |
| employment_adhoc_sector_groups |  N  | Aggregations of employment sectors into groups such as basic, retail, service |
| employment_adhoc_sector_group_definitions |  N  | Definitions (textual) of ad-hoc sector groups |
| employment_sectors |  Y  | Employment sectors, defined by the user as aggregations of an industrial classification, e.g. NAICS or SIC |
| fazes |  N  | Optional geographic table that provides a zone aggregation, used mainly for indicators |
| generic_land_use_types |  Y  | Broad classifications of land uses |
| home_based_status |  Y  | Indicator table for jobs that are home-based |
| household_characteristics_for_ht |  Y  | Household characteristics used in the Household Transition Model |
| households |  Y  | Household data, for socioeconomic and density variables |
| households_for_estimation |  N  | Households table used in estimation, from a household survey with recent movers, if available |
| jobs |  Y  | Employment data, for accessibility and density variables |
| jobs_for_estimation |  N  | Jobs table used in estimation, from sample of newly locating jobs, if available |
| large_areas |  N  | Optional higher level geography, aggregations of FAZ geography (user-determined), for indicators |
| land_use_types |  Y  | land use types, classification of land use |
| parcels |  Y  | Parcels, usually based on property ownership, which may contain 0, 1 or more buildings |
| persons |  N  | Optional persons table, used for workplace choice model and activity-based travel model integration |
| plan_types |  Y  | Plan types are a composite of development regulations, represented as polygons in a GIS layer |
| race_names |  N  | Optional names for race groups defined in the synthetic population |
| target_vacancies |  Y  | Structural or target vacancies - trigger development when vacancies fall below this |
| travel_data |  Y  | Zone-to-zone skims from the travel model, for accessibility variables |
| velocity_functions |  Y  | Velocity functions describe the schedule for development of development projects spanning multiple years |
| zones |  Y  | Zones used in the travel model, for accessibility and density variables |

# [2] Models

Where do households come from?
- MTC population synthesizer

Where does parcel/building/unit data come from?
- ?

How are households matched to locations?
- allocated randomly to buildings within a block group (confirm)

What models are run?
- code location: Simulation.py
- neighborhood_vars
- rsh_simulate
- households_relocation
- households_transition
- hlcm_simulate
- price_vars
- feasibility
- residential_developer
- note that non-residential and employment models are skipped

Neighborhood variables model
- code location: models.py (urbansim_defaults), neighborhood_vars.yaml
- calculates location characteristics like density, average unit size, income, poverty, employment, etc, using a network accessibility framework
- calculations are done at the node level
- input is from buildings, households, jobs tables
- output goes into nodes table

Residential sales hedonic model
- code location: models.py (urbansim_defaults), rsh.yaml
- hedonic model of home sales (log price per square foot) based on size and neighborhood characteristics

Household relocation model
- code location: models.py (urbansim_defaults), settings.yaml
- simple rate-based model reallocating 5% of households annually
- they lose their building id and are reassigned by the hlcm (?)

Household transition model
- code location: models.py (urbansim_defaults), settings.yaml
- generates new households based on control totals (?)
- does does it take care of aging, household formation, etc as well?

Household location choice model
- code location: models.py (urbansim_defaults), hlcm.yaml
- assigns households to buildings using MNL
- choosers are segmented by income quartile for coefficient estimation
- 100 alternatives are selected at random, and household is assigned based on a utility equation involving log price, residential density, neighborhood income, and autoPeakTotal

Price variables model
- code location: models.py (urbansim_defaults), price_vars.yaml
- calculates additional price-related location characteristics

Feasibility model
- code location: models.py (urbansim_defaults), settings.yaml
- calculates development feasibility

Residential developer model
- code location: models.py (urbansim_defaults), settings.yaml
- adds new residential buildings


### synthicity/bayarea_urbansim add-units branch (as of July, 2015)

Builds a new residential_units table
- code location: datasources.py
- based on the existing buildings table
- adds columns for unit_id, unit_num (within building), unit_residential_price, and deed_restricted
- data on deed restriction is not in place yet
- for ease of implementation, a "unit" is a building object with one unit in it
- households are allocated to units within this table definition

Small changes to household relocation, transition, and location choice models
- code source: models.py
- now uses unit_id rather than building_id

Adds a model for low-income household location choice
- code source: models.py, hlcm_li.yaml
- this runs for households with income < 24,000
- idea is to allow choice of deed restricted units
- for now its specification is identical to the standard model (with different parameter estimates)

Small changes to residential sales hedonic model
- now puts fitted prices into the unit_residential_price column
- because every is done at the per-square-foot level, modeling doesn't change
- median of unit prices is aggregated up as the building price, for instances where that is needed


### ual/bayarea_urbansim arb branch

General concept
- incorporate tenure (and eventually race and income) in to the residential relocation and location choice models
- this branch merges in changes from add-units, rental-hedonics, & relocation-model

Households data
- switch to synthpop?
- to do that, will need to assign households to buildings, either randomly or using more sophisticated criteria

Adds a column for unit tenure
- assign based on tenure of initial household
- for empty units, assign based on ratio in remainder of building
- for empty buildings, assign based on node ratio?

New residential rental hedonic model
- estimated using craigslist data
- adds a column for rental price

Household relocation choice models
- rate-based for arbitrary hierarchy of household characteristics
- main distinction for now is renter vs owner

Adds a tenure choice model
- primarily conditioned on prior tenure
- rate-based for now, try to estimate from data

Household location choice models
- estimated and simulated separately for renters and owners
- renter model uses rental price, owner model uses sale price

Residential developer model (to do)
- separate version of each building using rental hedonic
- maybe need to capitalize rents into profitability; look at commercial model

-> Supply-demand adjustment for rental prices?
-> Tenure transition model for units?
-> Include non-residential models in simulation?