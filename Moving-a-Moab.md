## Moving Moabs

Sometimes it's necessary to move Moabs from one storage root to another, either in bulk as part of a storage hardware migration, or manually for a small number, as when an existing Moab might get too much additional content for the storage root it's currently on.

There are rake tasks and documentation to support the bulk migration scenario.  See the [migration issue template](.github/ISSUE_TEMPLATE/storage-migration-checklist.md).

When the need for moving a single Moab arises, the repository manager or a developer should:
1. [on the file system] Move the Moab to a storage root with enough space
1. [from pres cat VM rails console] Update prescat with the new location
1. Accession the additional content to be preserved

Updating Preservation Catalog to reflect the Moab's new location can be done using Rails console, like so:
```ruby
target_storage_root = MoabStorageRoot.find_by!(name: '/services-disk-with-lots-of-free-space')
moab_rec = MoabRecord.by_druid('ab123cd4567')
moab_rec.migrate_moab(target_storage_root).save! # save! is important.  migrate_moab doesn't save automatically, to allow building larger transactions.
```
Under the assumption that the contents of the Moab were written anew in the target location, `#migrate_moab` will clear all audit timestamps related to the state of the Moab on our disks, along with `status_details`.  `status` will similarly be re-set to `validity_unknown`, and a checksum validation job will automatically be queued for the Moab.
