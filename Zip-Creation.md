## Use Case

Our sole use case is atypical: uncompressed segmented files. Most people want compression: we don't. Given the criticality of long term archival preservation to this app, we also care more than most users about the stability of how the zipfiles are generated.  Ideally, the same binary output (thereby the same checksums) can be achieved by this app for *decades*.  

## Design Choices

The team considered several different implementation options, including:
- `rubyzip` ruby library
- other ruby compression libraries
- `zipruby` ruby bindings for C libzip
- `zip` shell executable on system

We opted for the latter.  We recognize that normally shelling out to the system is not the preferred pattern, since it introduces performance cost and additional logical complexity.  So this document is to explain our motivations.

### Comparisons

- `rubyzip` is "official" and maintained, but volatile.  Using it would require us to include substantially more application logic around the construction of zip parts.  Given its volatility, future versions of `rubyzip` would likely break the core purpose of the app.  Indeed, breaking changes were released even during the period of our active development.  That would necessitate pinning `rubyzip` to a known version, introducing an anchor that eventually would prevent other upgrades to the system, eventually including security fixes.
- `zipruby` is unmaintained, pre-`1.0` release
- other ruby libraries basically suffer one or both of the same liabilities
- System `zip` is unchanged since 2008.  
- When creating sizable zipfiles, the additional "cost" of a shell process is negligible.  

Basically, the stability, determinism and reproducibility of the common `zip` executable won out.  

### Details

Zip files to be preserved are created by [`ZipmakerJob`](https://github.com/sul-dlss/preservation_catalog/blob/master/app/jobs/zipmaker_job.rb) calling `DruidVersionZip#create_zip!`.  

We attacked performance issues by parallelizing zip creation via jobs/workers. Additionally, `ZipmakerJob`'s responsibilities are designed to be completely severable from the rest of the system.  I.E., the task itself does not require database access, and the worker could be replaced by an optimized implementation in any language that can talk to Resque/Redis.  
