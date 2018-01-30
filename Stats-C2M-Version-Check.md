### Run started 2018-01-25 on STAGE

First try(?) of C2M Version Check
* deployed `master` at `40ad2ed78871b16c5a016b1d74ddce898b472e2e`
* disk11 started on `Mon 2018-01-29T15:59:33.210930` ended on `Mon 2018-01-29T16:10:25.937689` (total run time of ~10 min - 9,122 moabs)
* prov logging disabled

### Status Info from Catalog

| Storage root | total number of moabs | ok status |  |
|:------------:| ---------------------:|--------:|-------:|
|11 |  9,122 |  9,122 |  |

##### from rails console
```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Information from Log
Counts for Storage Root 11:
9,122 total moabs; total log lines
- Version Matched: 9,122 objects (9,132 log lines)

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
|11 | 2018-01-29T15:59:33.210930 |  2018-01-29T16:10:25.937689 | 10:52 |  9,122 | 2.1| 313 |

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```