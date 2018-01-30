# Seeding the Catalog

***

## (Template) Run started 20xx-xx-xx

(Description of what is diff since last run and what is NOT included but is in progress)

* deployed xxxx branch (at 433cb2a3)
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

(see shared/log/seed_from_disk[timestamp]-flat.txt )

### Invalid Moabs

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

## Run started 2018-01-25 on STAGE
* 1,176,721 moabs on storage roots 2-14; 1 invalid (on root 2, invalid version directory)
* deployed code was master branch = v0.2.1 (at febbe9d)
* log level "info" (not "debug")
* prov logging disabled
* STAGE VM (5 GB RAM, 5 CPUs)

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 9 | 2018-01-25 19:52:46 UTC | 2018-01-25 20:59:42 UTC | 1:06:56 | 39,532 | 2.07 | 660 |
|10 | 2018-01-25 21:22:00 UTC | 2018-01-25 22:26:44 UTC | 1:04:44 | 53,407 | 2.8  | 395 |
|11 | 2018-01-25 23:20:38 UTC | 2018-01-26 23:50:27 UTC |   29:50 |  9,122 | 2.7  | 313 |
|13 | 2018-01-26 19:16:42 UTC | 2018-01-26 20:32:49 UTC | 1:16:07 | 83,955 | 1.5  | 647 |
|14 | 2018-01-26 21:06:32 UTC | 2018-01-29 02:43:10 UTC | 2 days 05:36:38| | 43,881 | 1.1 | 578 |

##### to get this data
from rails console:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```
***
***
## Run started 2017-12-07 on PROD
* 1,176,721 moabs on storage roots 2-14; 1 invalid (on root 2, invalid version directory)
* deployed code was master branch = v0.1.0 (at 9ff6b7f)
  * no more db lookups for status and preservation policy
* log level "info" (not "debug")
* prov logging disabled
* started Wed, 2017-12-07T22:53:32Z, finished 2017-12-11T01:21:34Z  (total run time of ~ 3.3 days)
* PROD VM (5 GB RAM, 5 CPUs)

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 2 | 2017-12-07T22:53:32Z | 2017-12-08T16:05:50Z | 17:12:18 | 132,718 | 5.2 | 241 |
| 3 | 2017-12-08T16:05:54Z | 2017-12-09T01:29:28Z | 9:23:34 | 116,884 | 2.8 | 185 |
| 4 | 2017-12-09T01:29:32Z | 2017-12-09T09:02:31Z | 7:32:59 | 129,243 | 2.0 | 212 |
| 5 | 2017-12-09T09:02:36Z | 2017-12-09T17:10:55Z | 8:08:19 | 153,504 | 1.4 | 199 |
| 6 | 2017-12-09T17:11:01Z | 2017-12-09T23:11:08Z | 6:00:08 | 88,692 | 2.1 | 366 |
| 7 | 2017-12-09T23:11:15Z | 2017-12-10T08:39:24Z | 9:28:19 | 108,799 | 2.9 | 263 |
| 8 | 2017-12-10T08:39:26Z | 2017-12-10T13:57:16Z | 5:17:50 | 64,019 | 2.8 | 399 |
| 9 | 2017-12-10T13:57:17Z | 2017-12-10T15:00:15Z | 1:02:58 | 39,532 | 1.9 | 660 |
| 10 | 2017-12-10T15:00:16Z | 2017-12-10T16:11:33Z | 1:11:17 | 53,407 | 2.8 | 394 |
|11| 2017-12-10T16:11:35Z | 2017-12-10T16:50:10Z | 38:36 | 9,122 | 2.7 | 313 |
|12| 2017-12-10T16:50:12Z | 2017-12-10 23:36:22Z | 6:46:10 | 172,858 | 1.6 | 284 |
|13| 2017-12-10T23:36:22Z | 2017-12-11T01:06:22Z | 1:29:59 | 83,955 | 1.4 | 643 |
|14| 2017-12-11T01:06:22Z | 2017-12-11T01:21:34Z | 15:13 | 23,988 | 1.0 | 678 |


from rails console:

```
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```
### Invalid Moabs

1 invalid out of 1,176,721 total 

from rails console:

```
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```
***
***
## Run started 2017-11-29 to get druids of Moabs with subdirs in content dir
* storage roots 3,4,5,7,8,9 -- the only ones where we still need the list of druids
* deployed code was master branch (at d1e89b1)
  * no more double checks for object existence
  * still doing table lookups for status and preservation policy
* prov logging disabled
* log level "info" (not "debug")
* started Wed, 2017-11-22T22:38:14Z, finished 2017-11-26T06:55:18Z  (total run time of ~ 3.3 days)
* stage VM (5 GB RAM, 5 CPUs)

### Invalid Moabs

x invalid out of xx total 

| Storage root | total number of moabs | invalid |   ok   | % invalid |
|:------------:| --------:|--------:|-------:|----------:|
| 3 | 116,884 | 5,412 | 111,472 | 4.6 |
| 4 | 129,243 | 127 | 129,116 | 0.1 |
| 5 | 153,504 | 363 | 153,141 | 0.2 |
| 7 | 108,799 | 19,522 | 89,277 | 18.0 |
| 8 | 64,019 | 9,147 | 54,872 | 14.3 |
| 9 | 39,532 | 769 | 38,763 | 1.9 |

from rails console:

```
PreservedCopy.joins(:preserved_object, :endpoint, :status).group('endpoints.storage_location', 'statuses.status_text').order('endpoints.storage_location asc, statuses.status_text asc').pluck('endpoints.storage_location, statuses.status_text, count(preserved_objects.druid)')
```
### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 3 | 2017-11-29T23:00:39Z | 2017-11-30T08:37:12Z | 9:36:32 | 116,884 | 2.8 | 185 |
| 4 | 2017-11-30T08:37:17Z | 2017-11-30T16:14:32Z | 7:37:15 | 129,243 | 2.0 | 212 |
| 5 | 2017-11-30T16:14:36Z | 2017-12-01T00:15:33Z | 8:00:57 | 153,504 | 1.4 | 199 |
| 7 | 2017-12-01T00:15:35Z | 2017-12-01T09:32:33Z | 9:16:58 | 108,799 | 2.9 | 263 |
| 8 | 2017-12-01T09:32:35Z | 2017-12-01T14:44:34Z | 5:11:59 | 64,019 | 2.8 | 399 |
| 9 | 2017-12-01T14:44:35Z | 2017-12-01T15:36:05Z | 51:30 | 39,532 | 1.9 | 660 |

from rails console:

```
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

