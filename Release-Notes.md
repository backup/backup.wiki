Release Notes
=============

3.1.3
-----

- Fix `backup dependencies --install` so gems may be installed when Bundler is loaded, as long as no bundled environment is active.

3.1.2
-----

- Add the `excon` gem as a managed dependency.

The `fog` gem requires this, but places no constraints on newer versions,
which leads to incompatibilities.

3.1.1
-----

- Tightened dependency version requirements to maintain stability.

    `fog-1.10.0` changed it's requirement on `net-scp` from `~> 1.0.4` to `~> 1.1.0`.  
    Also, `net-scp > 1.0.4` requires `net-ssh` versions `> 2.6`.  
    Although they appear to work properly, versions of `net-ssh > 2.5.1`  
    do not officially support `ruby-1.8.7` - which we still do (for the moment).

3.1.0
-----

Changes since version `3.0.27`:

- Riak [Database](Databases) dumps now work when a [Compressor](Compressors) is used.
- The system `user` and `group` may now be specified for a Riak [Database](Databases).
- Fix for segfaults on some systems running ruby-1.8.7.
- Cloud [Syncers](Syncers) now dereference symbolic links when scanning local directories.
- The Hipchat [Notifier](Notifiers) now accepts a comma-delimited string of room names.
- If a [Notifier](Notifiers) configured to send an `on_failure` notification fails,
  the error that caused it to fail will now be logged.
- Backup can now be configured to log to the `syslog`.
  See [Performing Backups](Performing-Backups) and [Logging](Logging) for details.
- A `--check` option was added for the `backup perform` command.
  See [Performing Backups](Performing-Backups) for details.
- Backup's dependency management system has been updated to prevent dependencies
  from activating incompatible versions of other dependencies. Also, version requirements
  for Backup's dependencies have all been updated based on the dependency's versioning policy.
- [Archives](Archives) will no longer fail to complete if files being archived are
  changed while `tar` is packaging them. See [Archives](Archives) for details, as this
  behavior varies based on whether **GNU** or **BSD** `tar` is being used.
- An `rsyncable` option has been added to the `Gzip` [Compressor](Compressors).
- The paths to all system utilities that Backup uses may now be set in your `config.rb`.
  See [Utilities](Utilities) for details.


---
This page was started with the `3.1.0` release.  
To see changes between older versions, see the repository's [commit log](https://github.com/meskyanichi/backup/commits/master).  
You may also use Github's Compare View to view changes between [tagged](https://github.com/meskyanichi/backup/tags) releases:  
[[https://github.com/meskyanichi/backup/compare/3.0.27...3.1.0]]

A list of all released versions is available at [RubyGems.org](https://rubygems.org/gems/backup/versions)
