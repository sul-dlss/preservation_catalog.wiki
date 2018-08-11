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

Status:

```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```
### Checksum Validation

Timing via Rails Console
```ruby
Endpoint.joins(:preserved_copies).where.not(preserved_copies: {last_checksum_validation: nil}).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'max(last_checksum_validation)-min(last_checksum_validation)')
```
Status:

```ruby
PreservedCopy.joins(:preserved_object, :endpoint).group('endpoints.storage_location', 'preserved_copies.status').order('endpoints.storage_location asc, preserved_copies.status asc').pluck('endpoints.storage_location, preserved_copies.status, count(preserved_objects.druid)')
```

### Seeding the Catalog

Timings, avg version number, avg size:

```ruby
Endpoint.joins(:preserved_copies).group(:endpoint_name).order('endpoint_name asc').pluck(:endpoint_name, 'min(preserved_copies.created_at)', 'max(preserved_copies.created_at)', '(max(preserved_copies.created_at)-min(preserved_copies.created_at))', 'count(preserved_copies.id)', 'avg(preserved_copies.version)', 'round(avg(preserved_copies.size))')
```


### Info about object sizes for endpoints:

```ruby
PreservedCopy.where(endpoint_id: 3).order(size: :desc).limit(20).pluck(:size)
PreservedCopy.where(endpoint_id: 1).order(size: :desc).offset(1000).limit(20).pluck(:size)
```