***
***
## Run started 2017-11-22

Moab-versioning branch content-sub-dirs (off v4.0.0) to allow data/content to have sub-dirs.  Logging validation errors;  hoping there are none (well, we know of the one on storage_root 2).

* storage roots 02 through 14
* deployed code was content-sub-dirs branch (at 6292cd3)
* prov logging disabled
* started Wed, 2017-11-22T22:38:14Z, finished 2017-11-26T06:55:18Z  (total run time of ~ 3.3 days)
* stage VM (5 GB RAM, 5 CPUs)

### Invalid Moabs

1 invalid out of 1,173,994 total 

| Storage root | total number of moabs | invalid |   ok   | % invalid |
|:------------:| --------:|--------:|-------:|----------:|
| 2 | 132,718 | 1 | 132,717 | 0.0 |
| 3 | 116,884 | 0 | 116,884 | 0.0 |
| 4 | 129,243 | 0 | 129,243 | 0.0 |
| 5 | 153,504 | 0 | 153,504 | 0.0 |
| 6 | 88,692 | 0 | 88,692 | 0.0 |
| 7 | 108,799 | 0 | 108,799 | 0.0 |
| 8 | 64,019 | 0 | 64,019 | 0.0 |
| 9 | 39,532 | 0 | 39,532 | 0.0 |
| 10 | 53,407 | 0 | 53,407 | 0.0 |
| 11 | 9,122 | 0 | 9,122 | 0.0 |
| 12 | 172,858 | 0 | 172,858 | 0.0 |
| 13 | 83,955 | 0 | 83,955 | 0.0 |
| 14 | 21,262 | 0 | 21,262 | 0.0 |

from rails console:

