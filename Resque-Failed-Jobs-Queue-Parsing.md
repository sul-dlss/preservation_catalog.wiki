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