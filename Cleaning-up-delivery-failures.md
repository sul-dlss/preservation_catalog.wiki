If you discover failures in the delivery queues, you may need to delete and re-create zip parts and zipped moab versions in the database and then re-created them on the rails console. You can then simply remove the failed queue jobs for that druid since the work will be done.  See also https://github.com/sul-dlss/preservation_catalog/issues/1643

```
### Get the specifics for this failed item
# the druid for the failed item
druid='vv097kh3938'

# get the appropriate endpoint for the queue showing the delivery failure and use it below (switch queue name to rails like snake_case)
# endpoint names are 'aws_s3_west_2', 'aws_s3_east_1', and 'ibm_us_south'
zip_endpoint_id = ZipEndpoint.find_by(endpoint_name:'ibm_us_south') # manually by passing in an endpoint name

# specify the specific version you want to operate on (likely p.current_version but look at the resque failed job to see which version failed)
version = 1

### Now start the remediation
p = PreservedObject.find_by(druid:druid)

# note: may need to delete the existing zip and md5 file in the /sdr-transfers if it exists already manually
dvz = DruidVersionZip.new(druid, version, p.send(:moab_replication_storage_location));nil
puts File.exists?(dvz.file_path) # do the zip files exist already on the file system?

# get all of the ZippedMoabVersions for the all endpoints (some may be ok) and look at all of the statuses (more than one unreplicated means you will have to do this for more than one queue)
zmv = ZippedMoabVersion.by_druid(druid).where(version: version);nil
zp = ZipPart.where(zipped_moab_version: zmv);nil
zp.pluck(:status)

# if everything is unreplicated here, skip the following block of queries and just destroy all the versions and parts 
# instead of only one endpoint as this will save you time...you will then need to clear the druid from all of the failed
# queues at the end too instead of just the one you started in

# if only some of the endpoints show unreplicated, then do them one by one by 
# getting only the ZippedMoabVersions for the endpoint that shows the queue failure for the given endpoint
# and all the zip_parts for these zipped moab versions, ensuring you only get unreplicated entries
# if you get no entries for 'zp', you may have a mismatch between the failure and zip endpoint you specified
zmv = ZippedMoabVersion.by_druid(druid).where(version: version, zip_endpoint_id: zip_endpoint_id)
zp = ZipPart.where(zipped_moab_version: zmv)
zp.pluck(:status)

# or skip searching by the queue name and instead search the database by status to find unreplicated endpoints
eps = ZipPart.where(zipped_moab_version: zmv.reload, status:'unreplicated').map{|zp| zp.zipped_moab_version.zip_endpoint.id}
zmv = ZippedMoabVersion.by_druid(druid).where(version: version, zip_endpoint_id: eps)
zp = ZipPart.where(zipped_moab_version: zmv)
zp.pluck(:status)

# note: you can't do this because you may have a multi-file zip that was split, and some of the parts may be ok, and others may be unreplicated:
# zp = ZipPart.where(zipped_moab_version: zmv, status: 'unreplicated')  

zp.size
zmv.size

# start here after fetching the zmv or zp (either all or only unreplicated)
# destroy them all (note, cascading deletes don't work, so you need to delete the parts before the moab_version)
zp.destroy_all;nil
zmv.destroy_all;nil

# now re-created the zipped moab version, which should create the zip file on the file system, and kick off the jobs that create all the database entries do the transfers
p.reload;nil
p.create_zipped_moab_versions!

p.reload;nil
ZipPart.where(zipped_moab_version: zmv.reload).pluck(:status) # status of all endpoints

# now go to the resque and remove this druid - it does not need to be delivered anymore
```

Still cranking:

- [ ] sz055vf0020
- [ ] gm209qv2984 (aws_west)