```
PreservedCopy.joins(:preserved_object, :endpoint, :status).group('endpoints.storage_location', 'statuses.status_text').order('endpoints.storage_location asc, statuses.status_text asc').pluck('endpoints.storage_location, statuses.status_text, count(preserved_objects.druid)')
```

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 2 | 2017-11-22T22:38:17Z | 2017-11-23T15:58:39Z | 17:20:22 | 132,718 | 5.2 | 242 |
| 3 | 2017-11-23T15:58:43Z | 2017-11-24T02:08:30Z | 10:09:47 | 116,884 | 2.8 | 185 |
| 4 | 2017-11-24T02:08:36Z | 2017-11-24T10:30:34Z | 8:21:58 | 129,243 | 2.0 | 198 |
| 5 | 2017-11-24T10:30:41Z | 2017-11-24T19:24:26Z | 8:53:45 | 153,504 | 1.4 | 199 |
| 6 | 2017-11-24T19:24:32Z | 2017-11-25T01:54:09Z | 6:29:37 | 88,692 | 2.1 | 366 |
| 7 | 2017-11-25T01:54:16Z | 2017-11-25T12:02:44Z | 10:08:27 | 108,799 | 2.9 | 263 |
| 8 | 2017-11-25T12:02:45Z | 2017-11-25T15:51:35Z | 3:48:50 | 64,019 | 2.8 | 399 |
| 9 | 2017-11-25T15:51:36Z | 2017-11-25T16:59:23Z | 1:07:47 | 39,532 | 1.9 | 660 |
| 10 | 2017-11-25T16:59:24Z | 2017-11-25T18:12:57Z | 1:13:33 | 53,407 | 2.8 | 394 |
| 11 | 2017-11-25T18:12:59Z | 2017-11-25T18:53:52Z | 40:53 | 9,122 | 2.7 | 313 |
| 12 | 2017-11-25T18:53:55Z | 2017-11-26T04:37:32Z | 9:43:37 | 172,858 | 1.5 | 284 |
| 13 | 2017-11-26T04:37:32Z | 2017-11-26T06:35:23Z | 1:57:50 | 83,955 | 1.3 | 643 |
| 14 | 2017-11-26T06:35:23Z | 2017-11-26T06:55:18Z | 19:56 | 21,262 | 1.0 | 300 |

from rails console:

```
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

```
Measure Mode: wall_time
Thread ID: 14471200
Fiber ID: 33670400
Total: 289024.825784
Sort by: self_time

 %self      total      self      wait     child     calls  name
 68.24  197217.815 197217.815     0.000     0.000 30482684   Dir#each

  6.31  19012.964 18242.854     0.000   770.110  1173995   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  5.20  15046.796 15041.444     0.000     5.352 31656679   <Class::Dir>#open

  3.96  11446.636 11446.636     0.000     0.000  1173994   IO#eof?
      called from:
          <Class::Nokogiri::XML::Document>#empty_doc? (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/nokogiri-1.8.1/lib/nokogiri/xml/document.rb:271)

  2.33   6747.637  6747.637     0.000     0.000 10565973   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  0.50   1451.872  1451.872     0.000     0.000 61432167   <Module::FileTest>#directory?

  0.25    719.018   719.018     0.000     0.000 38216197   <Class::File>#directory?

  0.24    697.943   697.943     0.000     0.000  1173994   File#initialize

  0.22    631.872   631.872     0.000     0.000 64805130   <Class::File>#lstat

  0.19    566.721   550.138     0.000    16.584 128792061   <Class::File>#join
      called from:
          Moab::StorageObjectValidator#check_required_manifest_files (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/bundler/gems/moab-versioning-0e91f4544d53/lib/moab/storage_object_validator.rb:245)
          Moab::StorageObjectValidator#check_data_directory (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/bundler/gems/moab-versioning-0e91f4544d53/lib/moab/storage_object_validator.rb:130)
          Moab::StorageObjectValidator#check_metadata_dir_files_only (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/bundler/gems/moab-versioning-0e91f4544d53/lib/moab/storage_object_validator.rb:174)
          Moab::StorageObjectValidator#check_optional_content_dir (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/bundler/gems/moab-versioning-0e91f4544d53/lib/moab/storage_object_validator.rb:152)
          Moab::StorageObjectValidator#latest_manifest_inventory (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/bundler/gems/moab-versioning-0e91f4544d53/lib/moab/storage_object_validator.rb:261)

  0.18    914.314   533.037     0.000   381.277 95094136   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.rb:922)
