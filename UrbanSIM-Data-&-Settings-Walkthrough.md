URBANSIM MODEL FLOWCHARTS(created by Samuel on Aug 3, 2015)

## 1 Data(orca.table)
### 1.1 from "2015_06_01_bayarea_v3.h5" file
#### 1.1.1 Definition
parcels, buildings,households,jobs,zones
#### 1.1.2 Initiation & Population

* [load hd5 file as orca.injectable "store" in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L42-L46)
* [initialize and populate orca.tables(parcels, buildings,households,jobs,zones) from orca.injectable "store" in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L82-L182)
* [Here is a script to export data to h5 file](https://github.com/ual/bayarea_urbansim/blob/master/data_regeneration/export_to_h5.py#L60-L67)

#### 1.1.2 Usage
To be complete

### 1.2 from datasources and variables

#### 1.2.1 Definition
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

#### 1.2.2 Initiation & Population
* [Some orca.tables are initialized in urbansim_defaults datasources.py file from local csv file from bayarea_urbansim data folder](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L114-L123)
* [Some orca.tables are initialized in bayarea_urbansim- datasources.py is used to load local data into orca table.Then variables.py is used to generate new columns
of existent orca tables.](https://github.com/ual/bayarea_urbansim/blob/master/datasources.py#L173-L201)

#### 1.2.3 Usage
To be complete

### 1.3 "Nodes":
nodes is set up as an empty table in urbansim_defaults, and then populated with calculated values when the model steps run.

####1.3.1 Initiation

* [set up as an empty table in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L172-L174)
```python
@orca.table("nodes", cache=True)
def nodes():
    return pd.DataFrame()
```

####1.3.2 Population
* [ populated with calculated values when the model steps run in urbansim_defaults models.py file, here networks.from_yaml(net, "neighborhood_vars.yaml") and networks.from_yaml(net, "price_vars.yaml") are called](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/models.py#L119-L134)
* Adding columns to "nodes" orca table
```python
@orca.step('neighborhood_vars')
def neighborhood_vars(net):
    nodes = networks.from_yaml(net, "neighborhood_vars.yaml")
    nodes = nodes.fillna(0)
    print nodes.describe()
    orca.add_table("nodes", nodes)


@orca.step('price_vars')
def price_vars(net):
    nodes2 = networks.from_yaml(net, "price_vars.yaml")
    nodes2 = nodes2.fillna(0)
    print nodes2.describe()
    nodes = orca.get_table('nodes')
    nodes = nodes.to_frame().join(nodes2)
    orca.add_table("nodes", nodes)
```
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
* columns added by prices_vars.yaml:
```python
Index([u'residential_price', u'residential_rent', u'retail', u'office',
       u'industrial'],
      dtype='object')
```

### 1.3.3 usage
*[Used on arb version of bayarea_urbansim code, used are input for certain functions defined as orca.step in models.py ](https://github.com/ual/bayarea_urbansim/blob/arb/models.py#L106-L137)


## 2 settings:orca.injectable
###2.1 Aggregations
list of strings, a.k.a a list of populated dataframes
#### 2.1.1 Definition
*[Defined in settings.yaml file in bayarea_urbansim, and is loaded by datasources.py in urbansim_defaults](https://github.com/ual/bayarea_urbansim/blob/arb/configs/settings.yaml#L1-L9)

```python
aggregation_tables:
  - nodes
  - logsums


unit_aggregation_tables:
  - buildings
  - nodes
  - logsums
```
### 2.1.2 Initiation
* [load settings.yaml in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L22-L29)
* [aggregation orca.injectable is initiated in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L69-L74)
* [unit_aggregation orca.injectable is initiated in bayarea_urbansim arb version datasources.py file](https://github.com/ual/bayarea_urbansim/blob/arb/datasources.py#L331-L336)
* Here we do not need population ,since aggregation is in essence join_tbls : list of strings, a.k.a a list of populated dataframes to give neighborhood info

### 2.1.3 Usage
* [called in bayarea_urbansim models.py](https://github.com/ual/bayarea_urbansim/blob/arb/models.py#L16-L24)
```python
# creating a residential rental hedonic
@orca.step('rrh_estimate')
def rh_cl_estimate(craigslist, aggregations):
    return utils.hedonic_estimate("rrh.yaml", craigslist, aggregations)
```

```python
utils.hedonic_estimate("rrh_new.yaml", orca.get_table('craigslist'), orca.get_injectable('aggregations'))
```

###2.2 Other settings
#### 2.2.1 definition
* [defined in bayearea_urbansim configs folder settings.yaml file](https://github.com/ual/bayarea_urbansim/blob/arb/configs/settings.yaml#L12-L331)

#### 2.2.2 initiation for urbansim project
* [load settings.yaml in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L22-L29)
*[other settings loaded from settings.yaml in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L54-L66)

#### 2.2.3 usage
???
## 3 orca.table Descriptions
* [Note created by Paul from UrbanSIM website](https://github.com/UDST/urbansim/wiki/UrbanSim-Parcel-Version)

| **Table Name** | **Required** | **Brief Description** | **Columns**|
| ------------- |:-------------:| -----:|------------:|
| buildings |  Y  | Individual buildings on a parcel ||
| households |  Y  | Household data, for socioeconomic and density variables ||
| jobs |  Y  | Employment data, for accessibility and density variables ||
| parcels |  Y  | Parcels, usually based on property ownership, which may contain 0, 1 or more buildings ||
| zones |  Y  | Zones used in the travel model, for accessibility and density variables ||
| residential_units |  |  ||
| zoning_np |  |  ||
| household_controls |  |  ||
| craigslist |  |  ||
| parcels_geography |  |  ||
| development_projects |  |  ||
| costar |  |  ||
| household_extras |  |  ||
| homesales |  |  ||
| zoning_lookup |  |  ||
| employment_controls |  |  ||
| logsums |  |  ||
| zoning_baseline |  |  ||
| nodes |  |  ||



## 4 orca.table relationships diagram
How are the tables linked: by defining a "broadcast". See the bottom of datasources.py for some examples.
```python
# this specifies the relationships between tables
orca.broadcast('parcels_geography', 'buildings', cast_index=True, onto_on='parcel_id')

orca.broadcast('nodes', 'homesales', cast_index=True, onto_on='node_id')
orca.broadcast('nodes', 'costar', cast_index=True, onto_on='node_id')
orca.broadcast('nodes', 'craigslist', cast_index=True, onto_on='node_id')

orca.broadcast('logsums', 'homesales', cast_index=True, onto_on='zone_id')
orca.broadcast('logsums', 'costar', cast_index=True, onto_on='zone_id')
orca.broadcast('logsums', 'craigslist', cast_index=True, onto_on='zone_id')

orca.broadcast('buildings', 'residential_units', cast_index=True, onto_on='building_id')

orca.broadcast('households', 'household_extras', cast_index=True, onto_on='serialno')
```