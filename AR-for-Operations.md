# ActiveRecord Usage for Operations
As an ORM for the Preservation Catalog's underlying Postgres SQL database, ActiveRecord combined with the Rails Console gives us a way to access and modify behavior on the active production services. 

## Launching Rails Console
After SSH into the production VM, launch the console 
```sh
cd preservation_catalog/current/
bundle exec rails console production
```

## Send `ZipMaker` on Non Replicated Druids
From @julianmorley's request in Slack about how to do the following, 

 > sending zipmaker only druids that prescat doesn't think are replicated to us-west-2, limited to druids < 10G, limit 10K druids

The SQL for selecting the druids that meet this condition:

```sql
SELECT  "complete_moabs".* 
FROM "complete_moabs" 
WHERE ("complete_moabs"."id" NOT IN (
          SELECT "zipped_moab_versions"."complete_moab_id" 
          FROM "zipped_moab_versions" 
          WHERE "zipped_moab_versions"."zip_endpoint_id" = 1)) 
AND (size < 10000000000) 
LIMIT 10000
```
Was generated as part of the following code that can pasted and run in the rails console:

```ruby
moab_size_limit = 10_000_000_000
result_limit = 10_000
CompleteMoab.where.not(
  id: ZipEndpoint.find_by!(endpoint_name: 'aws_s3_west_2').zipped_moab_versions.select(:complete_moab_id)
).where("size < ?", moab_size_limit).limit(result_limit).find_each(&:create_zipped_moab_versions!)
```

Here is @jmartin-su's explanation on what is happening using the ActiveRecord the `create_zipped_moab_versions!` call in the ruby code above will create the `ZippedMoabVersion` records in the DB that will represent the things we're shipping off to the cloud.  a hook on the `ZippedMoabVersion` model will then initiate the replication process by invoking the zip maker job.