```

***
***

## Run started 2017-11-21

Moab-versioning gem v3.0.0 used; logging specific validation failure messages for select roots.

* storage roots 7, 8, 9
* deployed code was overwrite-settings (at 25306912) (to allow for single storage root without changed shared_configs
* root 9: started Tues, 2017-11-22T00:44:48Z; finished 2017-11-22T01:41:42Z (run time of 56:53)
* roots 7, 8: started Tues 2017-11-22T03:29:49Z; finished 2017-11-22T17:19:24Z (run time of 14 hours)
* prov logging disabled
* prod VM (5 GB RAM, 5 CPUs)

### Invalid Moabs

| Storage root | total number of moabs | invalid |   ok   | % invalid |
|:------------:| --------:|--------:|-------:|----------:|
| 7 | 108,799 | 19,522 | 89,277 | 18.0 |
| 8 | 64,019 | 9,147 | 54,872 | 14.3 |
| 9 | 39,532 | 769 | 38,763 | 1.9 |

- root 7, 8, 9:  all errors the same: `Invalid moab, validation errors: ["Should only contain files, but directories were present in the content directory"]`

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 7 | 2017-11-22T03:29:49Z | 2017-11-22T12:55:15Z | 9:25:26 | 108,799 | 2.9 | 263 |
| 8 | 2017-11-22T12:55:18Z | 2017-11-22T17:19:24Z | 4:24:06 | 64,019 | 2.8 | 399 |
| 9 | 2017-11-22T00:44:48Z | 2017-11-22T01:41:42Z | 56:53 | 39,532 | 1.9 | 660 |

***
***

## Run started 2017-11-18

Moab validation hooked up; moab-versioning gem v3.0.0 used.  Not capturing specific validation failure messages yet.

* storage roots 02 through 13 (1150471 moabs in total)
* deployed code was moab-to-catalog-touchups branch (at 433cb2a3)
* prov logging disabled
* started Sat, 2017-11-18T08:36:14Z, finished Tues 2017-11-22T01:20:17Z  (total run time of < 4 days)
* stage VM (5 GB RAM, 5 CPUs)

### Invalid Moabs

35,410 / 1,173,860 total ;  approx 3% of moabs coming up invalid.  

| Storage root | total number of moabs | invalid |   ok   | % invalid |
|:------------:| --------:|--------:|-------:|----------:|
| 2 | 132,718 | 1 | 132,717 | 0.0 |
| 3 | 116,884 | 5,412 | 111,472 | 4.6 |
| 4 | 129,243 | 127 | 129,116 | 0.1 |
| 5 | 153,504 | 363 | 153,141 | 0.2 |
| 6 | 88,692 | 0 | 88,692 | 0 |
| 7 | 108,799 | 19,522 | 89,277 | 18.0 |
| 8 | 64,019 | 9,147 | 54,872 | 14.3 |
| 9 | 39,532 | 769 | 38,763 | 1.9 |
| 10 | 53,407 | 39 | 53,368 | 0.1 |
| 11 | 9,122 | 0 | 9,122 | 0 |
| 12 | 172,858 | 30 | 172,828 | 0.0 |
| 13 | 83,955 | 0 | 83,955 | 0 |
| 14 | 21,127 | 0 | 21,127 | 0 |

##### to get valid and invalid moab counts by endpoint
from rails console:
```
PreservedCopy.joins(:preserved_object, :endpoint, :status).group('endpoints.storage_location', 'statuses.status_text').order('endpoints.storage_location asc, statuses.status_text asc').pluck('endpoints.storage_location, statuses.status_text, count(preserved_objects.druid)')
```

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 2 | 2017-11-18T08:36:14Z | 2017-11-19T01:48:55Z | 17:12:40 | 132,718 | 5.2 | 242 |
| 3 | 2017-11-19T01:48:59Z | 2017-11-19T12:25:01Z | 10:36:02 | 116,884 | 2.8 | 185 |
| 4 | 2017-11-19T12:25:07Z | 2017-11-19T20:26:41Z | 8:01:35 | 129,243 | 2.0 | 212 |
| 5 | 2017-11-19T20:26:46Z | 2017-11-20T05:19:04Z | 8:52:18 | 153,504 | 1.4 | 199 |
| 6 | 2017-11-20T05:19:10Z | 2017-11-20T12:12:54Z | 6:53:44 | 88,692 | 2.1 | 366 |
| 7 | 2017-11-20T12:13:00Z | 2017-11-20T22:22:03Z | 10:09:04 | 108,799 | 2.9 | 263 |
| 8 | 2017-11-20T22:22:05Z | 2017-11-21T05:25:37Z | 7:03:32 | 64,019 | 2.8 | 399 |
| 9 | 2017-11-21T05:25:38Z | 2017-11-21T07:00:15Z | 1:34:37 | 39,532 | 1.9 | 660 |
| 10 | 2017-11-21T07:00:15Z | 2017-11-21T08:30:00Z | 1:29:44 | 53,407 | 2.8 | 394 |
| 11 | 2017-11-21T08:30:02Z | 2017-11-21T09:15:37Z | 45:35 | 9,122 | 2.7 | 313 |
| 12 | 2017-11-21T09:15:40Z | 2017-11-21T22:15:36Z | 12:59:56 | 172,858 | 1.5 | 284 |
| 13 | 2017-11-21T22:15:36Z | 2017-11-22T00:35:09Z | 2:19:32 | 83,955 | 1.3 | 643 |
| 14 | 2017-11-22T00:35:09Z | 2017-11-22T01:20:17Z | 45:08 | 21,127 | 1.0 | 299 |

##### to get storage root performance data
from rails console:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

top resource users:

```
Measure Mode: wall_time
Thread ID: 13946920
Fiber ID: 39481740
Total: 319451.068087
Sort by: self_time

 %self      total      self      wait     child     calls  name
 69.51  222053.874 222053.874     0.000     0.000 27682792   Dir#each

  6.45  21437.526 20616.642     0.000   820.885  1173860   <Class::Dir>#foreach
      called from:
          Pathname#children (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/pathname.rb:439)

  4.79  15319.900 15314.540     0.000     5.360 28856652   <Class::Dir>#open

  3.97  12693.953 12693.953     0.000     0.000  1138450   IO#eof?
      called from:
          <Class::Nokogiri::XML::Document>#empty_doc? (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/nokogiri-1.8.1/lib/nokogiri/xml/document.rb:271)

  2.25   7186.773  7186.773     0.000     0.000 10564758   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesupport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  0.50   1603.759  1603.759     0.000     0.000 61404200   <Module::FileTest>#directory?

  0.25    808.629   808.629     0.000     0.000 38155267   <Class::File>#directory?

  0.23    735.110   735.110     0.000     0.000  1138450   File#initialize

  0.20    652.601   652.601     0.000     0.000 64776763   <Class::File>#lstat

