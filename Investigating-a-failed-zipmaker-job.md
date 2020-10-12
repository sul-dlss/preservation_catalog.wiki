# Investigating `zipmaker` failures

There are two broad categories of failed `ZipmakerJob`:  those that need to have a bad zip file cleaned up before retry, and those that can be retried without further cleanup.

Examples of each type below, with remediation steps for the first category.  When in doubt, treat it as if it might need cleanup, and look to see if there's a zip file (and possibly a companion `.md5`) present.

Hopefully this won't be the case, but if there are too many `zipmaker` failures to easily investigate each one manually (e.g. by `ls`ing the appropriate druid tree in the zip temp space), you can find some code in this issue comment for listing all of the bad zip files (i.e. ones that are smaller than the Moab version meant for archiving) that might exist for the `zipmaker` failure queue:  https://github.com/sul-dlss/preservation_catalog/issues/1638#issuecomment-704028901

If you're unsure of how to proceed after reading this wiki entry, feel free to file an issue (labeled [`replication_failure`](https://github.com/sul-dlss/preservation_catalog/issues?q=is%3Aissue+is%3Aopen+label%3Areplication_failure)), and/or ask for help in the `#dlss-preservation-dev` slack channel.

## Failure type: _requires cleanup_ of bad zip _before_ retry

### what to cleanup

In cases like this, it's very likely that an incomplete or otherwise corrupt zip file will have been created.  If you retry the job without doing any cleanup, `ZipmakerJob` may attempt to deliver the incomplete zip file (thus archiving incomplete or corrupted data for a druid version).  To prevent this, clean out the zip file (and associated `.md5` file if any) from the zip temp directory (presently `/sdr-transfers`, but see shared_configs to confirm).

For example, if there there was a failure to create a zip file for version 1 of `tr680fc9485`, and that failure was detected by a non-zero exit of the zip binary or a failure of the size check on the generated zip file, you'd want to delete:
1. `/sdr-transfers/tr/680/fc/9485/tr680fc9485.v0001.zip`
1. `/sdr-transfers/tr/680/fc/9485/tr680fc9485.v0001.zip.md5` (if present)

Once you've deleted the zip file for the druid version, and any associated `.md5` file, you can retry the failed Resque job.  Once you've retried the job, you can remove the entry from the failure queue (if the retry fails, another entry will land on the failure queue anew).

Note that a Moab version may be segmented into a multi-part zip if its over a certain size (10 GB at the time of this writing).  In such cases the zip will be a set of files named like `tr680fc9485.v0001.z00`, `tr680fc9485.v0001.z01`, ..., `tr680fc9485.v0001.zip` (each a <= 10 GB chunk, or whatever the threshold is).

### scenario: size check fails after zip binary finishes (without zip binary indicating error)

#### example HB alert

```
RuntimeError: zip size (25428898) is smaller than the moab version size (97217339)! zipmaker failure  zip warning: name not matched: gv413jf8907/v0001/manifests/versionAdditions.xml
  zip warning: name not matched: gv413jf8907/v0001/data/content/36105070178350-gb-jp2.zip
  adding: gv413jf8907/v0001/ (stored 0%)
  adding: gv413jf8907/v0001/manifests/ (stored 0%)
  adding: gv413jf8907/v0001/manifests/signatureCatalog.xml (stored 0%)
  adding: gv413jf8907/v0001/manifests/manifestInventory.xml (stored 0%)
  adding: gv413jf8907/v0001/manifests/fileInventoryDifference.xml (stored 0%)
  adding: gv413jf8907/v0001/manifests/versionInventory.xml (stored 0%)
  adding: gv413jf8907/v0001/data/ (stored 0%)
  adding: gv413jf8907/v0001/data/content/ (stored 0%)
  adding: gv413jf8907/v0001/data/content/checksum.md5 (stored 0%)
  adding: gv413jf8907/v0001/data/content/STANFORD_36105070178350.xml (stored 0%)
  adding: gv413jf8907/v0001/data/content/36105070178350-gb-hocr.zip (stored 0%)
  adding: gv413jf8907/v0001/data/content/36105070178350-gb-txt.zip (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/ (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/contentMetadata.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/identityMetadata.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/descMetadata.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/relationshipMetadata.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/workflows.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/provenanceMetadata.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/rightsMetadata.xml (stored 0%)
  adding: gv413jf8907/v0001/data/metadata/versionMetadata.xml (stored 0%)

druid_version_zip.rb 40 create_zip!(...)
[PROJECT_ROOT]/app/models/druid_version_zip.rb:40:in `create_zip!'

