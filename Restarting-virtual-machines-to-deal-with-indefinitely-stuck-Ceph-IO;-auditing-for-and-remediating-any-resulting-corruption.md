_WIP_

* how to tell whether this is necessary
  * legitimately large objects vs 15 minute stall/traffic jam vs something more permanent-seeming
* things to try first
  * MDS failover
  * killing Resque worker processes for stuck jobs


1. _warn #dlss-aaas that things are stuck (if they didn't already raise the issue)_
1. _graceful shutdown of resque pool master (likely pres robots, maybe also pres cat)_
1. _termination of stuck worker processes (maybe pres robots, maybe pres cat -- either way, note stuck druids and age of hung jobs)_
1. _all clear to ops to reboot (likely just pres robots VM, maybe also pres cat VMs, **but not the redis VM**)_
1. _ops indicates VM reboot(s) complete_
1. _bring back pres cat workers, let them work off any backlog_
1. _bring back pres robots workers, let them work off any backlog_
1. _keep an eye on argo wf grid_
1. _all clear (for now) to `#dlss-aaas`_
1. _checksum validation audits and replication audits for stuff accessioned within a day before the first reboot through the day after the last reboot, if there were multiple reboots within a few days before auditing was done_