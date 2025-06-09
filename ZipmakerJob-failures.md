The below code can help to safely automate cleanup of failed `ZipmakerJob`s.  Since `ZipmakerJob` (via `DruidVersionZip`) attempts to delete any bad zip files it creates, this should rarely be necessary.  But some cases may require manual attention:
* the cleanup failed (e.g. the delete command for the bad zip file failed for some reason)
* the `zip` command silently failed without raising an error.  In this case, `ZipmakerJob` detects an incomplete zip, alerts Honeybadger about the problem, exits in a way that Sidekiq does not interpret as failure, and (of course) does not trigger the rest of the replication pipeline to proceed for the druid version.

If one of these scenarios is at hand, and the zip file hasn't aged out of temp space, some manual cleanup may be needed.

We'll want a list of druid versions that are affected.  This will allow us to clean up the bad zip files, along with any database records from the botched replication attempt.  Then we can re-trigger replication on the druids in question.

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
# it's possible that not all entries in the failure queue will have bad zips sticking around:  for example, ZipmakerJob might've detected the moab
# was unreadable before trying to create the zip, the zip may have already aged out of temp space if the failed job is old enough, etc.

# use DruidVersionZip#cleanup_zip_parts! to handle the cleanup for us
bad_druid_version_zips.each { |bad_dvz| bad_dvz.send(:cleanup_zip_parts!) }

# now it should be fine to retry everything in queue.
# re-running the above `bad_druid_version_zips = zm_druid_version_zips.map do |dvz|...` code should result in an empty bad_druid_version_zips, since the cleanup loop should've removed any busted zip files.
```