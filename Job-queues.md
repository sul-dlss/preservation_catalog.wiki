## Diagnosis
**A lengthy backlog for "validate_moab" is problematic.** This indicates that there is an issue which is blocking accessioning and should be investigated.

A lengthy backlog for other other queues is to be expected. This is because a large number of jobs may be added to the queue at the same time. (See [schedule.rb](https://github.com/sul-dlss/preservation_catalog/blob/main/config/schedule.rb). However, Sidekiq should make steady progress on a lengthy backlog, even if completing the backlog takes multiple days.

## Sidekiq configuration
PresCat uses an approach to Sidekiq configuration that provides fine control over workers, threads, and queues:
* The number of workers for a server is specified in that server's puppet configuration.
* Each worker has its own Sidekiq configuration file, named with the number of the worker. For example, if there are 2 workers, then there will be a `sidekiq1.yml` and a `sidekiq2.yml`.
* Sidekiq configuration files are stored in shared_configs.
* Each Sidekiq configuration file specifies the number of threads and the queues that are serviced. For example:
```
---
:concurrency: 3
:queues:
  - validate_moab
```

_It should be expected to adjust Sidekiq configuration over time based on usage._
