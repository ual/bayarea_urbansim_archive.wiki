URBANSIM MODEL FLOWCHARTS(created by Samuel on Aug 3, 2015)

## 1 Data(orca.table)
### 1.1 from "2015_06_01_bayarea_v3.h5" file

#### 1.1.1 Initiation & Population
parcels, buildings,households,jobs,zones

* [called in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L42-L46)
```python
@orca.injectable('store', cache=True)
def hdfstore(settings):
    return pd.HDFStore(
        os.path.join(misc.data_dir(), settings["store"]),
        mode='r')
```
* Here is a script to export data to h5 file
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
### 1.2 from datasources and variables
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
* [aggregation_table is initiated in urbansim_defaults datasources.py file](https://github.com/ual/urbansim_defaults/blob/master/urbansim_defaults/datasources.py#L69-L74)
* [where is unit_aggregation table initiated???]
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