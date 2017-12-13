# M2C Existence Check Stats

***

## (Template) Run started 20xx-xx-xx on prod/stage

(Description of what is diff since last run)

* deployed xxxx branch (at commit-sha)
* storage roots xx through xx (xxx moabs in total)
* started xxx, 20xx-xx-xxTxx:xx:xxZ (or local time), finished xxx 20xx-xx-xxTxx:xx:xxZ (for a total run time of xx days)
* prov logging disabled/enabled
* stage/prod VM (5 GB RAM, 5 CPUs)

### Performance Data

(Example):

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 2 | 2017-11-18T08:36:14Z | 2017-11-19T01:48:55Z | 17:12:40 | 132,718 | 5.2 | 242 |

##### to get this data
from rails console:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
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

## Run started 2017-12-12 on STAGE

First try of M2C existence_check code!

* deployed Branch 284-check-exist-in-poh_rebased (at f9571e4)
* storage roots 14 (30,978 moabs), then 11 (xxx moabs in total)
* disk 14 started Tues 2017-12-13T00:42:12Z, finished Tues 2017-12-13T01:12:51Z (total run time of ~30 min)
* prov logging disabled

### Performance Data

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

##### Storage Root 14

```
Measure Mode: wall_time
Thread ID: 11178020
Fiber ID: 29386340
Total: 1837.223122
Sort by: self_time

 %self      total      self      wait     child     calls  name
 30.47    559.830   559.830     0.000     0.000   326297   Dir#each

 10.30    189.266   189.235     0.000     0.031   357275   <Class::Dir>#open

  6.93    127.309   127.309     0.000     0.000   177637   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.44     79.940    63.170     0.000    16.770    30978   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.85     33.955    33.955     0.000     0.000     7577   IO#eof?
      called from:
          <Class::Nokogiri::XML::Document>#empty_doc? (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/nokogiri-1.8.1/lib/nokogiri/xml/document.rb:271)

  1.03     18.889    18.889     0.000     0.000  1022888   <Module::FileTest>#directory?

  1.02     32.376    18.791     0.000    13.585  3874504   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)
```

***
***