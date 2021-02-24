If you discover failures in the delivery queues, you may need to delete and re-create zip parts and zipped moab versions in the database and then re-created them on the rails console. You can then simply remove the failed queue jobs for that druid since the work will be done.  See also https://github.com/sul-dlss/preservation_catalog/issues/1643

```
druid='vv097kh3938'

p = PreservedObject.find_by(druid:druid)

dvz = DruidVersionZip.new(druid, p.current_version, p.send(:moab_replication_storage_location))
puts File.exists?(dvz.file_path) # do the zip files exist already?

# note: may need to delete the existing zip and md5 file in the /sdr-transfers if it exists already manually

# specify the specific version you want to operate on (likely p.current_version but look at the resque failed job to see which version failed)
version = 1

# get the appropriate endpoint for the queue showing the delivery failure and use it below (switch queue name to rails like snake_case)
zip_endpoint_id = ZipEndpoint.find_by(endpoint_name:'ibm_us_south') # manually by passing in an endpoint name

# get all of the ZippedMoabVersions
zmv = ZippedMoabVersion.by_druid(druid).where(version: version)

# get all the zip_parts for these zipped moab versions
zp = ZipPart.where(zipped_moab_version: zmv)

# destroy them all (note, cascading deletes don't work, so you need to delete the parts before the moab_version)
zp.destroy_all
zmv.destroy_all

# now re-created the zipped moab version, which should create the zip file on the file system, and kick off the jobs that create all the database entries do the transfers
p.create_zipped_moab_versions!
```