38     raise "zipmaker failure #{combined}" unless status.success?
39     unless zip_size_ok?
40       raise "zip size (#{total_part_size}) is smaller than the moab version size (#{moab_version_size})! zipmaker failure #{combined}"
41     end
```

#### example job failure

_i didn't have an example of this sort of failure handy in resque console when writing this wiki entry, so you'll have to go on the honeybadger alert for now, sorry_

### scenario: zip binary exits with non-zero status

#### example HB alert

https://app.honeybadger.io/projects/54415/faults/65917465/08d712da-0ac3-11eb-8039-3ffb7818be9e#notice-trace

```
RuntimeError: zipmaker failure   adding: tr680fc9485/v0001/ (stored 0%)
  adding: tr680fc9485/v0001/manifests/ (stored 0%)
  adding: tr680fc9485/v0001/manifests/versionAdditions.xml (stored 0%)
  adding: tr680fc9485/v0001/manifests/signatureCatalog.xml (stored 0%)
  adding: tr680fc9485/v0001/manifests/manifestInventory.xml (stored 0%)
  adding: tr680fc9485/v0001/manifests/fileInventoryDifference.xml (stored 0%)
  adding: tr680fc9485/v0001/manifests/versionInventory.xml (stored 0%)
  adding: tr680fc9485/v0001/data/ (stored 0%)
  adding: tr680fc9485/v0001/data/content/ (stored 0%)
  adding: tr680fc9485/v0001/data/content/STANFORD_36105112103168.xml
