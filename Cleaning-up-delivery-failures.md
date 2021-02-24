
```
druid='vv097kh3938'

p = PreservedObject.find_by(druid:druid)
File.exists?(dvz.file_path)
#dvz = DruidVersionZip.new(druid, p.current_version, p.send(:moab_replication_storage_location))
#dvz.find_or_create_zip!


zip_endpoint_id = ZipEndpoint.find_by(endpoint_name:'ibm_us_south')
p.zipped_moab_versions.joins(:zip_parts).where(version: 1, zip_endpoint_id: zip_endpoint_id, zip_parts: {status:'unreplicated'})

p.zipped_moab_versions.joins(:zip_parts).where(version: 1, zip_endpoint_id: zip_endpoint_id, zip_parts: {status:'unreplicated'}).first.zip_parts.first.destroy
 p.zipped_moab_versions.where(version: 1, zip_endpoint_id: zip_endpoint_id).first.destroy
p.create_zipped_moab_versions!
```

Todo:
- vv097kh3938 may be in a partially completed state