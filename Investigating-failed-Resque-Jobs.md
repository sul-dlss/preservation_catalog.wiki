# What to do if there are failed Resque Jobs?

Any job should be safe to retry, at which point, you can discard the original failed job entry.  If the job fails again, a new entry will get thrown onto the failure queue.

If a retried job looks like it will continue to fail, read on for some helpful investigation code...

## HoneyBadger Mining

The prescat dashboard reports errors, but doesn't currently allow you to identify the relevant Druids for those errors. However you can use HoneyBadger's *export* feature to isolate a given set of errors. The first step is to find the error in HoneyBadger, and the click on *export* which will send a download URL to your email address. The data is in JSONL format (line-oriented-JSON) where each line is a valid JSON object. You can use your favorite scripting language or [jq](https://stedolan.github.io/jq/) to extract the Druids.

```sh
jq -r .message 54415-da6b15c3-ca6a-401e-b198-654f8497620e.jsonl
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/ct/037/py/6297/ct037py6297/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/ct/016/xw/7233/ct016xw7233/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/cs/694/fg/3382/cs694fg3382/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/cs/946/tq/9012/cs946tq9012/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/cs/914/gs/0092/cs914gs0092/v0001
```

or if you prefer:

```sh
jq -r '.message | split("/")[-2]' 54415-da6b15c3-ca6a-401e-b198-654f8497620e.jsonl
ct037py6297
ct016xw7233
cs694fg3382
cs946tq9012
cs914gs0092
cs590gk1704
cs835qt0286
cv672sk4576
cv634yw1292
cv573mk6728
```

With a list of Druids in hand its then possible to try remediating the issue using the Rails console by. 

## Queue Parsing

If you want a more searchable ruby data structure/text dump of a failure queue's errors, here's something generalized from the little script I've used to capture them from `zipmaker`'s error queue a couple times, based on reading some resque docs and source code:

```ruby
# runnable from any pres cat rails console.  should give you a list of hashes.
def dump_and_return_failure_queue_entries(failure_queue_name, max_failures_to_dump: 2000)
  puts 'not showing all failures!' unless Resque::Failure.count(failure_queue_name) < max_failures_to_dump
  failures = Resque::Failure.all(0, max_failures_to_dump, failure_queue_name).map do |failure|
    {
      failed_at: failure['failed_at'],
      args: failure['payload']['args'].map { |arg| arg.slice('queue_name', 'job_class', 'arguments') },
      exception: failure['exception'],
      error: failure['error'],
      worker: failure['worker'],
      queue: failure['queue'],
    }
  end
  File.open(File.join(Rails.root, 'log', "#{failure_queue_name}_capture_#{Time.now.utc.iso8601.to_s}.log"), 'w') { |file| file.write(failures) }
  failures
end

# e.g. to get zipmaker failures if there are less than 2000 entries in the failure queue (hopefully!):
zipmaker_failures = dump_and_return_failure_queue_entries('zipmaker_failed')

# if you're only interested in terser output, e.g. a list of arguments for the failed jobs, you could do something like this
failure_queue_arg_lists = dump_and_return_failure_queue_entries('queue_name').map { |failure| failure[:args][0]['arguments'] }
```

see also https://github.com/resque/resque/blob/7d586a2b316859e7a97e5800b694a29cf59c471f/lib/resque/failure/redis.rb#L29-L48

## Dealing with Failed Delivery Queues

See the specific wiki page for this at https://github.com/sul-dlss/preservation_catalog/wiki/Cleaning-up-delivery-failures
 
## Dealing with `ZipmakerJob` failures

_For druids that repeatedly wind up in the `zipmaker_failed` queue, the below code can help to safely automate cleanup.  Since `ZipmakerJob` (via `DruidVersionZip`) now attempts to delete any bad zip files it creates, this should rarely be necessary.  But for cases where the cleanup failed, and the zip file hasn't aged out of temp space, some manual cleanup may be needed._

We can build on the above generalized code for wrangling failure queue info with some code for dealing with entries in `zipmaker_failed`.

```ruby
failure_queue_arg_lists = dump_and_return_failure_queue_entries('zipmaker_failed').map { |failure| failure[:args][0]['arguments'] }

zm_druid_version_zips = failure_queue_arg_lists.map { |args| DruidVersionZip.new(args[0], args[1], args[2]) } ; nil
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

see also:
* https://github.com/sul-dlss/preservation_catalog/wiki/Investigating-a-failed-zipmaker-job/6f2d65706ec1c963ecd62ee8e82ec25f54c65999
* https://github.com/sul-dlss/preservation_catalog/wiki/Cleaning-up-delivery-failures
* https://github.com/sul-dlss/preservation_catalog/issues/1638#issuecomment-704028901 _(obsolete, deleted page)_
* https://github.com/sul-dlss/preservation_catalog/issues/1648 (issues 1637 and 1642 are what made `ZipmakerJob` mindlessly retriable, which made the more complex wiki entry about investigating `ZipmakerJob` failures obsolete)
  * https://github.com/sul-dlss/preservation_catalog/issues/1637
  * https://github.com/sul-dlss/preservation_catalog/issues/1642