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

