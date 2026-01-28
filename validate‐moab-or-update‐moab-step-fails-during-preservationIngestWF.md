**Note**: this remediation involves working with the preservation-robots server rather than prescat but it is documented in the prescat wiki because

1. the issue happens at the point where a moab is created and handed off for prescat to pick up
2. there's no wiki for preservation robots and it seems easier to put the document here for now

## Description of the issue

The `validate-moab` step stops at an error because one or more files in the most recent version folder in the moab do not match the checksums on the moab manifest. The error will look something like this:

> "Problem with Moab validation run on preservation-catalog-prod-03.stanford.edu: [{"druid:gp362tm4122-v0001: version_additions: file_differences"=>{"digital_object_id"=>"druid:gp362tm4122|", "difference_count"=>1, "basis"=>"v1", "other"=>"/pres-03/sdr2objects/gp/362/tm/4122/gp362tm4122/v0001/data/content|/pres-03/sdr2objects/gp/362/tm/4122/gp362tm4122/v0001/data/metadata", "report_datetime"=>"2021-12-09T05:55:51Z", "group_differences"=>{"content"=>{"group_id"=>"content", "difference_count"=>1, "identical"=>4, "modified"=>1, "subsets"=>{"modified"=>{"change"=>"modified", "count"=>1, "files"=>{0=>{"change"=>"modified", "basis_path"=>"36105062472159-gb-jp2.zip", "other_path"=>"same", "signatures"=>{0=>{"size"=>376008908, "md5"=>"136e0ba1ad9aa1a3755a6a93fc389f0e", "sha1"=>"7098f91cec01490451398be324a2430256fb9be1", "sha256"=>"5737e26ab4c87dc347762d58aed5c0e3c8d347e1c6ab71e197e1d555baeacdc3"}, 1=>{"size"=>376008908, "md5"=>"8fe5db9211ea97dcbb05020afb316f06", "sha1"=>nil, "sha256"=>nil}}}}}}}, "metadata"=>{"group_id"=>"metadata", "difference_count"=>0, "identical"=>7}}}}]"

Or, the `update-moab` step fails before validation is even reached:

> `update-moab : No such file or directory @ rb_sysopen - /pres-04/sdr2objects/rg/547/tw/2936/rg547tw2936/v0001/manifests/versionInventory.xml`

The problem here is that one or more of the files has been corrupted while being copied into the new moab version for that druid. When this has happened, it has corresponded to an issue with Ceph that required Ops to reboot one or more preservation-related servers.

### Context: How a moab is made and updated

Remediating this issue requires cleaning up (deleting) some files from the preservation storage system, so it's worth reviewing how the files got there. The `preservationIngestWF` does the following to create a Moab:

- `transfer-object`: copies the files to be stored in the latest version of a druid from the `/dor/export/{druid}` folder in common-accessioning to the a `deposit` folder on the appropriate preservation mount (e.g. `/pres-##/deposit/{druid}`). The files in this folder are structured according to the BagIt specification.

- `validate-bag`: runs BagIt validation to make sure that all files in the bag were copied correctly

- `update-moab`: transforms the data contained in the bag (including some of the checksum info in the manifests) into the next moab version of the druid. At this point, data is copied from `/pres-##/deposit/{druid}` to the new version folder for the Moab following this pattern `/pres-##/sdr2objects/{druidtree}/{druid}/v####`.

- `validate-moab`: validates that the files copied into the new Moab version at `/pres-##/sdr2objects/{druidtree}/{druid}/v####` are valid using the checksums in the Moab manifests. This actually hands off to preservation_catalog for the validation, to confirm that the file is readable by a client other than the one that wrote it, since there can be some latency before the underlying storage (Ceph, as of Jan 2026) flushes its on-VM write cache to the storage pool. The preservation_catalog worker that picks up this job from the API call will mark the workflow step complete or failed as needed.

