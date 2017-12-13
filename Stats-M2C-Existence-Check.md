# M2C Existence Check Stats

***

## (Template) Run started 20xx-xx-xx

(Description of what is diff since last run and what is NOT included but is in progress)

* deployed xxxx branch (at commit-sha)
* storage roots xx through xx (xxx moabs in total)
* prov logging disabled/enabled
* started xxx, 20xx-xx-xxTxx:xx:xxZ (or local time), finished xxx 20xx-xx-xxTxx:xx:xxZ (for a total run time of xx days)
* stage/prod VM (5 GB RAM, 5 CPUs)

### Performance Data

(Example):

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 2 | 2017-11-18T08:36:14Z | 2017-11-19T01:48:55Z | 17:12:40 | 132,718 | 5.2 | 242 |

##### to get this data
from rails console:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

(see shared/log/profiler_flat_check_existence_for_dir[timestamp]-flat.txt)

### Version Matched vs. Version Updated vs. Catalog entry Created

xxx invalid Moabs out of xxx total;  approx xx% of moabs invalid.  

(Example:)

| Storage root | total number of moabs | invalid |   ok   | % invalid |
|:------------:| ---------------------:|--------:|-------:|----------:|
| 2 | 132,718 | 1 | 132,717 | 0.0 |


##### Queries
from rails console:
```ruby
# to get valid and invalid moab counts by endpoint
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Status Info 

xxx invalid Moabs out of xxx total;  approx xx% of moabs invalid.  

(Example:)

| Storage root | total number of moabs | invalid |   ok   | % invalid |
|:------------:| ---------------------:|--------:|-------:|----------:|
| 2 | 132,718 | 1 | 132,717 | 0.0 |

##### Queries
from rails console:
```ruby
# to get valid and invalid moab counts by endpoint
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

## (End Template)

***
***

## (Template) Run started 2017-12-12

First try of M2C existence_check code!

* deployed Branch 284-check-exist-in-poh_rebased (at f9571e4)
* storage roots 14, then 11 (xxx moabs in total)
* prov logging disabled/enabled
* disk 14 started Tues 2017-12-13T00:42:12Z, finished Tues 2017-12-13T01:12:51Z (total run time of ~30 min)
* stage VM (5 GB RAM, 5 CPUs)

### Performance Data

(Example):

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 14 | 2017-12-13T00:42:12Z | 2017-12-13T01:12:49Z | 30:37 | 30,978 | 1.0 | 546 |

##### to get this data
from rails console:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

(see shared/log/profiler_flat_check_existence_for_dir[timestamp]-flat.txt)

***
***