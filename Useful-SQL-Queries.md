# Useful SQL Queries
## Show Druid-versions that have a ZMV record but no Zip Parts
This is useful for failed replication events - a Druid has been cataloged, but the replicate! call with zipped moab versions was unsuccessful. Basically: (all ZMV.id) - (all ZP.zmv_id) = ZMVs that do not have any associated zip_parts.
```
SELECT zipped_moab_versions.id, complete_moabs.id, preserved_objects.druid, zipped_moab_versions.version
FROM zipped_moab_versions
JOIN complete_moabs on zipped_moab_versions.complete_moab_id = complete_moabs.id
JOIN preserved_objects on complete_moabs.preserved_object_id = preserved_objects.id
WHERE zip_endpoint_id='1'
EXCEPT
select zip_parts.zipped_moab_version_id, complete_moabs.id, preserved_objects.druid, zipped_moab_versions.version
FROM zipped_moab_versions
JOIN complete_moabs on zipped_moab_versions.complete_moab_id = complete_moabs.id
JOIN preserved_objects on complete_moabs.preserved_object_id = preserved_objects.id
JOIN zip_parts on zipped_moab_versions.id = zip_parts.zipped_moab_version_id
```
Sample output:
```
   id    |   id    |    druid    | version 
---------+---------+-------------+---------
 8300378 | 1510171 | hn806kc0338 |       1
 8300473 | 1510266 | qf812nf9411 |       1
 8300526 | 1510319 | tc781xx0290 |       1
 8300535 | 1510328 | tr398br9994 |       1
 8311444 | 1520504 | gh926rx4162 |       1
 8311451 | 1520511 | vq518cf9512 |       1
 8311452 | 1520511 | vq518cf9512 |       2
 8311454 | 1520513 | py880rz2144 |       1
 8311455 | 1520513 | py880rz2144 |       2
 8311456 | 1520513 | py880rz2144 |       3
 8311457 | 1520513 | py880rz2144 |       4
 8311458 | 1520514 | mg599hw5271 |       1
 8311459 | 1520514 | mg599hw5271 |       2
 8311460 | 1520514 | mg599hw5271 |       3
 8311461 | 1520514 | mg599hw5271 |       4
(15 rows)
```
## Show CompleteMoabs that don't have any zipped Moab versions
Useful for finding Druids that have been found on disk, but for which no replication action has been taken for the specified endpoint.
```
SELECT complete_moabs.id, preserved_objects.druid
FROM complete_moabs
JOIN preserved_objects on complete_moabs.preserved_object_id = preserved_objects.id
EXCEPT
SELECT zipped_moab_versions.complete_moab_id, preserved_objects.druid 
FROM zipped_moab_versions
JOIN complete_moabs on zipped_moab_versions.complete_moab_id = complete_moabs.id
JOIN preserved_objects on complete_moabs.preserved_object_id = preserved_objects.id
WHERE zip_endpoint_id='1'
```
Under normal circumstances, this query should return no rows. Adjust the zip_endpoint_id to reflect the endpoint your're checking. Useful during backfill operations to find druids that have not yet been processed.