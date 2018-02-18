# M2C Existence Check Stats

There is now a NEW and IMPROVED place to enter stats.  Currently an Excel spreadsheet on Naomi's laptop, but soon to be avail to all ...

Timings via rails console:

```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.last_version_audit)', 'max(preserved_copies.last_version_audit)', '(max(preserved_copies.last_version_audit)-min(preserved_copies.last_version_audit))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

Status info via rails console:

```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```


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

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

(see shared/log/profiler_flat_check_existence_for_dir[timestamp]-flat.txt)

### Information from Log

Counts for:
- Version Matched 
- Incoming Version > Catalog 
- Catalog entry Created

grep logs for:
- ERROR
- "matches"
- -v "matches" (for NOT matches)
- "updated"
- "db object does not exist" for creating db objects (will change)

### Status Info from Catalog

(Example:)

| Storage root | total number of moabs | ok status | expected_vers_not_found_on_storage status |
|:------------:| ---------------------:|--------:|-------:|
| 14 | 30,978 | 30,466 | 512 |


##### from rails console
```ruby
# to get valid and invalid moab counts by endpoint
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

## (End Template)
***
***
## Run started 2018-01-23 on PROD
First try of M2C existence_check on prod
* deployed branch v0.2.1 (at febbed9d)
* prov logging enabled

### Status Info from Catalog

| Storage root | total number of moabs | ok status |  |
|:------------:| ---------------------:|--------:|-------:|
| 2 | 132,718 | 132,717 |  |
| 3 | 116,884 | 116,884 |  |
| 4 | 129,243 | 129,243 |  |
| 5 | 153,504 | 153,504 |  |
| 6 |  88,692 | 88,692 |  |
| 7 | 108,799 | 108,799 |  |
| 8 |  64,019 | 64,019 |  |
| 9 |  39,532 | 39,532 |  |
|10 | 53,407 | 53,407 |  |
|11 |  9,122 |  9,122 |  |
|13 | 83,955 | 83,955 |  | 
|14 | 43,881 | 43,881 |  |
##### from rails console
```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```
### Information from Log
Counts for Storage Root 2:
132,718 total moabs; 166338 total log lines
- Version Matched: 49,031 objects (98,062 total log lines)
- Incoming Version > Catalog: 29,327 objects (58,653 log lines)
- Catalog entry Created: 0 objects 

