Release Notes
=============

3.1.0
-----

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