```

***
***

## Run started  2017-11-15 (Storage root 11 only)

test run on smallest root, with profiling and an early iteration of moab validation hooked up (which was too strict, see sul-dlss/moab-versioning#89)

* storage root 11 only (9,122 moabs)
* deployed code was master (eb0b1914ce1e37c8b8cd877020c1e412396c747d)
* prov logging disabled
* started Wed, 2017-11-15 02:08:32, finished Wed, 2017-11-15 02:23:12 (run time of 15 min)
* stage VM (5 GB RAM, 5 CPUs)

### Invalid moabs

We were not yet capturing specific validation failure messages at the time of the run.

* 8288 moabs ended up with the `invalid_moab` status
* 834 ended up being `ok`

### Performance Data

This was about 3X faster on disk 11 than the prior seeding run was.   

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab size (in MB) |
|:------------:| ------------:|---------------:|-------------:|----------------:|----------------------:|
| 11 | 2017-11-15T02:08:32 | 2017-11-15T02:23:12 | 00:14:40 | 9,122 | 313 |

#### Profiling

top resource users:

```
Measure Mode: wall_time
Thread ID: 17379360
Fiber ID: 36756740
Total: 880.629244
Sort by: self_time

 %self      total      self      wait     child     calls  name
 36.17    318.532   318.532     0.000     0.000   488412   <Module::FileTest>#directory?

 19.88    175.124   175.087     0.000     0.037   214012   <Class::Dir>#open

  6.87     60.484    60.484     0.000     0.000   100360   PG::Connection#async_exec
      called from:
          ActiveSupport::Concurrency::ShareLock#yield_shares (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activesu
pport-5.1.4/lib/active_support/concurrency/share_lock.rb:169)

  3.48     30.659    30.659     0.000     0.000    36850   <Class::File>#directory?

  1.24     10.941    10.941     0.000     0.000      834   IO#eof?
      called from:
          <Class::Nokogiri::XML::Document>#empty_doc? (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/nokogiri-1.8.1/
lib/nokogiri/xml/document.rb:271)

  0.62      5.458     5.458     0.000     0.000   516068   <Class::File>#lstat

  0.59      5.211     5.211     0.000     0.000   369596   <Module::FileTest>#size
