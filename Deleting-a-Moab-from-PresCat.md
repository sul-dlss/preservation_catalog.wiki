_NOTE: this procedure has not been run through exactly as-is since it was updated in **Jan 2026**. Please go through it extra carefully, and **update this doc as needed** if it diverges from reality. You may or may not want to remove this admonishment once you do._

# This Is Meant To Be Hard

There isn't an easy way to do this, by design. Deletions are rare.

There is a document on Consul about this: https://consul.stanford.edu/spaces/SDRdocs/pages/158250360/Expunge+content+from+SDR

⚠️ _**IMPORTANT**: Read the above document thoroughly!  In particular, note that there is a whole approval procedure, which to start requires that you "Provide a written formal request specifying the collection(s), DRUID(s) and file(s) in question, and the rationale for the request to expunge to" the AUL.  You must also notify a number of other people, and ultimately, approval from the University Librarian is required to proceed with deletion from prod!  An engineer doing this should likely be doing so at the request of e.g. a repository manager who has already gotten the ball rolling on the policy side._

If you've read the Consul doc, and you're working with the repository manager, the technical procedure follows...

## Expunge the content of the Moab from on prem storage

You will need to do this from a preservation_robots VM, as they are the only machines with read/write access to preservation storage roots (preservation_catalog mounts the storage roots read-only).

Note that typically this will require making a single version stub Moab, _not_ completely deleting the Moab from the file system.

Slightly more detail here: https://consul.stanford.edu/spaces/SDRdocs/pages/158250360/Expunge+content+from+SDR#ExpungecontentfromSDR-RemovalfromPreservationCore

For more detail, consult the repository manager, who may have scripts/procedures for helping with this.

❗️In production, it is strongly advised that you pair on this, and that the person typing talks through what they are doing as they do it, to reduce the chance of errant deletes.  There are at least cloud archives, if the local file system expungement goes awry.

## Delete the cloud archive zip files

You'll have to get temporary credentials from ops that will allow you to delete from the cloud (the regular pres cat application credentials only allow write-once for a given file).  You can provide them as Settings gem over-ride env vars when starting the Rails console.  You will need credentials (access key id and secret access key) for each cloud endpoint (e.g. AWS east, AWS west, and GCP south).

from the Rails console:

```ruby
po = PreservedObject.find_by(druid:)
po.zipped_moab_versions.find_each do |zmv|
  zmv.zip_parts.find_each do |zip_part|
    provider = Replication::ProviderFactory.create(zip_endpoint: zmv.zip_endpoint)
    s3_object = provider.bucket.object(zip_part.s3_key)
    zip_info = "#{po.druid} (#{zipped_moab_version.version}) #{zip_part.s3_key}"
    puts "Deleting: #{zip_info}"
    s3_object.delete
  end
end
```

## Delete database records for the cloud archives, and reset the remaining records to v1

from the Rails console:

```ruby
PreservedObject.transaction do
  po = PreservedObject.find_by(druid:)
  po.zipped_moab_versions.find_each do |zmv|
    zmv.zip_parts.destroy_all
  end
  po.zipped_moab_versions.destroy_all
  po.moab_record.update!(version: 1)
  po.update!(current_version: 1)
end
```

## Replicate the stub Moab to the cloud endpoints

from the Rails console:

```ruby
PreservedObject.find_by(druid:).audit_moab_version_replication!
```
