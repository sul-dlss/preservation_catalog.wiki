# No longer maintained and there will be no future updates to this page.

The below code can help to safely automate cleanup of failed `ZipmakerJob`s, and some other failures later in the replication pipeline (e.g. this [zero-part count error](https://github.com/sul-dlss/preservation_catalog/issues/2435) when delivery jobs are dispatched).  Since `ZipmakerJob` (via `DruidVersionZip`) attempts to delete any bad zip files it creates, this should rarely be necessary.  But some cases may require manual attention:
* the cleanup failed (e.g. the delete command for the bad zip file failed for some reason)
* the `zip` command silently failed without raising an error.  In this case, `ZipmakerJob` detects an incomplete zip, alerts Honeybadger about the problem, exits in a way that Sidekiq does not interpret as failure, and (of course) does not trigger the rest of the replication pipeline to proceed for the druid version.
* a later step in the pipeline failed, and it's easiest to just delete the possibly incomplete archive zips, and re-trigger the replication pipeline for a given druid.

If one of these scenarios is at hand, and the zip file hasn't aged out of temp space, some manual cleanup may be needed.

Do the work outlined in each of the sections below, in order.

## Collect a list of affected druid versions

We'll want a list of druid versions that are affected.  This will allow us to clean up the bad zip files, along with any database records from the botched replication attempt.  Then we can re-trigger replication on the druids in question.

You may get this by querying the database on some criteria, or you might dump the contents of the Sidekiq Dead or Retry queue.

### If you want to use Sidekiq Dead or Retry queue entries

```ruby
# basic Sidekiq API use, see https://github.com/sidekiq/sidekiq/wiki/API#dead
# can do similar for Sidekiq::Sidekiq::RetrySet
ds = Sidekiq::DeadSet.new

# NOTE: this assumes that the first two job arguments are druid, followed by version.  This is true for the various replication jobs
# as of June 2025, but check the signatures for the job classes you see in the dead or retry queue, and/or sanity check the result
distilled_ds = ds.map do |item|
  { job_class: item['args'][0]['job_class'],
    error_class: item['error_class'],
    error_message: item['error_message'],
    enqueued_at: item['args'][0]['enqueued_at'],
    druid_version: item['args'][0]['arguments'][0, 2]
  }
end

# should get results along the lines of:
# [{job_class: "Replication::DeliveryDispatcherJob",
#   error_class: "ActiveRecord::RecordInvalid",
#   error_message: "Validation failed: Parts count must be greater than 0",
#   enqueued_at: "2025-05-30T16:56:24.454479193Z",
#   druid_version: ["mt918sz0497", 1]},
#  {job_class: "Replication::S3EastDeliveryJob",
#   error_class: "Errno::ENOENT",
#   error_message: "No such file or directory @ rb_sysopen - /sdr-transfers/gw/973/nt/8759/gw973nt8759.v0005.zip.md5",
#   enqueued_at: "2025-06-05T10:56:32.268046235Z",
#   druid_version: ["gw973nt8759", 5]},
#   ...snip...
# ]

druid_versions = distilled_ds.pluck(:druid_version).uniq

# should get results along the lines of:
# ["mt918sz0497", 1],
#  ["gw973nt8759", 5],
#  ["bd518kz0207", 5],
#  ...snip...
# ]
```

## clean up any zip files that remain

```ruby
zm_druid_version_zips = druid_versions.map do |druid, version|
  Replication::DruidVersionZip.new(druid, version, PreservedObject.find_by!(druid:).send(:moab_replication_storage_location))
end

# should get results like:
# [#<Replication::DruidVersionZip:0x00007fde45835470
#   @druid=#<DruidTools::Druid:0x00007fde458353a8 @base="/pres-01/sdr2objects", @druid="druid:mt918sz0497">,
#   @storage_location="/pres-01/sdr2objects",
#   @version=1>,
#  #<Replication::DruidVersionZip:0x00007fde458307e0
#   @druid=#<DruidTools::Druid:0x00007fde45830790 @base="/pres-03/sdr2objects", @druid="druid:gw973nt8759">,
#   @storage_location="/pres-03/sdr2objects",
#   @version=5>,
#   ...snip...
# ]

bad_druid_version_zips = zm_druid_version_zips.map do |dvz|
  if File.exist?(dvz.file_path)
    if dvz.send(:zip_size_ok?)
      puts "ok: zip exists at #{dvz.file_path}, but size is ok"
      nil
    else
      puts "ERROR: zip exists at #{dvz.file_path} but is smaller than moab version"
      dvz
    end
  else
    puts "ok: no cached zip exists at #{dvz.file_path}"
    nil
  end
end.compact ; nil

# results like e.g.:
# ok: no cached zip exists at /sdr-transfers/mt/918/sz/0497/mt918sz0497.v0001.zip
# ok: zip exists at /sdr-transfers/gw/973/nt/8759/gw973nt8759.v0005.zip, but size is ok
# ERROR: zip exists at /sdr-transfers/bd/518/kz/0207/bd518kz0207.v0005.zip but is smaller than moab version
# ...snip...

# it's possible that not all entries in the failure queue will have bad zips sticking around:  for example, ZipmakerJob might've detected the
# moab was unreadable before trying to create the zip, the zip may have already aged out of temp space if the failed job is old enough, etc.

# it's also possible that not everything in that list will fail the size spot check, though delivery may be failing if the md5 sidecar file is missing.  we'll just delete all the resulting zip files, and re-replicate the druid versions in question.

# use DruidVersionZip#cleanup_zip_parts! to handle the cleanup for us
bad_druid_version_zips.each { |bad_dvz| bad_dvz.send(:cleanup_zip_parts!) }



# now it should be fine to retry everything in queue.
# re-running the above `bad_druid_version_zips = zm_druid_version_zips.map do |dvz|...` code should result in an empty bad_druid_version_zips, since the cleanup loop should've removed any busted zip files.
```

## clean up any database records from the failed replication attempts

```ruby
druid_versions.each do |druid, version|
  Replication::FailureRemediator.prune_replication_failures(druid:, version:, verify_expiration: false).each do |zmv_version, endpoint_name|
    puts "pruned zipped moab version #{zmv_version} on #{endpoint_name}"
  end
end

# produces e.g.
# Replication failure error(s) found with mt918sz0497 (v1): [{zip_parts_not_created: "1 on gcp_s3_south_1: no zip_parts exist yet for this ZippedMoabVersion"}]
# Destroying zip parts ([]) and zipped moab version (44404672)
# pruned zipped moab version 1 on gcp_s3_south_1
# Replication failure error(s) found with gw973nt8759 (v5): [{zip_parts_not_all_replicated: "5 on aws_s3_west_2: not all ZippedMoabVersion parts are replicated yet: [#<ZipPart id: 275312439, size: 54067, zipped_moab_version_id: 44489533, created_at: \"2025-06-05 10:56:32.152340000 +0000\", updated_at: \"2025-06-05 10:56:32.152340000 +0000\", md5: \"5a7eb13be9ee4933a8082ab3612154e3\", create_info: \"{zip_cmd: \\\"zip -r0X -s 10g /sdr-transfers/gw/973/n...\", parts_count: 1, suffix: \".zip\", status: \"unreplicated\", last_existence_check: nil, last_checksum_validation: nil>]"}, {zip_part_not_found: "replicated part not found on aws_s3_west_2: gw/973/nt/8759/gw973nt8759.v0005.zip was not found on sul-sdr-aws-us-west-2-archive"}]
# Destroying zip parts ([275312439]) and zipped moab version (44489533)
# ...snip...
```

## Re-trigger replication on the affected druids

```ruby
druids = druid_versions.map(&:first).uniq

# e.g.
# ["mt918sz0497", "gw973nt8759", ...]

druids.each { |druid| PreservedObject.find_by!(druid:).create_zipped_moab_versions! }

# e.g.
# acquired lock on lock:Replication::ZipmakerJob-mt918sz0497;1 (none existed)
# Enqueued Replication::ZipmakerJob (Job ID: 255d0e73-f186-478d-9960-6ad2bcfce0e4) to Sidekiq(zipmaker) with arguments: "mt918sz0497", 1, "/pres-01/sdr2objects"
# acquired lock on lock:Replication::ZipmakerJob-gw973nt8759;5 (none existed)
# Enqueued Replication::ZipmakerJob (Job ID: 795d22a9-8d67-48ac-943d-3424fa2f19ad) to Sidekiq(zipmaker) with arguments: "gw973nt8759", 5, "/pres-03/sdr2objects"
```