Counts for Storage Root 3:
116,884 total moabs; 357550 total log lines
- Version Matched:  109,988 objects (219976 log lines)
- Incoming version > Catalog: 61,890 objects (123780 log lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 4:
192,243 total moabs, 152356 total log lines
- Version Matched:   190,267 objects (237,984 log lines)
- Incoming version > Catalog: 95906 objects (139494 log lines)
- Catalog entry Created: 0 objecets

Counts for Storage Root 5:
153,504 total moabs, 468363 total log lines
- Version Matched: 145,655 objects (291310 log lines)
- Incoming version > Catalog: 80,676 (161,353 log lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 6:
108,799 88692 total moabs, 269,838 total log lines
- Version Matched: 84,932 objects (169,864 log lines)
- Incoming version > Catalog:46,226 (92,452 log lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 7:
108,799 total moabs, 330338 total log lines
- Version Matched: 104860 objects (209720 log lines)
- Incoming version > Catalog: 56,369 objects (112738 log lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 8:
64,019 total moabs, 195784 total log lines
- Version Matched: 60,294 objects (120588 log lines)
- Incoming version > Catalog:33872 objects (67744 log lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 9: 
39,532 total moabs; 118604 total log lines
-Version Matched: 39524 objects (79,048 log lines)
-Incoming Version > Catalog: 21243 objects (42487 lines)
-Catalog entry Created: 0 objects

Counts for Storage Root 10: 
53,407 total moabs; 160,223 total log lines
-Version Matched: 53,407 objects (106,810 log lines)
-Incoming Version > Catalog: 27936 objects (55871 log lines)
-Catalog entry Created: 0 objects

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 2 | 2018-01-23T22:53:01Z | 2018-01-24T19:17:37Z | 20:24    | 132,718| 5.6| 242 |
| 3 | 2018-01-24T19:17:38Z | 2018-01-25T07:44:11Z | 12:26:32 | 116,884| 3.2| 185 |
| 4 | 2018-01-25T07:44:15Z | 2018-01-25T18:09:34Z | 10:25:18 | 129,243| 2.4| 212 |
| 5 | 2018-01-25T18:09:36Z | 2018-01-26T05:21:09Z | 11:11:32 | 153,504| 1.7| 199 |
| 6 | 2018-01-26T05:21:12Z | 2018-01-26T13:25:29Z | 08:04:17 | 88,692 | 2.3| 366 |
| 7 | 2018-01-26T13:25:33Z | 2018-01-27T00:14:28Z | 10:48:54 | 108,799| 3.0| 263 |
| 8 | 2018-01-27T00:14:28Z | 2018-01-27T04:04:14Z | 03:49:45 | 64,019 | 2.9| 399 |
| 9 | 2018-01-27T04:04:15Z | 2018-01-27T05:21:26Z | 01:17:11 | 39,532 | 2.1| 660 |
|10 | 2018-01-27T05:21:27Z | 2018-01-27T06:53:52Z | 01:32:25 | 53,407 | 2.8| 393 |
|11 | 2018-01-27T06:53:53Z | 2018-01-27T07:19:19Z | 00:25:26 | 9,122  | 2.7| 313 |
|12 | 2018-01-27T07:19:21Z | 2018-01-27T14:40:45Z | 07:21:24 | 172,858| 1.7| 284 |
|13 | 2018-01-27T14:40:46Z | 2018-01-27T16:49:05Z | 02:08:18 | 83,955 | 1.6| 647 |
|14 | 2018-01-27T16:49:05Z | 2018-01-27T18:46:43Z | 01:57:37 | 40,087 | 1.1| 631 |


***
***
## Run started 2018-01-25 on STAGE

Third try of M2C existence_check code - hopefully correct (mostly tied up all the loose ends)

* deployed Branch v0.2.1 (at febbe9d)
* disk 9 started Thurs 2018-01-25 21:22:00 UTC, finished Thurs 2018-01-25 22:26:44 UTC (total run time of ~47 min -39,532 moabs)
* disk 10 started Thurs 2018-01-25 23:19:53 UTC, finished Thurs 2018-01-25 00:16:56 UTC (total run time of ~57 min -53,407 moabs)
* disk 11 started Fri 2018-01-26 19:17:21 UTC, finished Fri 2018-01-26 19:40:39 UTC (total run time of ~23 min -9,122 moabs)
* disk 13 started Fri 2018-01-26 19:16:42 UTC, finished Fri 2018-01-26 20:32:49 UTC (total run time of ~1 hr 24 min -83,955 moabs)
* disk 14 started Fri 2018-01-26 21:06:32 UTC, finished Mon 2018-01-29 02:43:10 UTC (total run time of 2 days 5 hrs 36 min -43,881 moabs)
* prov logging enabled

### Status Info from Catalog

| Storage root | total number of moabs | ok status |  |
|:------------:| ---------------------:|--------:|-------:|
| 9 | 39,532 | 39,532 |  |
|10 | 53,407 | 53,407 |  |
|11 |  9,122 |  9,122 |  |
|13 | 83,955 | 83,955 |  | 
|14 | 43,881 | 43,881 |  |

##### from rails console
```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Information from Log

Counts for Storage Root 9:
39,532 total moabs; 118604 total log lines
- Version Matched: 39524 objects (79,048 log lines)
- Incoming Version > Catalog: 0 objects (0 lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 10:
53,407 total moabs; 160,223 total log lines
- Version Matched: 53,407 objects(106,810 log lines)
- Incoming Version > Catalog: 2 objects (4 lines) (`fn448pf5280`,`zb849mv7365`)
- Catalog entry Created: 0 objects 

Counts for Storage Root 11:
9,122 total moabs; total log lines
- Version Matched: 9,122 objects (18,244 log lines)
- Incoming Version > Catalog: 0 objects
- Catalog entry Created: 0 objects

Counts for Storage Root 13: 83,955 total moabs; 252,063 total log lines
- Version Matched: 83,757 objects (167,514 log lines)
- Incoming Version > Catalog: 198 objects (396 lines)
- Catalog entry Created: 0 objects

Counts for Storage Root 14: 43,881 total moabs; ? total log lines
- Version Matched: 43,881 objects (87,762 log lines)
- Incoming Version > Catalog: 138 objects (276 log lines)
- Catalog entry Created: 0 objects


### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 9 | 2018-01-25T21:22:49Z | 2018-01-25T22:10:21Z | 47:32 | 39,532 | 2.0| 660 |
|10 | 2018-01-25T23:19:53Z | 2018-01-25T00:16:56Z | 57:03 | 53,407 | 2.8| 394 |
|11 | 2018-01-26T19:17:21Z | 2018-01-26T19:40:39Z | 23:18 |  9,122 | 2.1| 313 |
|13 | 2018-01-26T19:16:42Z | 2018-01-26T20:32:49Z | 1:24:07 | 83,955 | 1.5  | 647 |
|14 | 2018-01-26T21:06:32Z | 2018-01-29T02:43:10Z | 2 days 05:36:38 (anomaly?)| 43,881 | 1.1 | 578 |

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```
##### Storage Root 9
```
Measure Mode: wall_time
Thread ID: 10653720
Fiber ID: 31299260
Total: 2853.088859
Sort by: self_time

 %self      total      self      wait     child     calls  name
 22.28    635.793   635.793     0.000     0.000   525741   Dir#each

 15.55    443.514   443.514     0.000     0.000   565273   <Class::Dir>#open

  7.23    206.146   206.146     0.000     0.000   197693   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.74    106.676   106.676     0.000     0.000  3055499   <Module::FileTest>#directory?

  1.50     74.384    42.744     0.000    31.641    39532   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.40     39.952    39.952     0.000     0.000   118607   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)
```
##### Storage Root 10
```
Measure Mode: wall_time
Thread ID: 12439580
Fiber ID: 33082200
Total: 3423.888625
Sort by: self_time

 %self      total      self      wait     child     calls  name
 24.34    833.410   833.410     0.000     0.000   873372   Dir#each

 17.26    590.905   590.905     0.000     0.000   926779   <Class::Dir>#open

  6.16    211.009   211.009     0.000     0.000   267056   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.90     64.990    64.990     0.000     0.000  2830972   <Module::FileTest>#directory?

  1.82     96.988    62.386     0.000    34.602    53407   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.37     47.069    47.069     0.000     0.000   160226   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.06     62.357    36.144     0.000    26.213  6836467   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)

```

##### Storage Root 11
```
Measure Mode: wall_time
Thread ID: 3878940
Fiber ID: 24387180
Total: 1398.886343
Sort by: self_time

 %self      total      self      wait     child     calls  name
 57.16    799.581   799.581     0.000     0.000   146777   Dir#each

 10.97    153.475   153.475     0.000     0.000   155899   <Class::Dir>#open

  5.10     81.556    71.320     0.000    10.235     9122   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  2.65     37.007    37.007     0.000     0.000    45625   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.28     17.873    17.873     0.000     0.000   489525   <Module::FileTest>#directory?
```
##### Storage Root 13
```
Measure Mode: wall_time
Thread ID: 13570080
Fiber ID: 35470040
Total: 5086.933199
Sort by: self_time

 %self      total      self      wait     child     calls  name
 25.26   1284.992  1284.992     0.000     0.000   935391   Dir#each

 13.64    693.656   693.655     0.000     0.000  1019346   <Class::Dir>#open

  7.11    361.528   361.528     0.000     0.000   420014   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.05    212.955   155.314     0.000    57.641    83955   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.46     74.037    74.037     0.000     0.000   251979   PG::Connection#exec_prepared
```

##### Storage Root 14
```
Measure Mode: wall_time
Thread ID: 15798320
Fiber ID: 26120760
Total: 9614.001647
Sort by: self_time

 %self      total      self      wait     child     calls  name
 62.48   6007.153  6007.153     0.000     0.000     9580   Kernel#sleep
      called from:
          Kernel#with_retries (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/retries-0.0.5/lib/retries.rb:27)

  8.79    844.619   844.619     0.000     0.000   433697   Dir#each

  5.72    549.575   549.575     0.000     0.000    43122   IO#wait_readable
      called from:
          Net::Protocol#ssl_socket_connect (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/net/protocol.rb:38)
          Net::BufferedIO#rbuf_fill (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/net/protocol.rb:171)

  2.84    273.092   273.067     0.000     0.025   477578   <Class::Dir>#open
```


***
***

## Run started 2017-12-15 on STAGE

Second try of M2C existence_check code - hopefully correct except logging

* deployed Branch 284-check-exist-in-poh_rebased (at e56c7dbf)
* storage roots 14 (31,161 moabs), then 11 (xxx moabs in total)
* disk 14 started Fri 2017-12-15T15:49:44Z, finished Fri 2017-12-15T15:49:44Z (total run time of ~29 min - 31,161 moabs)
* disk 11 started Fri 2017-12-15T16:18:40Z, finished Fri 2017-12-15T16:53:58Z (total run time of ~21 min - 9,122 moabs)
* disk 9 started Fri 2017-12-15T16:58:52Z, finished Fri 2017-12-15T17:51:30Z (total run time of ~52 min -39,532 moabs)
* disk 10 started Fri 2017-12-15T18:09:21Z, finished Fri 2017-12-15T17:51:30Z (total run time of ~60 min - 53,407 moabs)
* disk 13 started Fri 2017-12-15T19:20:33Z, finished Fri 2017-12-15T20:35:50Z (total run time of  min - 83,955 moabs)
* prov logging disabled

### Status Info from Catalog

| Storage root | total number of moabs | ok status |  |
|:------------:| ---------------------:|--------:|-------:|
| 9 | 39,532 | 39,532 |  |
| 10 | 53,407 | 53,407 |  |
| 11 | 9,122 | 9,122 |  |
| 13 | 83,955 | 83,955 |  |
| 14 | 31,161 | 31,161 |  |

##### from rails console
```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Information from Log

Counts for Storage Root 9:
39,532 total moabs; 118,587 total log lines
- Version Matched: 39,531 objects (79,062 log lines)
- Incoming Version > Catalog: 1 object `bz951nz6096` (2 lines)  
- Catalog entry Created: 0 objects

Counts for Storage Root 10:
53,407 total moabs;  160,223 total log lines
- Version Matched: 53,405 objects (106,810 log lines)
- Incoming Version > Catalog: 2 objects (4 lines)  (`bh687wt2511`, `rq592qn9714`)
- Catalog entry Created: 0 objects

Counts for Storage Root 11:
9,122 total moabs;  27,368 total log lines
- Version Matched: 9,122 objects (18,244 log lines)
- Incoming Version > Catalog: 0 objects (0 lines)  
- Catalog entry Created: 0 objects

Counts for Storage Root 13:
83,955 total moabs; 252,063 total log lines
- Version Matched: 83,757 objects (167,514 log lines)
- Incoming Version > Catalog: 198 objects (396 lines)  
- Catalog entry Created: 0 objects

Counts for Storage Root 14:
31,161 total moabs;  94,755 total log lines
- Version Matched: 30,038 objects (60,076 log lines)
- Incoming Version > Catalog: 940 objects (1,880 log lines)  
- Catalog entry Created: 183 objects

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 9 | 2017-12-15T16:58:53Z | 2017-12-15T17:51:29Z | 52:35 | 39,532 | 1.88 | 660 |
| 10 | 2017-12-15T18:09:22Z | 2017-12-15T19:09:25Z | 1:00:03 | 53,407 | 2.80 | 394 |
| 11 | 2017-12-15T16:32:37Z | 2017-12-15T16:53:57Z | 21:19 | 9,122 | 2.70 | 313 |
| 13 | 2017-12-15T19:20:35Z | 2017-12-15T20:35:49Z | 1:15:14 | 83,955 | 1.40 | 643 |
| 14 | 2017-12-15T15:49:45Z | 2017-12-15T16:18:39Z | 28:54 | 31,161 | 1.04 | 568 |

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

##### Storage Root 14
```
Measure Mode: wall_time
Thread ID: 8171540
Fiber ID: 28974460
Total: 1734.982826
Sort by: self_time

 %self      total      self      wait     child     calls  name
 30.39    527.326   527.326     0.000     0.000   294775   Dir#each

 10.30    178.793   178.788     0.000     0.005   325936   <Class::Dir>#open

  6.03    104.665   104.665     0.000     0.000   158067   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.51     77.871    60.828     0.000    17.043    31161   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.37     23.754    23.754     0.000     0.000    93879   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.31     22.785    22.785     0.000     0.000  1055542   <Module::FileTest>#directory?

  1.11     32.916    19.189     0.000    13.727  4049919   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)
```

##### Storage Root 11
```
Measure Mode: wall_time
Thread ID: 12677140
Fiber ID: 33480060
Total: 1281.098821
Sort by: self_time

 %self      total      self      wait     child     calls  name
 59.89    767.251   767.251     0.000     0.000   146481   Dir#each

 11.28    144.545   144.545     0.000     0.000   155603   <Class::Dir>#open

  5.15     74.589    66.032     0.000     8.557     9122   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  2.60     33.370    33.370     0.000     0.000    45625   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.34     17.165    17.165     0.000     0.000   488443   <Module::FileTest>#directory?

  0.57      7.296     7.296     0.000     0.000    27369   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  0.44      9.637     5.587     0.000     4.050  1167804   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)

  0.38      4.821     4.821     0.000     0.000   516099   <Class::File>#lstat
 ```

##### Storage Root 9
```
Measure Mode: wall_time
Thread ID: 10604560
Fiber ID: 24128780
Total: 3156.527492
Sort by: self_time

 %self      total      self      wait     child     calls  name
 44.19   1394.818  1394.818     0.000     0.000   494056   Dir#each

  9.36    295.567   295.567     0.000     0.000   533588   <Class::Dir>#open

  4.27    134.921   134.921     0.000     0.000   197679   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.41    129.888   107.613     0.000    22.275    39532   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  2.82     89.134    89.134     0.000     0.000  2938065   <Module::FileTest>#directory?

  0.92     29.036    29.036     0.000     0.000  3055168   <Class::File>#lstat

  0.87     27.450    27.450     0.000     0.000   118600   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)
```

##### Storage Root 10
```
Measure Mode: wall_time
Thread ID: 7417900
Fiber ID: 21158920
Total: 3603.680174
Sort by: self_time

 %self      total      self      wait     child     calls  name
 36.02   1298.159  1298.159     0.000     0.000   861292   Dir#each

 13.93    501.942   501.942     0.000     0.000   914699   <Class::Dir>#open

  5.22    188.182   188.182     0.000     0.000   267056   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.46    154.889   124.816     0.000    30.073    53407   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.63     58.645    58.645     0.000     0.000  2787545   <Module::FileTest>#directory?

  1.06     38.118    38.118     0.000     0.000   160226   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  0.93     57.476    33.508     0.000    23.968  6836467   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)

  0.75     26.972    26.972     0.000     0.000  2944643   <Class::File>#lstat
```

##### Storage Root 13
```
Measure Mode: wall_time
Thread ID: 10424360
Fiber ID: 33599800
Total: 4515.619645
Sort by: self_time

 %self      total      self      wait     child     calls  name
 29.31   1323.530  1323.530     0.000     0.000   885015   Dir#each

 11.44    516.459   516.458     0.000     0.001   968970   <Class::Dir>#open

  6.28    283.769   283.769     0.000     0.000   420188   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.47    200.838   156.504     0.000    44.334    83955   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  1.33     60.010    60.010     0.000     0.000   252066   PG::Connection#exec_prepared
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.18     93.027    53.471     0.000    39.556 10760527   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)
```

***
***

## Run started 2017-12-12 on STAGE

First try of M2C existence_check code!

* deployed Branch 284-check-exist-in-poh_rebased (at f9571e4)
* storage roots 14 (30,978 moabs), then 11 (9,122 moabs)
* disk 14 started Tues 2017-12-13T00:42:12Z, finished Tues 2017-12-13T01:12:51Z (total run time of ~30.5 min)
* disk 11 started Tues 2017-12-13T01:29:31Z, finished Tues 2017-12-13T01:57:37Z (total run time of ~28 min)
* prov logging disabled

### Status Info from Catalog

| Storage root | total number of moabs | ok status | expected_vers_not_found_on_storage status |
|:------------:| ---------------------:|--------:|-------:|
| 11 | 9,122 | 9,122 | 0 |
| 14 | 30,978 | 30,466 | 512 |

##### from rails console
```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Information from Log

