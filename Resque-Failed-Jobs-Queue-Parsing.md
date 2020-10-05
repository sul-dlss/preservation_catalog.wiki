From John:

>if you want a more searchable ruby data structure/text dump of the zipmaker errors, here's the little script i've used to capture them a couple times, based on reading some resque docs and source code after migration #2, when we started seeing the ceph file read issues:

>(runnable from any pres cat rails console.  should give you a list of hashes.)

```ruby
max_failures_to_dump = 2000
failure_queue_name = 'zipmaker_failed'
puts 'not showing all failures!' unless Resque::Failure.count(failure_queue_name) < max_failures_to_dump
zipmaker_failures = Resque::Failure.all(0, max_failures_to_dump, failure_queue_name).map do |failure|
  {
    failed_at: failure['failed_at'],
    args: failure['payload']['args'].map { |arg| arg.slice('queue_name', 'job_class', 'arguments') },
    exception: failure['exception'],
    error: failure['error'],
    worker: failure['worker'],
    queue: failure['queue'],
  }
end
File.open(File.join(Rails.root, 'log', "zipmaker_failure_capture_#{Time.now.utc.iso8601.to_s}.log"), 'w') { |file| file.write(zipmaker_failures) }
```

>if you get rid of the exception and error fields, the output is even terser and more readable.  ultimately, args (which has the druid and version) are probably what you really care about, and maybe the failed_at date."
