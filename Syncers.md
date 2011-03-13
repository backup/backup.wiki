Syncers
=======

**Currently supported syncers:**

* RSync


The difference between Storages and Syncers
-------------------------------------------

[Storages](https://github.com/meskyanichi/backup/wiki/Storages) are part of the main Backup procedure. The main backup procedure is the one where the following actions take place:

* The copying files/dumping databases to the `~/Backup/.tmp` directory
* The packaging *(tar'ing)* of the copied/organized files
* The (optionally) compressing of the packaged file
* The (optionally) encrypting of the packaged file
* **The [storing](https://github.com/meskyanichi/backup/wiki/Storages) of the packaged file**

The last step is what **storages** do, store the final result of a backup file to the specified destination.

**[Syncers](https://github.com/meskyanichi/backup/wiki/Syncers) completely bypass this whole procedure.** They are meant to instantly transfer directories of data from the production server to the backup server. This is extremely useful if you have lots of gigabytes of data you need to transfer, for example "user-uploaded-content" that over time built up to 50GB worth of images, music, videos or other heavy file formats. With a Syncer you would basically just say: "Keep a mirror of this directory **(/var/apps/my_app/public/music/)** on my backup server in **(/var/backups/my_app/music)**". Then every time you run Backup on this Syncer, it won't copy over 50GB of data, then **tar** it, and then transfer it. This'll transfer the actual **user@production:/var/apps/my_app/public/music/** directory to **user@backup:/var/backups/my_app/music**. This way no additional disk storage on your production box will be used to store the temporary files (copy, tar, compress, encrypt) before the transfer, which can be very CPU intensive, slow, expensive and also cause your application(s) to become slow during this time.

Also, unlike storages, syncers only transfer **parts** of data, and only data that has actually changed. For example: Say a user uploads a Ruby file to your server, then later the user updates this Ruby file and adds a few lines of code. Simply put, only the bytes of the added lines of that particular file will be sent, not the whole file. Also, files that were unchanged will not be sent. This decreases bandwidth usage by **A LOT**, it makes transfers a lot faster and becomes a lot more appealing to invoke syncers in smaller intervals, maybe once per 5-15 minutes. But that's for you to decide.


Examples
--------

Below are examples you can copy/paste in to your "Backup" configuration file.
These blocks should be placed between `Backup::Model.new(:my_backup, 'My Backup') do` and `end`.

RSync
-----

    sync_with RSync do |rsync|
      rsync.ip       = "123.45.678.90"
      rsync.port     = 22
      rsync.username = "my_username"
      rsync.password = "my_password"
      rsync.path     = "~/backups/"
      rsync.mirror   = true
      rsync.compress = true

      rsync.directories do |directory|
        directory.add "/var/apps/my_app/public/uploads"
        directory.add "/var/apps/my_app/logs"
      end
    end

**Additional Notes**

The `rsync.mirror` option, when set to `true` will tell RSync to keep an exact mirror of the files, on your production box, on the backup server. This means that when files get removed from the `/var/apps/my_app/public/uploads` directory it'll also remove these files from the backup server during the next sync. When set to `false`, it'll ignore removed files and just keep them on the backup server.

The `rsync.compress` option, when set to `true` will tell RSync to compress the data that'll be transferred. The compression is only meant for transferring data, this improves transfer speed and lowers bandwidth usage. Turning this option on will resort in more CPU usage for the compression. Once the changes have been transferred, it'll automatically uncompress back to it's original state.

The `directory.add` method allows you to add the directories you want to sync from the production server to your backup server. When a path ends with a '/' (forward slash) it'll only sync over the contents (and sub-directories) of that directory. If the provided path does not end with a '/', it'll create that directory on the backup server (thus, syncing the whole directory, including it's contents and sub-directories).


Default Configuration for the RSync Syncer
==========================================

If you want to create multiple RSync syncer objects then you might want to configure some default settings to reduce redundancy. For example, if you always want to enable mirroring and compression for RSync syncers, and you always want to use the same server ip, port, username and password, then you can do the following:

    Backup::Configuration::Syncer::RSync.defaults do |rsync|
      rsync.ip       = "123.45.678.90"
      rsync.port     = 22
      rsync.username = "my_username"
      rsync.password = "my_password"
      rsync.mirror   = true
      rsync.compress = true
    end

With this in place, whenever you want to use the above default configuration you can just omit it from your backup models, like so:

    sync_with RSync do |rsync|
      rsync.path     = "~/backups/for_my_other_app"

      rsync.directories do |directory|
        directory.add "/var/apps/my_other_app/public/uploads"
        directory.add "/var/apps/my_other_app/logs"
      end
    end

Since we didn't specify the `ip`, `port`, `username`, `password`, `mirror` and `compress` options, it'll default to the values we specified in the configuration block.