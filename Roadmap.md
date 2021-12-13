# Measure

## What does
Provides collected data from different data sources and then expose it to Prometheus (but destination can be another).

## Basic flow
1. Bootstrapping
   1. Load all data collectors
   2. Init every data collector
   3. Pull data from data collector
   4. Fill data registry
2. Run loop
   1. Go over loaded data collectors
   2. Pull data from data collector
   3. Update registry with data


## Roles
1. App
   1. bootstraps process (init data collectors, init data reporters)
   2. serves event loop (pull data collectors, update data registry)
2. Data collector (init data querying, performs data querying)
3. Data reporter (accepts registry to deliver for reporting)
