# Diagnosis

## Very deep queues
**A lengthy backlog for "validate_moab" or "replication" is problematic.** This may indicate that there is an issue which is blocking accessioning and should be investigated. It may just also be a symptom of a large burst of accessioning activity, or of large content (e.g. video) being accessioned.

**A lengthy backlog for other other queues is to be expected.** This is because a large number of jobs may be added to the queue at the same time. (See [schedule.rb](https://github.com/sul-dlss/preservation_catalog/blob/main/config/schedule.rb)). However, Sidekiq should make steady progress on a lengthy backlog, even if completing the backlog takes multiple days.

## Jobs are getting errors that seem impossible, given the current state of the code

Go to the worker VMs, and run `ps -ef | grep kiq`.  If you notice any stale worker management processes, kill them so that only current code is executing.  Deployments, on rare occasion, are unsuccessful at rotating old worker processes for new ones, and the old worker processes with out of date code will pick up jobs.