Counts for Storage Root 11:
54,733 log lines

- Version Matched 36,488 log lines = 9,122 objects (4 times for each object);  info about PC updates 2 times for each object.
- Version Updated - none
- Catalog entry Created - none

Counts for Storage Root 14:
170,719 log lines
- Version Matched 91,556 log lines = 22,889 objects (4 times for each object);  info about PC updates 2 times for each object.
- Catalog entry Created 15,154 ERROR messages about "db object does not exist" = 7,577 objects (2 times for each object)
- Unexpected Version (possibly incorrect -- suspect incoming version 2 is bigger than catalog and should be gracefully updated) 1024 ERROR messages = 512 objects
- Version Updated -- none indicated

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 11 | 2017-12-13T01:29:32Z | 2017-12-13T01:57:36Z | 28:03 | 9,122 | 2.7 | 313 |
| 14 | 2017-12-13T00:42:12Z | 2017-12-13T01:12:49Z | 30:37 | 30,978 | 1.0 | 546 |

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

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

##### Storage Root 11

```
Measure Mode: wall_time
Thread ID: 3674140
Fiber ID: 30348380
Total: 1684.917703
Sort by: self_time

 %self      total      self      wait     child     calls  name
 65.55   1104.426  1104.426     0.000     0.000   146481   Dir#each

  9.62    162.124   162.124     0.000     0.000   155603   <Class::Dir>#open

  5.56    103.659    93.658     0.000    10.001     9122   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  2.21     37.296    37.296     0.000     0.000    45625   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  1.10     18.520    18.520     0.000     0.000   488443   <Module::FileTest>#directory?

  0.50     11.616     8.341     0.000     3.274   483653  *Concurrent::Map#fetch
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/concurrent-ruby-1.0.5/lib/concurrent/map.rb:118
      called from:
          ActiveRecord::ConnectionAdapters::ConnectionHandler#retrieve_connection_pool (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/connection_adapters/abstract/connection_pool.rb:958)
          Concurrent::Map#fetch_or_store (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/concurrent-ruby-1.0.5/lib/concurrent/map.rb:131)

  0.40      6.822     6.822     0.000     0.000    27369   PG::Connection#exec_prepared
```

***
***