```

***
***

## Run started 2017-11-05

Moab validation not hooked up yet.

* storage roots 02 through 13 (1150471 moabs in total)
* deployed code was WIP branch `68-basic-rake` (`7ddcc7d1083af564c853b614ff9641f90a6f1aa2`)
* prov logging enabled
* run was started at 10:26 PM pacific sat nov 5 2017
* run finished at 6:33 am pacific wed nov 8 (for a total run time of 3.34 days)
* ran on our prod VM (5 GB RAM, 5 CPUs)

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab size (in MB) |
|:------------:| ------------:|---------------:|-------------:|----------------:|----------------------:|
| 02 | 2017-11-05T05:26:13 | 2017-11-05T21:41:46 | 16:15:33 | 132,718 | 241 |
| 03 | 2017-11-05T21:41:50 | 2017-11-06T07:33:12 | 9:51:21 | 116,884 | 184 |
| 04 | 2017-11-06T07:33:18 | 2017-11-06T15:41:51 | 8:08:32 | 129,243 | 211 |
| 05 | 2017-11-06T15:41:57 | 2017-11-06T23:29:47 | 7:47:50 | 153,504 | 198 |
| 06 | 2017-11-06T23:29:51 | 2017-11-07T05:23:40 | 5:53:48 | 88,692 | 366 |
| 07 | 2017-11-07T05:23:44 | 2017-11-07T15:11:05 | 9:47:21 | 108,799 | 262 |
| 08 | 2017-11-07T15:11:08 | 2017-11-07T21:52:47 | 6:41:39 | 64,019 | 399 |
| 09 | 2017-11-07T21:52:48 | 2017-11-07T23:02:24 | 1:09:36 | 39,532 | 660 |
| 10 | 2017-11-07T23:02:25 | 2017-11-07T23:58:33 | 56:07 | 53,407 | 393 |
| 11 | 2017-11-07T23:58:34 | 2017-11-08T00:47:26 | 48:52 | 9,122 | 313 |
| 12 | 2017-11-08T00:47:29 | 2017-11-08T11:34:44 | 10:47:14 | 172,858 | 284 |
| 13 | 2017-11-08T11:34:44 | 2017-11-08T13:33:44 | 1:59:00 | 81,693 | 626 |

* the active record method call that was used to query for the above was: 
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'round(avg(preserved_copies.size))')
```

* generated sql:
```sql
SELECT "endpoints"."endpoint_name", min(preserved_copies.created_at), max(preserved_copies.created_at), (max(preserved_copies.created_at)-min(preserved_copies.created_at)), count(preserved_copies.id), round(avg(preserved_copies.size)) FROM "endpoints" INNER JOIN "preserved_copies" ON "preserved_copies"."endpoint_id" = "endpoints"."id" GROUP BY "endpoints"."endpoint_name" ORDER BY endpoint_name asc
```

***

## Seeding/Updating the DB 2017-10-?

When we were combining "seeding" and "check_existence" into a single job;  before moab validation hooked up

| Storage root |  Druids  |    Files    | enumerating moabs (minutes) | seeding catalog (via update script) (minutes) |  
|:------------:| --------:|------------:|------------------:|--------------------------:|
| 01           |  88,398  | 179,503,384 |                   |                           |
| 02           | 132,718  |   9,510,618 |  70              | 958                       | 
| 03           | 116,884  |   6,472,449 |  73     | 555                       | 
| 04           | 129,243  |   4,634,745 |  88    | 485                       | 
| 05           | 153,504  |   4,495,232 |  109    | 528                       | 
| 06           |  88,692  |   3,332,132 |  72    | 376                       | 
| 07           | 108,799  |   4,082,140 |  93    | 613                       | 
| 08           |  64,019  |   2,489,585 |  36    | 338                       | 
| 09           |  39.532  |   2,543,627 |  11    |  86                       | 
| 10           |  53,407  |   1,970,529 |   8    | 105                       | 
| 11           |   9,122  |     369,459 |   3    |  46                       | 
| 12           | 172,858  |   4,800,348 |  57    | 585                       | 
| 13           |  31,807  |     742,950 |   7    | 121                       | 

***
***
## This is the old benchmarking code without Logging statements and without the ``` seed.catalog ```. 

This is when we had a ``` .update_or_create ``` as one method. 

|Storage Root | check_existence (create in db) (minutes)      | check_existence (update db) (minutes) .     | 
|:-----------:|----------------------------------------------:|--------------------------------------------:|
| 05          | 470                                           | 401                                         |
| 10          | 103                                           |                                             |
| 11          |  35m/28m(create/update separate)              |  17                                         |
| 12          | 214                                           | 196                                         |
| 13          |  66                                           |  21                                         |

