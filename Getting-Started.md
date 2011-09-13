Getting Started with Backup
===========================

To get started with Backup, all you need to do is have a Backup configuration file.

First install the gem:

    gem install backup

This will install the latest version of Backup, along with the Thor and POpen4 gems. These gems are required to operate the command line interface and inspect all unix commands/processes. There are [a lot of other dependencies](https://github.com/meskyanichi/backup/blob/develop/lib/backup/dependency.rb#L17-73) that are NOT installed when you install the Backup gem. This is because it may conflict with gems in your environment and will literally put you in "dependency hell". When you manually try to run your backup later, Backup will check what dependencies are required to perform your backup and guide you through the installation process by providing all the commands you need to run to get your backups going. It's easy and self-explanatory once you try to run a backup for the first time, so don't worry.

Anyway, let's generate a simple Backup configuration file:

    backup generate --databases='mysql' --storages='s3' --compressors='gzip'

(For a full list of options, view the [Generator Page](https://github.com/meskyanichi/backup/wiki/Generator))

The above generator will provide us with a configuration file (located in `~/Backup/config.rb`) that looks like this:

``` rb
##
# Backup
# Generated Template
#
# For more information:
#
# View the Git repository at https://github.com/meskyanichi/backup
# View the Wiki/Documentation at https://github.com/meskyanichi/backup/wiki
# View the issue log at https://github.com/meskyanichi/backup/issues
#
# When you're finished configuring this configuration file,
# you can run it from the command line by issuing the following command:
#
# $ backup -t my_backup [-c <path_to_configuration_file>]

Backup::Model.new(:my_backup, 'My Backup') do

  database MySQL do |db|
    db.name               = "my_database_name"
    db.username           = "my_username"
    db.password           = "my_password"
    db.host               = "localhost"
    db.port               = 3306
    db.socket             = "/tmp/mysql.sock"
    db.skip_tables        = ['skip', 'these', 'tables']
    db.only_tables        = ['only', 'these' 'tables']
    db.additional_options = ['--quick', '--single-transaction']
  end

  store_with S3 do |s3|
    s3.access_key_id      = 'my_access_key_id'
    s3.secret_access_key  = 'my_secret_access_key'
    s3.region             = 'us-east-1'
    s3.bucket             = 'bucket-name'
    s3.path               = '/path/to/my/backups'
    s3.keep               = 10
  end

  compress_with Gzip do |compression|
    compression.best = true
    compression.fast = false
  end

end
```

Now just omit the options you do not care about in this configuration file, and fill in the options of the remaining values. Once you're done, you can run this backup process by issuing the following command:

    backup perform --trigger my_backup

The `my_backup` refers to the `:my_backup` symbol in `Backup::Model.new(:my_backup, 'My Backup') do`. You may change this to whatever you like.

That's it. By default it'll look for the Backup configuration file in `~/Backup/config.rb`. If you want to place the configuration file in a different location and invoke it from there, issue the following command:

    backup perform --trigger my_backup --config_file '/path/to/config.rb'

I highly encourage you to just briefly look through the [Wiki pages](https://github.com/meskyanichi/backup/wiki) to see what Backup is capable of doing and how it works. It's very simple, but worth a read to see how to set it up and configure it to your needs.