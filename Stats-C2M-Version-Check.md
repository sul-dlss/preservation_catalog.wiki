# C2M Version Check Stats

There is now a NEW and IMPROVED place to enter stats.  Currently an Excel spreadsheet on Naomi's laptop, but soon to be avail to all ...

Timings via rails console:

```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.last_version_audit)', 'max(preserved_copies.last_version_audit)', '(max(preserved_copies.last_version_audit)-min(preserved_copies.last_version_audit))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

Status info via rails console:

```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

#### from Rails logs:

things like the below are ways to get counts of version comparisons, errors, etc.

- `ack -i less production.log-2018021*`
- `ack services-disk02 production.log-2018021* | ack -i greater | wc -l` (and then divide by 2, because currently 2 lines for each druid)
- `ack services-disk02 production.log-2018021* | ack -i matches | wc -l`
- `ack ERROR`
- `v matches` (for NOT matches)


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

(see shared/log/profile_c2m_check_version_on_dir[timestamp]-flat.txt)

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
## Run started 2018-02-09 on STAGE

(C2M coding completed)

* deployed `master` branch (at 15ed47e)
* storage root 04
* started at 2018-02-08 23:25:00 UTC, finished at 2018-02-09T03:08:58Z (for a total run time of about 4 hours)
* prov logging enabled
* stage VM (5 GB RAM, 5 CPUs)
* `c2m_sql_limit` set to 1000
-----------------------------
* with `c2m_sql_limit` set to 10000
* all other variables the same
* started at 2018-02-09 04:29:37 UTC, finished at 2018-02-09T07:30:55Z (for a total run time of about 3 hours)
### Performance Data

(1st row, batch size is set to 1,000, 2nd row, batch size is set to 10,000):

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
| 4 | 2018-02-08 23:25:00 UTC | 2018-02-09T03:08:58Z | ~3:43 | 129,243 | 2.6 | 201 |
| 4 | 2018-02-09 04:29:37 UTC | 2018-02-09T07:30:55Z | ~3:01 | 129,243 | 2.6 | 201 |

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

#### Profiling

(see shared/log/profile_C2M_check_version_on_dir2018-02-08T19:08:56-flat.txt and profile_C2M_check_version_on_dir2018-02-08T23:30:54-flat.txt)

### Run started 2018-01-25 on STAGE

First try(?) of C2M Version Check
* deployed `master` at `40ad2ed78871b16c5a016b1d74ddce898b472e2e`
* disk09 started on `Wed 2018-01-31T21:40:04` ended on `Wed 2018-01-31T22:06:47` (total run time of ~26 min -39,532 moabs)
* disk10 started on `Wed 2018-01-31 23:57:56 UTC` ended on `Wed 2018-02-01 00:16:02 UTC` (total run time of ~18 min -53,407 moabs)
* disk11 started on `Mon 2018-01-29T15:59:33.210930` ended on `Mon 2018-01-29T16:10:25.937689` (total run time of ~10 min - 9,122 moabs)
* prov logging disabled

### Status Info from Catalog

| Storage root | total number of moabs | ok status |  |
|:------------:| ---------------------:|--------:|-------:|
| 9 | 39,532 | 39,532 |  |
|10 | 53,407 | 53,407 |  |
|11 |  9,122 |  9,122 |  |
|13 | 83,955 | 83,955 |  |
|14 | 45040  | 45,040 |  |
 
##### from rails console
```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Information from Log
Counts for Storage Root 09:
39,532 total moabs; 
- Version Matched: 38,818 objects
- Incoming > db: 1,428 objects

Counts for Storage Root 10:
53,407 total moabs;
- Version Matched: 52,885 objects
- Incoming > db: 1,044 objects

Counts for Storage Root 11:
9,122 total moabs; 18,244 total log lines
- Version Matched: 9,122 objects (9,132 log lines)

Counts for Storage Root 13:
83,955 total moabs; 104,234 total log lines
- Version Matched: 63,676 objects
- Incoming > db : 20,279 objects (40,558 log lines)

Counts for Storage Root 14:
45040 total moabs; 45117 total log lines
- Version Matched: objects (44963 log lines)
- Incoming > db :  77 objects objects (154 log lines)

### Performance Data

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab version | avg moab size (in MB) |
|:------------:|-------------:|---------------:|-------------:|----------------:|-----------------:|----------------------:|
|09 | 2018-01-31 21:40:04 UTC | 2018-01-31 22:06:47 UTC | 26:42 | 39,532 | 2.1 | 660 |
|10 | 2018-01-31 23:57:56 UTC | 2018-02-01 00:16:02 UTC | 18:05 | 53,407 | 2.8 | 393 |
|11 | 2018-01-29T15:59:33 UTC | 2018-01-29T16:10:26 UTC | 10:52 |  9,122 | 2.1 | 313 |
|13 | 2018-02-01 18:27:06 UTC | 2018-02-01 19:12:11 UTC | 45:05 | 83,955 | 1.8 | 647 |
|14 | 2018-02-01 22:00:15 UTC | 2018-02-01 22:15:12 UTC | 14:56 | 45,040 | 1.1 | 564 |

##### from rails console
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.updated_at)', 'max(preserved_copies.updated_at)', '(max(preserved_copies.updated_at)-min(preserved_copies.updated_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```
No profiling enabled on this run.