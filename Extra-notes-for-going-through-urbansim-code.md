###  [1] How table are linked(by Samuel)
How are the tables linked: by defining a "broadcast". See the bottom of datasources.py for some examples.
```python
orca.broadcast('nodes', 'craigslist', cast_index=True, onto_on='node_id')
```
That tells orca that the node_id column of the craigslist table matches the primary index of the nodes table, which lets you automatically do database-style operations to merge data from two two tables. 

There's some code right above showing how the broadcast can be used:
```python
misc.reindex(household_extras.hisp, households.serialno).fillna(0)
```

What that does (i think) is take a column from the household_extras table and merge it onto the households table using a broadcast relationship. 