If you are investigating whether an object is missing archive zips for any of its versions on any of the endpoints to which it should be replicated, you can use the following code to check:
* what `ZippedMoabVersions` and `ZipParts` exist for the druid
* what state they're in according to the catalog
* whether the cloud endpoints are in fact missing anything that's listed as `unreplicated`
  * most of the below is copypasta from [`PreservationCatalog::S3Audit`](https://github.com/sul-dlss/preservation_catalog/blob/11a3d9d005021ac065b7a915a406d281223ebd68/app/lib/preservation_catalog/s3_audit.rb#L24-L32), [`PartReplicationAuditJob`](https://github.com/sul-dlss/preservation_catalog/blob/885a6a24fc4ce7571bd37974d499c4715647b5ed/app/jobs/part_replication_audit_job.rb#L14-L27), and related code, but hacked up and re-arranged with the modification that `unreplicated` parts aren't skipped.  we started packaging this up to make it less manual, but didn't have time to finish that during the last pres work cycle, see https://github.com/sul-dlss/preservation_catalog/pull/1543

If all parts are in fact replicated, you can:
* consider the issue resolved if the database reflects that
* update the database to fix the state on the parts incorrectly listed as `unreplicated`, and then consider the issue resolved.

If all parts are not replicated, you can re-push the object through replication using the instructions here:  https://github.com/sul-dlss/preservation_catalog/wiki/Fixing-an-Incomplete-Moab-Upload

### Code for investigating the state of things on the archive endpoints

```ruby
druid = 'bc123df4567'

po = PreservedObject.find_by!(druid: druid)
​
po.zipped_moab_versions.order(:version)

# a helpful query you can re-use over multiple druids, just paste the below method definition in your console session
# see https://github.com/sul-dlss/preservation_catalog/blob/master/db/README.md#view-the-zip-parts-for-a-given-druid
def zip_part_debug_info(druid)
  ZipPart.joins(
    zipped_moab_version: [:preserved_object, :zip_endpoint]
  ).where(
    preserved_objects: { druid: druid }
  ).order(
    :druid, :zip_version, :endpoint_name, :suffix # you could also provide an array of druids instead of `druid`, in which case this order will make for more readable results
  ).pluck(
    :druid, 'current_version AS highest_version', 'zipped_moab_versions.version AS zip_version', :endpoint_name, :status, :suffix, :parts_count, :size, :created_at, :updated_at
  )
end

zip_part_debug_info(druid)
# returns e.g.
# [["bc123df4567", 1, 1, "aws_s3_west_2", "unreplicated", ".z01", 2, 10737418240],
#  ["bc123df4567", 1, 1, "aws_s3_west_2", "ok", ".zip", 2, 10667110264],
#  ["bc123df4567", 1, 1, "aws_s3_east_1", "ok", ".z01", 2, 10737418240],
#  ["bc123df4567", 1, 1, "aws_s3_east_1", "ok", ".zip", 2, 10667110264],
#  ["bc123df4567", 1, 1, "ibm_us_south", "ok", ".zip", 2, 10667110264],
#  ["bc123df4567", 1, 1, "ibm_us_south", "ok", ".z01", 2, 10737418240]]


MoabReplicationAuditJob.perform_now(po) # doesn't check unreplicated parts, but will update status for anything thought to have been replicated at one point
​
po.reload # can also confirm that last_archive_audit timestamp was updated


# if there are parts that are listed as `unreplicated`, and thus parts which need manual checking that the above audit job won't do, read on...

# paste this method definition in your console session...
def druid_endpoint_replication_debug(druid, part_exist_check_version, endpoint_name)
  preserved_object = PreservedObject.find_by!(druid: druid)
  z_ep = ZipEndpoint.where(endpoint_name: endpoint_name)
  zmv_on_ep_relation = preserved_object.zipped_moab_versions.where(zip_endpoint: z_ep)
  zmv_on_ep = zmv_on_ep_relation.find_by!(version: part_exist_check_version)
  audit_class = zmv_on_ep.zip_endpoint.audit_class # could be PreservationCatalog::Aws::Audit or PreservationCatalog::Ibm::Audit, depending on endpoint type
  audit_results = AuditResults.new(druid: druid, actual_version: part_exist_check_version, moab_storage_root: zmv_on_ep.zip_endpoint, check_name: 'manual_cloud_archive_audit')
  zmv_on_ep_audit = audit_class.new(zmv_on_ep, audit_results, true) # last param specifies that parts thought to be unreplicated should get checked
  zmv_on_ep_audit.check_replicated_zipped_moab_version # run the audit
  # gets us more part-by-part detail, by calling same code used by the canned audit...
  puts "** bucket info:  #{zmv_on_ep_audit.send(:bucket).inspect}"
  zip_parts_s3_objects = zmv_on_ep.zip_parts.map { |part| zmv_on_ep_audit.send(:bucket).object(part.s3_key) }
  zip_parts_s3_objects.each { |zpart| puts "   ** part info:  Key = #{zpart.key} Found = #{zpart.exists?}" }
  # result array may include e.g. {:zip_part_not_found => "replicated part not found on aws_s3_east_1: bc/123/df/4567/bc123df4567.v0001.zip was not found on sul-sdr-aws-us-east-1-test"}
  # result array won't include entries for parts without issues (i.e. 'ok' parts that were found with the expected checksum metadata)
  [zip_parts_s3_objects, audit_results]
end

# then if you call e.g.
druid_endpoint_replication_debug('bc123df4567', 1, 'aws_s3_east_1')

# the result might look something like
#  ** bucket info:  #<Aws::S3::Bucket:0x0000000005c3b158 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0001.zip Found = true
#  => [[#<Aws::S3::Object:0x0000000005c25830
#     @bucket_name="sul-sdr-aws-us-east-1-test",
#     @client=#<Aws::S3::Client>,
#     @data=nil,
#     @key="bc/123/df/4567/bc123df4567.v0001.zip",
#     @waiter_block_warned=false>],
#   #<AuditResults:0x0000000005ca2178
#    @actual_version=1,
#    @check_name="manual_cloud_archive_audit",
#    @druid="bc123df4567",
#    @logger=nil,
#    @result_array=[],
#    @storage_area=
#     #<ZipEndpoint:0x0000000005ca23a8
#      id: 4,
#      endpoint_name: "aws_s3_east_1",
#      delivery_class: S3EastDeliveryJob,
#      endpoint_node: "us-east-1",
#      storage_location: "sul-sdr-aws-us-east-1-test",
#      created_at: Tue, 17 Sep 2019 21:30:17 UTC +00:00,
#      updated_at: Tue, 17 Sep 2019 21:30:17 UTC +00:00>>]

# you could also loop over all the expected replicated versions for a druid, one per endpoint per version, by doing something like:
(1..PreservedObject.find_by!(druid: druid).current_version).to_a.each { |version| ZipEndpoint.pluck(:endpoint_name).each { |ep_name| druid_endpoint_replication_debug(druid, version, ep_name) } }

# which would give you output like:
#  ** bucket info:  #<Aws::S3::Bucket:0x000000000443f590 @name="sul-sdr-aws-us-west-2-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-west-2", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0001.zip Found = true
#  ** bucket info:  #<Aws::S3::Bucket:0x000000000363f9b8 @name="sul-sdr-ibm-us-south-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-south", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0001.zip Found = true
#  ** bucket info:  #<Aws::S3::Bucket:0x0000000006135870 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0001.zip Found = true
#  ** bucket info:  #<Aws::S3::Bucket:0x00000000061d74e0 @name="sul-sdr-aws-us-west-2-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-west-2", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0002.zip Found = true
#  ** bucket info:  #<Aws::S3::Bucket:0x000000000608a8a8 @name="sul-sdr-ibm-us-south-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-south", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0002.zip Found = true
#  ** bucket info:  #<Aws::S3::Bucket:0x0000000005ffa0f0 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#     ** part info:  Key = bc/123/df/4567/bc123df4567.v0002.zip Found = true

# for a list of PreservedObject instances (e.g. from something like PreservedObject.where(druid: druid_list)), you could use:
preserved_objects.each { |po|
  (1..po.current_version).each { |v|
    %w[aws_s3_east_1 aws_s3_west_2 ibm_us_south].each { |ep_name|
      druid_endpoint_replication_debug(po.druid, v, ep_name)
    }
  }
}

# which would give you output like:
# ** bucket info:  #<Aws::S3::Bucket:0x00000000081f5ce0 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.z01 Found = true
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.z02 Found = true
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x0000000004da4630 @name="sul-sdr-aws-us-west-2-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-west-2", @arn=nil>
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.z01 Found = true
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.z02 Found = true
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x0000000006413b50 @name="sul-sdr-ibm-us-south-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-south", @arn=nil>
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.z01 Found = true
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.z02 Found = true
#    ** part info:  Key = qn/983/fb/8749/qn983fb8749.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x0000000004c8cec8 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#    ** part info:  Key = vb/604/zp/3555/vb604zp3555.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x0000000008bf4e58 @name="sul-sdr-aws-us-west-2-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-west-2", @arn=nil>
#    ** part info:  Key = vb/604/zp/3555/vb604zp3555.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x0000000008ad9ac8 @name="sul-sdr-ibm-us-south-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-south", @arn=nil>
#    ** part info:  Key = vb/604/zp/3555/vb604zp3555.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x00000000089cb078 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#    ** part info:  Key = vb/604/zp/3555/vb604zp3555.v0002.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x00000000088b5738 @name="sul-sdr-aws-us-west-2-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-west-2", @arn=nil>
#    ** part info:  Key = vb/604/zp/3555/vb604zp3555.v0002.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x00000000087a2710 @name="sul-sdr-ibm-us-south-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-south", @arn=nil>
#    ** part info:  Key = vb/604/zp/3555/vb604zp3555.v0002.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x0000000008698158 @name="sul-sdr-aws-us-east-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-east-1", @arn=nil>
#    ** part info:  Key = yk/611/qj/3118/yk611qj3118.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x000000000856e778 @name="sul-sdr-aws-us-west-2-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-west-2", @arn=nil>
#    ** part info:  Key = yk/611/qj/3118/yk611qj3118.v0001.zip Found = true
# ** bucket info:  #<Aws::S3::Bucket:0x00000000084c7978 @name="sul-sdr-ibm-us-south-1-test", @data=nil, @client=#<Aws::S3::Client>, @waiter_block_warned=false, @resolved_region="us-south", @arn=nil>
#    ** part info:  Key = yk/611/qj/3118/yk611qj3118.v0001.zip Found = true
```


### a couple other useful related scopes (which are used by the replication pipeline)

```ruby
ZipEndpoint.which_have_archive_copy(druid, version)
ZipEndpoint.which_need_archive_copy(druid, version)
```

### Getting a list of druids

The prescat dashboard reports errors, but doesn't currently allow you to identify the relevant Druids for those errors. However you can use HoneyBadger's *export* feature to isolate a given set of errors. The first step is to find the error in HoneyBadger, and the click on *export* which will send a download URL to your email address. The data is in JSONL format (line-oriented-JSON) where each line is a valid JSON object. You can use your favorite scripting language or [jq](https://stedolan.github.io/jq/) to extract the Druids.

```sh
jq -r .message 54415-da6b15c3-ca6a-401e-b198-654f8497620e.jsonl
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/ct/037/py/6297/ct037py6297/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/ct/016/xw/7233/ct016xw7233/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/cs/694/fg/3382/cs694fg3382/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/cs/946/tq/9012/cs946tq9012/v0001
RuntimeError: Moab version does not exist: /pres-01/sdr2objects/cs/914/gs/0092/cs914gs0092/v0001
```

or if you prefer:

```sh
jq -r '.message | split("/")[-2]' 54415-da6b15c3-ca6a-401e-b198-654f8497620e.jsonl
ct037py6297
ct016xw7233
cs694fg3382
cs946tq9012
cs914gs0092
```

### _obsolete_: Code for de-duplicating zip parts in the database based on cloud state

_removed:  for the last revision that contained this now outdated info, see_ see https://github.com/sul-dlss/preservation_catalog/wiki/Investigating-a-druid-with-replication-errors/aef670a4a5c60c111447fccb7cd84248fdb6aa89#code-for-de-duplicating-zip-parts-in-the-database-based-on-cloud-state

_NOTE: leaving a link for historical purposes, but the data model has shifted such that 1) the remediation code that was in this one section would no longer work, and 2) the situation it was meant to remedy should no longer occur because new database constraints should make it impossible._

_See https://github.com/sul-dlss/preservation_catalog/issues/1546 for more information. Note that https://github.com/sul-dlss/preservation_catalog/pull/1549/files (adding a uniqueness db constraint) should make this unnecessary in the future._