zip warning: Permission denied
  zip warning: could not open for reading: tr680fc9485/v0001/data/content/STANFORD_36105112103168.xml
  adding: tr680fc9485/v0001/data/content/36105112103168-gb-txt.zip (stored 0%)
  adding: tr680fc9485/v0001/data/content/36105112103168-gb-jp2.zip (stored 0%)
  adding: tr680fc9485/v0001/data/content/checksum.md5 (stored 0%)
  adding: tr680fc9485/v0001/data/content/36105112103168-gb-hocr.zip (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/ (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/contentMetadata.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/identityMetadata.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/descMetadata.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/relationshipMetadata.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/workflows.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/provenanceMetadata.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/rightsMetadata.xml (stored 0%)
  adding: tr680fc9485/v0001/data/metadata/versionMetadata.xml (stored 0%)

zip warning: Not all files were readable
  files/entries read:  22 (48M bytes)  skipped:  1 (273K bytes)
    druid_version_zip.rb 38 create_zip!(...)
    [PROJECT_ROOT]/app/models/druid_version_zip.rb:38:in `create_zip!'

    36     ensure_zip_directory!
    37     combined, status = Open3.capture2e(zip_command, chdir: work_dir.to_s)
    38     raise "zipmaker failure #{combined}" unless status.success?
    39     unless zip_size_ok?
    40       raise "zip size (#{total_part_size}) is smaller than the moab version size (#{moab_version_size})! zipmaker failure #{combined}"
```

#### example job failure

```
Worker
    preservation-catalog-prod-04.stanford.edu:2518 on zipmaker at 1 day ago
    Retry or Remove
Class
    ZipmakerJob (via ActiveJob) 
Arguments

    ---
    job_class: ZipmakerJob
    job_id: ff45d563-aed8-4fd4-a55e-1631dc15fdbe
    provider_job_id:
    queue_name: zipmaker
    priority:
    arguments:
    - tr680fc9485
    - 1
    - "/pres-03/sdr2objects"
    executions: 0
    exception_executions: {}
    locale: en
    timezone: UTC
    enqueued_at: '2020-10-10T06:37:03Z'

Exception
    RuntimeError
Error
    zipmaker failure adding: tr680fc9485/v0001/ (stored 0%) adding: tr680fc9485/v0001/manifests/ (stored 0%) adding: tr680fc9485/v0001/manifests/versionAdditions.xml (stored 0%) adding: tr680fc9485/v0001/manifests/signatureCatalog.xml (stored 0%) adding: tr680fc9485/v0001/manifests/manifestInventory.xml (stored 0%) adding: tr680fc9485/v0001/manifests/fileInventoryDifference.xml (stored 0%) adding: tr680fc9485/v0001/manifests/versionInventory.xml (stored 0%) adding: tr680fc9485/v0001/data/ (stored 0%) adding: tr680fc9485/v0001/data/content/ (stored 0%) adding: tr680fc9485/v0001/data/content/STANFORD_36105112103168.xml zip warning: Permission denied zip warning: could not open for reading: tr680fc9485/v0001/data/content/STANFORD_36105112103168.xml adding: tr680fc9485/v0001/data/content/36105112103168-gb-txt.zip (stored 0%) adding: tr680fc9485/v0001/data/content/36105112103168-gb-jp2.zip (stored 0%) adding: tr680fc9485/v0001/data/content/checksum.md5 (stored 0%) adding: tr680fc9485/v0001/data/content/36105112103168-gb-hocr.zip (stored 0%) adding: tr680fc9485/v0001/data/metadata/ (stored 0%) adding: tr680fc9485/v0001/data/metadata/contentMetadata.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/identityMetadata.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/descMetadata.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/relationshipMetadata.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/workflows.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/provenanceMetadata.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/rightsMetadata.xml (stored 0%) adding: tr680fc9485/v0001/data/metadata/versionMetadata.xml (stored 0%) zip warning: Not all files were readable files/entries read: 22 (48M bytes) skipped: 1 (273K bytes) 
```


## Failure type: retriable without cleanup

Failures that don't leave a bad zip file can be retried with no cleanup beforehand.  Once you've retried the failed Resque job, you can remove the entry from the failure queue (if the retry fails, another entry will land on the failure queue anew).

### scenario: readability check before zip creation fails

#### example HB alert

https://app.honeybadger.io/projects/54415/faults/68616312/fc7b832c-0c11-11eb-9730-6dacb8be7f47?page=0

```
Errno::EACCES: Permission denied @ rb_file_s_stat - /pres-03/sdr2objects/wc/620/hc/0888/wc620hc0888/v0001/data/metadata/contentMetadata.xml

druid_version_zip.rb 150 stat(...)
[PROJECT_ROOT]/app/models/druid_version_zip.rb:150:in `stat'

148   # @raise [Errno::EACCES, Errno::EIO, Errno::ENOENT, Errno::ESTALE, ?] if it is not possible to stat one or more files in the Moab
149   def check_moab_version_readability!
150     moab_version_files.map { |f| File.stat(f) }
151   end
```

The failure on `check_moab_version_readability!` indicates that `ZipmakerJob` didn't get to the point of trying to create a zip file, thus leaving no bad data to clean up.  Once you've retried the job, you can remove the entry from the failure queue (if the retry fails, a new entry will land on the failure queue).

#### example job failure

```
Worker
    preservation-catalog-prod-03.stanford.edu:28526 on zipmaker at 1 day ago
    Retry or Remove
Class
    ZipmakerJob (via ActiveJob) 
Arguments

    ---
    job_class: ZipmakerJob
    job_id: a308ce7b-6e78-4224-8e38-77a69817a7c3
    provider_job_id:
    queue_name: zipmaker
    priority:
    arguments:
    - nf786qm5256
    - 1
    - "/pres-03/sdr2objects"
    executions: 0
    exception_executions: {}
    locale: en
    timezone: UTC
    enqueued_at: '2020-10-10T09:33:02Z'

Exception
    Errno::EACCES
Error
    Permission denied @ rb_file_s_stat - /pres-03/sdr2objects/nf/786/qm/5256/nf786qm5256/v0001/manifests/versionAdditions.xml
```
