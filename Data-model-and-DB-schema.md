# Schema Explanation

## Schema Entity-Relationship Diagram

![Schema Entity-Relationship Diagram](https://github.com/sul-dlss/preservation_catalog/blob/main/db/schema_er_diagram.svg)

_Please keep this up to date as the schema changes!_ (See README for instructions.)

## Data model

- A `PreservedObject` represents the master record for a preserved digital repository object, tying together its `MoabRecord` and `ZippedMoabVersions`. It also holds some high level summary info.
  - `druid` is the digital resource unique identifier
  - `current_version` is current latest version we've seen for the druid.
- A `MoabRecord` represents a physical copy of a `PreservedObject`, stored on premises as a Moab (containing all versions for the druid) and accessed via Ceph mount. There is only one instance of `MoabRecord` for a `PreservedObject` across the storage roots.
  - `size`: is approximate, and given in bytes. It's intended to be used for things like allocating storage. It should _not_ be treated as an exact value for fixity checking.
  - `status`: a high-level summary of the copy's current state. This is just a reflection of what we last saw on disk, and does not capture history, nor does it necessarily enumerate all errors for a copy that needs remediation.
  - `version`: should be the same as `PreservedObject` current version.
- A `MoabStorageRoot` represents a physical storage location (on premises) on which `MoabRecords` reside, e.g., a single Ceph or NFS mounted storage root. A `MoabRecord` can only live on one `MoabStorageRoot` at a time, while a single `MoabStorageRoot` can store many `MoabRecords.`
- `ZipEndpoint` represents an endpoint to which the `ZippedMoabVersion` is (or is being) replicated.
  - `endpoint_name`: the human readable name of the endpoint (e.g. `aws_s3_us_east_1`)
  - `endpoint_node`: the network location of the endpoint relative to the preservation catalog instance (e.g. s3.us-east-2.amazonaws.com for a S3 bucket).
  - `storage_location`: the bucket name (e.g. `sul-sdr-aws-us-east-1-test`)
- `ZippedMoabVersion` corresponds to a version of a `PreservedObject` archived as zip files on a `ZipEndpoint`.
  - `version`: the version from the Moab for which this record tracks cloud archiving.
  - `status`: the replication status of the `ZippedMoabVersion`
  - `zip_parts_count`: the number of `ZipParts` that the `ZippedMoabVersion` should have.
- `ZipParts`: We chunk archives of Moab versions into 10GB segments. This represents metadata for one such part for a `ZippedMoabVersion`, so most archive zips are only a single part).
  - `size` represents the size of the actual `zip_part`
  - `md5` represents the checksum used for checksum validation
  - `suffix` if there is 1 `ZipPart` suffix will always be `.zip`, if there are more than 1 `ZipPart` the suffix will be `.z01` through `.z(n-1)` (e.g. 3 parts will be ['.z01', '.z02', '.zip'])
