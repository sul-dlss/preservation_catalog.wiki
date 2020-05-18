## NOTE: this page needs some freshening (cleanup and simplification).  in the meantime, this is simpler, and likely more useful:  https://github.com/sul-dlss/preservation_catalog/wiki/Fixing-an-Incomplete-Moab-Upload

Replicating is simpler compared to the approach in older versions of this document (see history if you want). You no longer need to explicitly set up credentials, environment variables, or workers. In brief, you will just need to find an object to replicate, and then call the appropriate method to replicate a version or an entire moab.  You can also hand off the druid and version of the object to the `ZipmakerJob`, but this is not recommended compared to the `CompleteMoab#create_zipped_moab_versions!` and `ZippedMoabVersion#replicate!` approaches.  `ZippedMoabVersion` objects will do this _automatically_ when they are created, and they are created automatically when you create or updated the version on a `CompleteMoab` object.  

### OO approach (recommended)

This is how existing checks and updates trigger replication events to be enqueued (via callbacks).  So if you make similar changes to objects, replication will happen automatically (e.g. when a `CompleteMoab` is created or its version is updated in the DB).

This would trigger replication of the new data:
```ruby
CompleteMoab.create(...) # illustration only, use e.g. M2C to get objects into the catalog
```

As would this:
```ruby
> cm = CompleteMoab.find(1405061)
=> #<CompleteMoab:0x000000000333fe98
 id: 1405061,
 version: 3,
 preserved_object_id: 1405061,
 moab_storage_root_id: 14,
 created_at: Sat, 02 Jun 2018 17:06:15 UTC +00:00,
 updated_at: Mon, 30 Jul 2018 16:59:51 UTC +00:00,
 last_moab_validation: nil,
 last_checksum_validation: Mon, 30 Jul 2018 16:59:51 UTC +00:00,
 size: 76736815070,
 status: "ok",
 last_version_audit: Mon, 30 Jul 2018 16:59:51 UTC +00:00>
> cm.version = 4 # just for illustration purposes, you shouldn't go manually edit a version like that
> cm.save!
=> true
```

Or, explicitly for one version of one druid's existing `ZippedMoabVersion`:
```ruby
> zmv = ZippedMoabVersion.by_druid('hq932bt8082').find_by(version: 3)
=> #<ZippedMoabVersion:0x000000000461bf58 id: 6404, version: 3, last_existence_check: nil, complete_moab_id: 1401082, zip_endpoint_id: 2, created_at: Mon, 30 Jul 2018 16:59:51 UTC +00:00, updated_at: Mon, 30 Jul 2018 16:59:51 UTC +00:00, status: "unreplicated">
> zmv.replicate!
Enqueued ZipmakerJob (Job ID: 53eafb1e-e5fc-43b9-9ec0-feabb5e330a9) to Resque(zipmaker) with arguments: "hq932bt8082", 1
=> #<ZipmakerJob:0x0000000005df7aa0 @arguments=["hq932bt8082", 1], @executions=0, @job_id="53eafb1e-e5fc-43b9-9ec0-feabb5e330a9", @priority=nil, @queue_name="zipmaker">
```

If the `ZippedMoabVersion` you want to replicate doesn't exist in the DB, you can backfill the missing ZMVs on a `CompleteMoab` by doing something like:
```ruby
# for a single druid
CompleteMoab.by_druid('ab123cd4567').first.create_zipped_moab_versions!

# for a list
CompleteMoab.by_druid(druid_list).find_each(&:create_zipped_moab_versions!)
```

### Replicate a Storage Root

To replicate a slice of a root, see the example in [#1033](https://github.com/sul-dlss/preservation_catalog/issues/1033).

For the whole storage root, do:

```ruby
> root = MoabStorageRoot.find_by!(name: "services-disk07")
=> #<MoabStorageRoot:0x0000000003c8d8b0 id: 6, name: "services-disk07", created_at: ..., updated_at: ..., storage_location: "/services-disk07/sdr2objects">
> root.complete_moabs.count
=> 108799
> root.complete_moabs.find_each { |cm| cm.zipped_moab_versions.each(&:replicate!) }
=> ...
```

You should probably do that in a screen session, because it'll have to iterate over an entire storage root in batches of a few thousand (the `find_each`), and `ActiveJob` will spit back some output for every replication event that gets queued.  So it'll take a while.

### Simplest approach for replicating a single version of a single druid
#### *warning*: bypasses status check to see whether the `CompleteMoab` is in a state that allows replication, and does not check to see whether the other supporting database rows that replication needs are present (e.g. `zipped_moab_versions` entries)

In a console:
```ruby
ZipmakerJob.perform_later('hq932bt8082', 2) # for the given druid, version 2
```

### Queue Verification

To see the queues, reference the Resque dashboard or:
```ruby 
> Resque.info
=> {:pending=>3604, :processed=>8588, :queues=>11, :workers=>13, :working=>6, :failed=>0, ...}
```

### S3 Verification
After setting up `~/.aws/config` with profiles and `~/.aws/credentials`, you can then verify whether an object has replicated via the `awscli`:
```bash
$ AWS_PROFILE=us_east_1 aws s3 ls s3://sul-sdr-aws-us-east-1-archive/sv/273/fn/1122/sv273fn1122.v0001.zip
2018-07-24 13:08:36      22792 sv273fn1122.v0001.zip
$ AWS_PROFILE=us_west_2 aws s3 ls s3://sul-sdr-aws-us-west-2-archive/sv/273/fn/1122/sv273fn1122.v0001.zip
2018-07-24 13:08:34      22792 sv273fn1122.v0001.zip
```

Now check your logs or Resque dash to make sure the Queues were enqueued and the jobs were performed. From your desktop, you can double check to see if your object was replicated to the cloud by doing the following:
```sh
brew install awscli
```
When checking US EAST or US WEST make sure the credentials are loaded up in your environment, by following the same steps as above.  
Example command to check a bucket, swap the druid, path, version and east-1/west-2
```sh
aws s3 ls s3://sul-sdr-aws-us-west-2-test/bb/107/kv/3508/bb107kv3508.v0001.zip
Output> 2018-06-13 17:05:27 695705169 bb102kv3508.v0001.zip
```
Your object has been successfully replicated!
