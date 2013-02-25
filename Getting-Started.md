Getting Started with Backup
===========================

To get started with Backup, install the gem:

    $ gem install backup

This will install the latest version of Backup, along with other required gems.

Backup has many other gem [dependencies](https://github.com/meskyanichi/backup/blob/master/lib/backup/dependency.rb)
that _may_ be required depending on the components you use. Backup will check for other dependencies that are required
to perform your backup and guide you through the installation process.


Generating Your First Backup Model
----------------------------------

Let's generate a simple Backup model file:

    $ backup generate:model --trigger my_backup --archives --storages='local' --compressors='gzip' --notifiers='mail'

(For a full list of options, view the [Generator](Generator) Page)

The above generator will provide us with a backup model file (located in `~/Backup/models/my_backup.rb`) that looks like this:

```rb
##
# Backup Generated: my_backup
# Once configured, you can run the backup with the following command:
#
# $ backup perform -t my_backup [-c <path_to_configuration_file>]
#
Backup::Model.new(:my_backup, 'Description for my_backup') do
  ##
  # Split [Splitter]
  #
  # Split the backup file in to chunks of 250 megabytes
  # if the backup file size exceeds 250 megabytes
  #
  split_into_chunks_of 250

  ##
  # Archive [Archive]
  #
  # Adding a file:
  #   archive.add "/path/to/a/file.rb"
  #
  # Adding an directory (including sub-directories):
  #   archive.add "/path/to/a/directory/"
  #
  # Excluding a file:
  #   archive.exclude "/path/to/an/excluded_file.rb"
  #
  # Excluding a directory (including sub-directories):
  #   archive.exclude "/path/to/an/excluded_directory/
  #
  archive :my_archive do |archive|
    archive.add "/path/to/a/file.rb"
    archive.add "/path/to/a/folder/"
    archive.exclude "/path/to/a/excluded_file.rb"
    archive.exclude "/path/to/a/excluded_folder/"
  end

  ##
  # Local (Copy) [Storage]
  #
  store_with Local do |local|
    local.path       = "~/backups/"
    local.keep       = 5
  end

  ##
  # Gzip [Compressor]
  #
  compress_with Gzip

  ##
  # Mail [Notifier]
  #
  # The default delivery method for Mail Notifiers is 'SMTP'.
  # See the Wiki for other delivery options.
  # https://github.com/meskyanichi/backup/wiki/Notifiers
  #
  notify_by Mail do |mail|
    mail.on_success           = true
    mail.on_warning           = true
    mail.on_failure           = true

    mail.from                 = "sender@email.com"
    mail.to                   = "receiver@email.com"
    mail.address              = "smtp.gmail.com"
    mail.port                 = 587
    mail.domain               = "your.host.name"
    mail.user_name            = "sender@email.com"
    mail.password             = "my_password"
    mail.authentication       = "plain"
    mail.enable_starttls_auto = true
  end

end
```

The configuration options for each of the components are explained elsewhere in the wiki.

- [Splitter](Splitter)
- [Archives](Archives)
- [Storages](Storages)
- [Compressors](Compressors)
- [Notifiers](Notifiers)

You will also notice, this generated a `~/Backup/config.rb` file. This is Backup's main configuration file.
When Backup is run, this is the first file that is loaded. Here you may setup any global configuration needed, as well
as setup any component defaults. This file will then load all your _model_ files in `~/Backup/models`.
See the [Generator](Generator) page for details.


Configuring the Backup Model
----------------------------

In order to perform this sample backup job, you'll need to update the generated model file.

- Update the `Archive` section to add a folder containing some files to backup.

- Update the `Storage` section and set the path to a folder to store the backup. This path will be created if it
doesn't exist.

- Update the `Notifier` with proper credentials.

If you do not wish to setup the `Notifier` credentials at this time, you can change the `delivery_method` to `:test` so
you can continue to follow along with this example.

```rb
  notify_by Mail do |mail|
    mail.on_success           = true
    mail.on_warning           = true
    mail.on_failure           = true

    mail.delivery_method      = :test
    mail.from                 = "sender@email.com"
    mail.to                   = "receiver@email.com"
  end
```

Before attempting to run this backup model, check your configuration to ensure your new model will load correctly and
that all required dependencies are available.

    $ backup perform --trigger my_backup --check

The `my_backup` refers to the `:my_backup` symbol in:

``` rb
Backup::Model.new(:my_backup, 'Description for my_backup') do
```

You may change this `trigger` to whatever you like.

For this model, if the `mail` gem has not been installed, you should see the following:

    [error] CLIError: Dependency::LoadError: Dependency missing
    [error]   Dependency required for:
    [error]   Sending Emails (Mail Notifier)
    [error]   To install the gem, issue the following command:
    [error]   > backup dependencies --install mail
    [error]   Please try again after installing the missing dependency.
    [error] Configuration Check Failed.

Once you've installed the `mail` gem, the check should report:

    [info] Configuration Check Succeeded.

More information about the `--check` option can be found on the
[Performing Backups](Performing-Backups#Checking-for-Configuration-Errors) page.


Performing Your First Backup
----------------------------

Now that you've setup your model, you can run this backup process by issuing the following command:

    $ backup perform --trigger my_backup

When completed, you will find your backup in the `Storage` path you specified. There you will find a folder named after
the `trigger` you provided. Within this folder, a timestamped folder will exist for each backup job performed. In these
folders, a `tar` file will exist named `<trigger>.tar`. This `tar` file is a _package_ that will contain all the
[Archives](Archives) and [Databases](Databases) you configured for that model (trigger).


This has been a very simple walk-through, but you should now have a general idea of how to setup, configure and perform
a backup job. Checkout the rest of this wiki for more detailed information about Backup's capabilities. And if you
should encounter any errors or omissions in this wiki, please feel free to edit it!
