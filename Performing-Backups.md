Performing Backups
==================

To perform a backup from the command line, just issue the following command:

    $ backup perform --trigger my_backup

Assuming you have a `Backup::Model.new(:my_backup, 'My Backup') do` inside a configuration file in `~/Backup/config.rb`, this will work.

If you want to place your configuration file in a different location, rather than the default location `~/Backup/config.rb`, then you can overwrite this path like so:

    $ backup perform --trigger my_backup --config-file /path/to/other/config.rb

If you are "cycling" backups, then Backup creates YAML dumps in `~/Backup/data`. If you want to change the location of where Backup dumps and loads these YAML dumps, then you must provide the `--data-path` option, like so:

    $ backup perform --trigger my_backup --data-path /path/to/other/data

Backup has a log, which is located (by default) in `~/Backup/log`. If you want Backup to write the log to a different location, invoke the perform command like so:

    $ backup perform --trigger my_backup --log-path /path/to/other/log

Lastly, Backup makes use of a self-made tmp directory. By default, this is located in `~/Backup/.tmp`. If you want this .tmp directory to reside at a different location, invoke the perform command like so:

    $ backup perform --trigger my_backup --tmp-path /path/to/other/.tmp
