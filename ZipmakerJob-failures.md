# ZipmakerJob Failures

and what to do about them

## zip size (0) is smaller than the moab version size

PreservationCatalog uses resque which does _NOT_ do automatic retries.  

1. Visit https://preservation-catalog-web-prod-01.stanford.edu/resque/failed
2. Click on 'zipmaker_failed' (https://preservation-catalog-web-prod-01.stanford.edu/resque/failed/zipmaker_failed)
3. Retry the zipmaker job via Resque GUI. Hover over a job to see a retry link towards the upper right of the individual job block.
4. Remove the failure you just retried from the failure queue in the Resque GUI asit will appear again if it fails again.  Hover over the job to see the "remove" link. You may need to refresh your page.
5. Resolve the HoneyBadger error -- it will appear again if it fails again.
