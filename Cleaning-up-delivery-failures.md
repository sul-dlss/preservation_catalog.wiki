If you discover failures in the delivery queues, you may need to delete and re-create zip parts and zipped moab versions in the database and then re-created them on the rails console. You can then simply remove the failed queue jobs for that druid since the work will be done.  See also https://github.com/sul-dlss/preservation_catalog/issues/1643

Important caveats:
- we tried removing database entries for only one zip_endpoint_id for the zipped moab version and that didn't seem to work
- it seemed to work when we deleted all of the zipped_moab_versions for the given version in the database (though in our case, all were unreplicated)

```
druid='vv097kh3938'

p = PreservedObject.find_by(druid:druid)

dvz = DruidVersionZip.new(druid, p.current_version, p.send(:moab_replication_storage_location))
puts File.exists?(dvz.file_path) # do the zip files exist already on the file system?

# note: may need to delete the existing zip and md5 file in the /sdr-transfers if it exists already manually

# specify the specific version you want to operate on (likely p.current_version but look at the resque failed job to see which version failed)
version = 1

# get the appropriate endpoint for the queue showing the delivery failure and use it below (switch queue name to rails like snake_case)
zip_endpoint_id = ZipEndpoint.find_by(endpoint_name:'ibm_us_south') # manually by passing in an endpoint name

# get all of the ZippedMoabVersions (note: it would be nice to scope by zip_endpoint_id, but we are not sure this actually works)
# zmv = ZippedMoabVersion.by_druid(druid).where(version: version, zip_endpoint_id: zip_endpoint_id)
zmv = ZippedMoabVersion.by_druid(druid).where(version: version)

# get all the zip_parts for these zipped moab versions
zp = ZipPart.where(zipped_moab_version: zmv)

# look at the replication status, expect to see "unreplicated"
zp.pluck(:status)

# destroy them all (note, cascading deletes don't work, so you need to delete the parts before the moab_version)
zp.destroy_all
zmv.destroy_all

# now re-created the zipped moab version, which should create the zip file on the file system, and kick off the jobs that create all the database entries do the transfers
p.create_zipped_moab_versions!
```