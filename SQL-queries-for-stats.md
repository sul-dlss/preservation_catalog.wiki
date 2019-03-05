There is now a NEW and IMPROVED document for stats:  https://docs.google.com/spreadsheets/d/1Xvk02asCm75lj5eCOrruhT0i9T8r8kHpUYjoEvLKbqM

These invocations are all available via the `rails console`, specifically:
```
bundle exec rails console production
```

### Druid and destination for invalid checksums
Druid and endpoint for Moabs that failed their last checksum validation (ordered by endpoint, then druid):
```ruby
CompleteMoab.invalid_checksum.joins(:preserved_object, zipped_moab_versions: :zip_endpoint).order('zip_endpoints.endpoint_name', 'preserved_objects.druid').pluck(:druid, :endpoint_name)
```

### Status

```ruby
CompleteMoab.joins(:preserved_object, zipped_moab_versions: :zip_endpoint).group('zip_endpoints.storage_location', 'complete_moabs.status').order('zip_endpoints.storage_location asc, complete_moabs.status asc').pluck('zip_endpoints.storage_location, complete_moabs.status, count(preserved_objects.druid)')
```

### M2C Existence Check Stats

Timings:
```ruby
ZipEndpoint.joins(zipped_moab_versions: :complete_moab).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(complete_moabs.last_version_audit)', 'max(complete_moabs.last_version_audit)', '(max(complete_moabs.last_version_audit)-min(complete_moabs.last_version_audit))', 'count(complete_moabs.id)', 'avg(complete_moabs.version)', 'round(avg(complete_moabs.size))')
```
### C2M Version Check Stats

Timings:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.last_version_audit)', 'max(preserved_copies.last_version_audit)', '(max(preserved_copies.last_version_audit)-min(preserved_copies.last_version_audit))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

### Checksum Validation

Timing via Rails Console
```ruby
Endpoint.joins(:preserved_copies).where.not(preserved_copies: {last_checksum_validation: nil}).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'max(last_checksum_validation)-min(last_checksum_validation)')
```

### Seeding the Catalog

Timings, avg version number, avg size:
```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```

### Info about object sizes for endpoints:

```ruby
endpoint = ZipEndpoint.find_by!(endpoint_name: 'aws_s3_west_2')
CompleteMoab.joins(:zipped_moab_versions).where(zipped_moab_versions: { zip_endpoint_id: endpoint.id }).order(size: :desc).limit(20).pluck(:size)
CompleteMoab.joins(:zipped_moab_versions).where(zipped_moab_versions: { zip_endpoint_id: endpoint.id }).order(size: :desc).limit(20).offset(20).pluck(:size)
```

### Raw SQL for total data sent to an endpoint:
```
pres=# SELECT sum(zip_parts.size)
FROM zipped_moab_versions
JOIN zip_parts on zipped_moab_versions.id = zip_parts.zipped_moab_version_id
WHERE zipped_moab_versions.zip_endpoint_id='3'
AND zip_parts.status='0' ;
      sum       
----------------
 85460958952629
(1 row)

pres=# SELECT sum(zip_parts.size)
FROM zipped_moab_versions
JOIN zip_parts on zipped_moab_versions.id = zip_parts.zipped_moab_version_id
WHERE zipped_moab_versions.zip_endpoint_id='1'
AND zip_parts.status='0' ;
       sum       
-----------------
 580083012618636
(1 row)
```

### Total size of data tracked by PresCat:
```
pres=# select sum(size) from complete_moabs ;
       sum       
-----------------
 581605536151040
(1 row)
```

### Average (mean) size of Moabs (in bytes):
```
pres=# select avg(size) from complete_moabs ;
        avg         
--------------------
 353113540.66940606
(1 row)
```

### 95% percent of all our Moabs are below this size:
```
pres=# select percentile_disc(0.95) within group (order by size ) from complete_moabs ;
 percentile_disc 
-----------------
       317075323
(1 row)
```