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

| Storage root |  Druids  |    Files    | enumerating moabs | seeding catalog (via update script) (minutes) |  
|:------------:| --------:|------------:|------------------:|--------------------------:|
| 01           |  88,398  | 179,503,384 |                   |                           |
| 02           | 132,718  |   9,510,618 |  4,205s /  70m    | 958                       | 
| 03           | 116,884  |   6,472,449 |  4,412s /  73m    | 555                       | 
| 04           | 129,243  |   4,634,745 |  5,315s /  88m    | 485                       | 
| 05           | 153,504  |   4,495,232 |  6,540s / 109m    | 528                       | 
| 06           |  88,692  |   3,332,132 |  4,324s /  72m    | 376                       | 
| 07           | 108,799  |   4,082,140 |  5,578s /  93m    | 613                       | 
| 08           |  64,019  |   2,489,585 |  2,150s /  36m    | 338                       | 
| 09           |  39.532  |   2,543,627 |    709s /  11m    |  86                       | 
| 10           |  53,407  |   1,970,529 |    472s /   8m    | 105                       | 
| 11           |   9,122  |     369,459 |    179s /   3m    |  46                       | 
| 12           | 172,858  |   4,800,348 |  3,396s /  57m    | 585                       | 
| 13           |  31,807  |     742,950 |    426s /   7m    | 121                       | 


#### additional catalog seeding/updating stats


|Storage Root | seeding catalog (with update script) (minutes) | M2C - updating catalog (minutes) | 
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

