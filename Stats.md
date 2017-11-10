### Seeding the DB
* storage roots 02 through 13 (1150471 moabs in total)
* deployed code was WIP branch `68-basic-rake` (`7ddcc7d1083af564c853b614ff9641f90a6f1aa2`)
* run was started at 10:26 PM pacific sat nov 5
* run finished at 6:33 am pacific wed nov 8 (for a total run time of 3.34 days)
* ran on our prod VM (5 GB RAM, 5 CPUs)

| Storage root |  start time  |    end time    | elapsed time | number of moabs | avg moab size (in MB) |
|:------------:| ------------:|---------------:|-------------:|----------------:|----------------------:|
| services-disk02 | 2017-11-05 05:26:13 | 2017-11-05 21:41:46 | 16:15:33.502925 | 132718 | 241 |
| services-disk03 | 2017-11-05 21:41:50 | 2017-11-06 07:33:12 | 09:51:21.82104 | 116884 | 184 |
| services-disk04 | 2017-11-06 07:33:18 | 2017-11-06 15:41:51 | 08:08:32.646389 | 129243 | 211 |
| services-disk05 | 2017-11-06 15:41:57 | 2017-11-06 23:29:47 | 07:47:50.493489 | 153504 | 198 |
| services-disk06 | 2017-11-06 23:29:51 | 2017-11-07 05:23:40 | 05:53:48.717471 | 88692 | 366 |
| services-disk07 | 2017-11-07 05:23:44 | 2017-11-07 15:11:05 | 09:47:21.543405 | 108799 | 262 |
| services-disk08 | 2017-11-07 15:11:08 | 2017-11-07 21:52:47 | 06:41:39.240576 | 64019 | 399 |
| services-disk09 | 2017-11-07 21:52:48 | 2017-11-07 23:02:24 | 01:09:36.479798 | 39532 | 660 |
| services-disk10 | 2017-11-07 23:02:25 | 2017-11-07 23:58:33 | 00:56:07.864052 | 53407 | 393 |
| services-disk11 | 2017-11-07 23:58:34 | 2017-11-08 00:47:26 | 00:48:52.059435 | 9122 | 313 |
| services-disk12 | 2017-11-08 00:47:29 | 2017-11-08 11:34:44 | 10:47:14.666633 | 172858 | 284 |
| services-disk13 | 2017-11-08 11:34:44 | 2017-11-08 13:33:44 | 01:59:00.334368 | 81693 | 626 |

* the active record method call that was used to query for the above was: 
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'round(avg(preserved_copies.size))')
```

* generated sql:
```sql
SELECT "endpoints"."endpoint_name", min(preserved_copies.created_at), max(preserved_copies.created_at), (max(preserved_copies.created_at)-min(preserved_copies.created_at)), count(preserved_copies.id), round(avg(preserved_copies.size)) FROM "endpoints" INNER JOIN "preserved_copies" ON "preserved_copies"."endpoint_id" = "endpoints"."id" GROUP BY "endpoints"."endpoint_name" ORDER BY endpoint_name asc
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

### Seeding/Updating the DB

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

