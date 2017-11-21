### small test run with profiling and an early iteration of moab validation hooked up (which was too strict, see sul-dlss/moab-versioning#89)

this was about 3X faster on disk 11 than the prior seeding run was.  the code used was the current master at the time of the run (eb0b1914ce1e37c8b8cd877020c1e412396c747d).  prov logging was disabled.  this was done on stage, which has 5 GB of RAM and 5 CPUs.

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab size (in MB) |
|:------------:| ------------:|---------------:|-------------:|----------------:|----------------------:|
| 11 | 2017-11-15 02:08:32 | 2017-11-15 02:23:12 | 00:14:40 | 9,122 | 313 |


* 8288 moabs ended up with the `invalid_moab` status
* 834 ended up being `ok`

We were not yet capturing specific validation failure messages at the time of the run.

here are the top resource users based on the profiling done in this run:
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

  0.44      7.808     3.916     0.000     3.891   739003   ActiveRecord::QueryMethods#default_value_for
      defined at:
          /opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib/active_record/relation/query_methods.
rb:1180
      called from:
          ActiveRecord::QueryMethods#get_value (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5.1.4/lib
/active_record/relation/query_methods.rb:922)

  0.42      3.664     3.664     0.000     0.000  8767833   Symbol#===
      called from:
          ERB::Compiler#compile_stag (/usr/local/rvm/rubies/ruby-2.4.2/lib/ruby/2.4.0/erb.rb:632)
          ActiveRecord::QueryMethods#default_value_for (/opt/app/pres/preservation_catalog/shared/bundle/ruby/2.4.0/gems/activerecord-5
.1.4/lib/active_record/relation/query_methods.rb:1180)
```


### Moab sizes, number of versions

As of October 2017:

* Total Druids: 1,100,585 (excluding old druids on storage root 01)
* Average Druid size: 313 MB
* Average number of files per Druid: 42
* Average Druid version: 2.41 (mean) 1 (mode) 2 (median)
* Highest Druid version: 20
* 95% of all Druids are of version 5 or less.
* Total number of druid-versions (sum of all versions of all druids): 2,660,774

### Seeding the DB
* storage roots 02 through 13 (1150471 moabs in total)
* deployed code was WIP branch `68-basic-rake` (`7ddcc7d1083af564c853b614ff9641f90a6f1aa2`)
* run was started at 10:26 PM pacific sat nov 5 2017
* run finished at 6:33 am pacific wed nov 8 (for a total run time of 3.34 days)
* ran on our prod VM (5 GB RAM, 5 CPUs)

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab size (in MB) |
|:------------:| ------------:|---------------:|-------------:|----------------:|----------------------:|
| 02 | 2017-11-05 05:26:13 | 2017-11-05 21:41:46 | 16:15:33 | 132,718 | 241 |
| 03 | 2017-11-05 21:41:50 | 2017-11-06 07:33:12 | 9:51:21 | 116,884 | 184 |
| 04 | 2017-11-06 07:33:18 | 2017-11-06 15:41:51 | 8:08:32 | 129,243 | 211 |
| 05 | 2017-11-06 15:41:57 | 2017-11-06 23:29:47 | 7:47:50 | 153,504 | 198 |
| 06 | 2017-11-06 23:29:51 | 2017-11-07 05:23:40 | 5:53:48 | 88,692 | 366 |
| 07 | 2017-11-07 05:23:44 | 2017-11-07 15:11:05 | 9:47:21 | 108,799 | 262 |
| 08 | 2017-11-07 15:11:08 | 2017-11-07 21:52:47 | 6:41:39 | 64,019 | 399 |
| 09 | 2017-11-07 21:52:48 | 2017-11-07 23:02:24 | 1:09:36 | 39,532 | 660 |
| 10 | 2017-11-07 23:02:25 | 2017-11-07 23:58:33 | 56:07 | 53,407 | 393 |
| 11 | 2017-11-07 23:58:34 | 2017-11-08 00:47:26 | 48:52 | 9,122 | 313 |
| 12 | 2017-11-08 00:47:29 | 2017-11-08 11:34:44 | 10:47:14 | 172,858 | 284 |
| 13 | 2017-11-08 11:34:44 | 2017-11-08 13:33:44 | 1:59:00 | 81,693 | 626 |

* the active record method call that was used to query for the above was: 
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'round(avg(preserved_copies.size))')
```

* generated sql:
```sql
SELECT "endpoints"."endpoint_name", min(preserved_copies.created_at), max(preserved_copies.created_at), (max(preserved_copies.created_at)-min(preserved_copies.created_at)), count(preserved_copies.id), round(avg(preserved_copies.size)) FROM "endpoints" INNER JOIN "preserved_copies" ON "preserved_copies"."endpoint_id" = "endpoints"."id" GROUP BY "endpoints"."endpoint_name" ORDER BY endpoint_name asc
```

### Seeding/Updating the DB

before moab validation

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


#### additional catalog seeding/updating stats

#### This is the old benchmarking code without Logging statements and without the ``` seed.catalog ```. This is when we had a ``` .update_or_create ``` as one method. 
|Storage Root | check_existence (create in db) (minutes)      | check_existence (update db) (minutes) .     | 
|:-----------:|-----------------------------------------------:|--------------------------------------------:|
| 01          |                                               |                                             |
| 02          |                                               |                                             |
| 03          |                                               |                                             |
| 04          |                                               |                                             |
| 05          | 470                                           | 401                                         |
| 06          |                                               |                                             |
| 07          |                                               |                                             |
| 08          |                                               |                                             |
| 09          |                                               |                                             |
| 10          | 103                                           |                                             |
| 11          |  35m/28m(create/update separate)              |  17                                         |
| 12          | 214                                           | 196                                         |
| 13          |  66                                           |  21                                         |

 
### Checksum computation

The table below holds checksumming test results from the `checksum_testing.rb` benchmarking script. This script computes MD-5, SHA-1 and SHA-256 on a given file with a user-configurable file input buffer size. The test file was the 15G file `/services-disk12/sdr2objects/jf/215/hj/1444/jf215hj1444/v0001/data/content/jf215hj1444_1_pm.mxf`.

The header column shows the file input buffer size in bytes, and the results are shown as the number of seconds it took to complete the checksum computation.

| 4096 | 8192 | 16384 | 32768 | 65536 | 131072 | 262144 |
|:----:|-----:|------:|------:|------:|-------:|-------:|
| 249s | 224s | 215s  | 225s  | 254s  | 210s   | 244s   |
| 214s | 226s | 206s  | 209s  | 231s  | 208s   | 213s   |
| 214s | 215s | 209s  | 229s  | 216s  | 225s   | 208s   |

