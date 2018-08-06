Zips in temporary storage need to be cleaned out regularly, after they are done being transferred.  The first task is identifying which ones.  The `.zip` file is the one we `touch` to signify that the druid-version is being processed at that time (not `.z02`, `.z03`, etc.).  So in order to consider deleting all the parts (and their `.md5` files), we need to look at only the `.zip` files.

### Basic find

```bash
find /sdr-transfers -mindepth 5 -type f -name "*.zip" -mtime +1
```
This finds "*.zip" files (not directories) at least 5 directories deep.  `-mtime` specifies modification time, here older than **1 day**. Use `+7` for one week, and so on.  The output is just a list of the files.

### Fully Targeted Find

We can use `-exec` to *do something* with the find output.  It takes a little runaround (a bash subshell) because we need to modify each path output and expand it to match many possible files.  We cannot just delete the parent directory because it may contain other versions' zip files that are still new enough to keep around.

This `-exec` has a harmless stand-in, it just lists the files that would be included for deletion.
```bash
find /sdr-transfers -mindepth 5 -type f -name "*.zip" -mtime +1 -exec bash -c 'TARGET="{}"; ls -l ${TARGET%ip}*' \;
```
This `exec` actually deletes the `.zip` file, its zip parts and any related MD5s. 
```bash
find /sdr-transfers -mindepth 5 -type f -name "*.zip" -mtime +1 -exec bash -c 'TARGET="{}"; rm -v ${TARGET%ip}*' \;
```

### Scheduling cleanup

See [config/schedule.rb](https://github.com/sul-dlss/preservation_catalog/blob/master/config/schedule.rb) for managing the execution schedule of cache cleanup.