- `update-catalog`: sends a message to preservation_catalog informing that it should update its DB to account for the new version, and mark it as having just passed checksum validation (since each version has successively passed `validate-moab`, and the Moab would not be versionable if it were failing scheduled checksum validation, because dor-services-app blocks versioning on preservation_catalog having `ok` status for the druid's Moab).

- `complete-ingest`: the deposit folder is cleaned up (`/pres-##/deposit/{druid}`).

## Remediation

### Remediating a single Moab

What this means is that when `update-moab` or `validate-moab` fails, it's because some files were corrupted when the new moab version was created. The corruption could be to one or more of the content files, the metadata files, or the manifest files.  Or, files could fail to copy from the deposit area, or to be readable in the new Moab version. Unfortunately, the deposit folder bag is sometimes also corrupted (and may be the source of the problem updating the Moab).  This should be very rare, but can happen when there are transient but unrecoverable connection blips for the networked file systems involved in preservation ingest and storage, for example.

Since the Moab is not valid and you can't necessarily trust the files in the bag either, remediating this issue means re-running the whole `preservationIngestWF` from the start, to re-copy the files from the `/dor/export/{druid}` folder, which should have been unaffected by any blips in the preservation file systems.

To do this, you first need to remove the invalid Moab version folder that failed the `update-moab` step:

1. ssh into the `preservation-robots` VM. You have to use this server because it mounts the preservation system read-write. You can't use preservation_catalog because the mounts are read-only.

2. cd into the Moab folder for the affected druid, for example 
`cd /pres-0X/sdr2objects/yy/889/cc/1416/yy889cc1416/`

3. Delete the folder for the invalid Moab version. Be careful not to delete the whole Moab, just the one (the most recent) version that failed validation. This is a risky operation since it's just you typing `rm` commands, but there may not be a way to make it safer without updating the pres-robots code to handle this type of failure in a different way.  
<br>E.g., if the failure happens when accessioning initially, the `v0001` folder is the one to delete. But if the version that failed at `update-moab` was version 3, then you'd remove only the `v0003` folder. The earlier version folders should be fine because that data was at rest when the problem occurred and should not have been corrupted. Only the in-flight data should be at risk during the `update-moab` step.

4. Once the Moab version has been cleaned up, SSH to a dor-services-app VM, and pull up a Rails console to re-run `preservationIngestWF` from the beginning, by re-setting all steps to `waiting` and then running the workflow again. `transfer-object` will re-copy the data from `/dor/export/{druid}` and, assuming that data is still valid, the workflow should complete on its own.
  * You can use an update statement like: `WorkflowStep.where(druid: druid, workflow: 'preservationIngestWF', version: version).update_all(status: 'waiting')` (where `druid` is the prefixed druid, and `version` is the version being remediated for the mid-ingest error)
  * Once you've run the database update, you'll need to get the workflow started.  The easiest way to do this is to pull up the druid in Argo, confirm that the `start-ingest` step of `preservationIngestWF` is `waiting`, and then hit "Set to completed" on that `start-ingest` step.  The `start-ingest` step is a no-op triggered when `accessionWF` hands off to `preservationIngestWF`, and marking it `completed` will kick off the rest of the workflow.  To do this programmatically, see the code in the [`workflow:step` rake task](https://github.com/sul-dlss/dor-services-app/blob/main/lib/tasks/workflow.rake) in the dor-services-app codebase.

5. To be extra safe, you may want to run a preservation audit on the druid rather than wait for the automated check to run in 90 days. But if it passed the whole `preservationIngestWF` cleanly the second time, it should be as valid as any other newly-accessioned data.  To do so, pull up a Rails console on a preservation_catalog VM, and run `MoabRecord.by_druid(druid).validate_checksums!`, where druid is the _unprefixed_ ("bare") druid, unlike on dor-services-app.  This will queue a checksum validation job.  If there is no backlog of checksum validation jobs, it should get worked immediately.  If an error is detected, a Honeybadger alert will be fired, , and the status will be updated in pres cat's DB, which will also surface the issue on the pres cat dashboard.

### Remediating numerous Moabs in bulk _[WIP, still needs some proof-reading]_

⚠️ _You should pair with someone when doing this, as a it's good to have someone watching over your shoulder when deleting content from the preservation system.  You should also consider doing the following in a `screen` session, in case you lose your connection while working._

1. Go to the Argo workflow grid: https://argo.stanford.edu/report/workflow_grid
1. Scroll down to `preservationIngestWF` and click the link for the `validate-moab` errors facet: https://argo.stanford.edu/catalog?f%5Bwf_wps_ssim%5D%5B%5D=preservationIngestWF%3Avalidate-moab%3Aerror
1. Click the `Columns` button and select only the `Druid` and `Status` columns.
1. Click `Download`, giving the `.csv` a descriptive name.
1. Using your favorite approach to text wrangling: remove the header column of the CSV, turn the `v1 In accessioning ...` style strings in the second column into `v0001` style Moab directory style strings (using e.g. `sed`, multi-selection and edit in your favorite text editor, etc).  Confirm that the file you saved uses Unix-style line breaks (you might get Mac style line breaks if you used Excel on Mac to do your text wrangling)!  `dos2unix` can fix your line break problem.  _Note: if we switch away from using Bash for the parts of this where we use Bash, we can probably be less particular about some of this CSV generation_
1. **Script for removing only specified Moab versions from preservation storage**
```sh
#!/bin/bash

druid_list=$1

while read line 
do
        druid=$(echo "$line" | cut -d ',' -f1) 
        version=$(echo "$line" | cut -d ',' -f2) 
        druid_tree=$(echo "$druid" | sed -r 's/([0-9])([a-zA-Z])/\1\/\2/g; s/([a-zA-Z])([0-9])/\1\/\2/g')

        echo "$druid,$druid_tree,$version" 

        max_moab_version_path=$(find /pres-0*/sdr2objects/"$druid_tree/$druid" -mindepth 1 -maxdepth 1 -type d | sort | tail -n 1)
        max_moab_version=$(echo "$max_moab_version_path" | cut -d '/' -f9)

        if [ "$max_moab_version" == "$version" ]
        then
                echo "versions match"
                rm -rv "$max_moab_version_path"

        else
                echo "version mismatch, quitting"
                exit
        fi

done < "$druid_list"
```
1. **Resetting/rewinding `preservationIngestWF` for the druid versions from the report**
_TODO: add the line of code for getting `druid_list` from your report_
```ruby
RabbitFactory.start_global

druid_versions.each do |druid_version|
  druid = druid_version[0]
  version = druid_version[1]
  query = WorkflowStep.where(druid: druid, workflow: 'preservationIngestWF', version: version)
  # puts query.order(:druid, :workflow, :process).pluck(:druid, :workflow, :process, :status, :version)
  query.update_all(status: 'waiting')
  step = WorkflowStep.find_by(
      druid: druid,
      workflow: 'preservationIngestWF',
      process: 'start-ingest',
      version: version
    )
  step.update(status: 'completed')
  next_step = WorkflowStep.find_by(
      druid: druid,
      workflow: 'preservationIngestWF',
      process: 'transfer-object',
      version: version
    )
  NextStepService.enqueue_next_steps(step: next_step)
  SendUpdateMessage.publish(step: step)
end
```
1. _watching for issues/running audits_