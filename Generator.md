Generator
=========

The Backup generator is a very useful little tool to help you set up backups faster.

To bring up the `help` screen, run the following command:

    $ backup help generate

It'll display something like this:

    Usage:
      backup generate

    Options:
      [--encryptors=ENCRYPTORS]
      [--compressors=COMPRESSORS]
      [--notifiers=NOTIFIERS]
      [--databases=DATABASES]
      [--path=PATH]
      [--archives]
      [--storages=STORAGES]
      [--syncers=SYNCERS]

    Generates configuration blocks based on the arguments you pass in

The options is what makes setting up a Backup configuration file a breeze. Let me give you an example.
Say we have two databases, a MongoDB and a PostgreSQL database. We want to backup these two databases. We also want to package them up, encrypt them with GPG, compress them with Gzip, store the backup to Amazon S3 and would like to be notified by mail when a backup fails. Additionally we have around 50GB of "user-uploaded-content" in `/var/apps/my_app/public/uploads` and we would like to keep a mirror of this on Amazon S3 as well.

To get up and running quickly, issue the following command:

    backup generate --databases="mongodb, postgresql" --storages="s3" --syncers="s3" --encryptors="gpg" --compressors="gzip" --notifiers="mail"

This will create a new file: `~/Backup/config.rb` (this is the default location), and the file will look like this:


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

      database MongoDB do |db|
        db.name               = "my_database_name"
        db.username           = "my_username"
        db.password           = "my_password"
        db.host               = "localhost"
        db.port               = 5432
        db.ipv6               = false
        db.only_collections   = ['only', 'these' 'collections']
        db.additional_options = []
      end

      database PostgreSQL do |db|
        db.name               = "my_database_name"
        db.username           = "my_username"
        db.password           = "my_password"
        db.host               = "localhost"
        db.port               = 5432
        db.socket             = "/tmp/pg.sock"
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

      sync_with S3 do |s3|
        s3.access_key_id     = "my_access_key_id"
        s3.secret_access_key = "my_secret_access_key"
        s3.bucket            = "my-bucket"
        s3.path              = "/backups"
        s3.mirror            = true

        s3.directories do |directory|
          directory.add "/path/to/directory/to/sync"
          directory.add "/path/to/other/directory/to/sync"
        end
      end

      encrypt_with GPG do |encryption|
        encryption.key = <<-KEY
          -----BEGIN PGP PUBLIC KEY BLOCK-----
          Version: GnuPG v1.4.11 (Darwin)

              <Your GPG Public Key Here>
          -----END PGP PUBLIC KEY BLOCK-----
        KEY
      end

      compress_with Gzip do |compression|
        compression.best = true
        compression.fast = false
      end

      notify_by Mail do |mail|
        mail.on_success           = true
        mail.on_failure           = true

        mail.from                 = 'sender@email.com'
        mail.to                   = 'receiver@email.com'
        mail.address              = 'smtp.gmail.com'
        mail.port                 = 587
        mail.domain               = 'your.host.name'
        mail.user_name            = 'sender@email.com'
        mail.password             = 'my_password'
        mail.authentication       = 'plain'
        mail.enable_starttls_auto = true
      end

    end

So now all the available options are defined. Just omit what you don't need, and change what you do need and you're done.

*Note: If you want to change the path where the configuration file will be generated, use the `--path` option `backup generate --path='/some/other/path/' ...`*

Available options
-----------------

    --databases='mysql, postgresql, mongodb, redis'
    --archives # there are no arguments
    --storages='s3, cloudfiles, ninefold, dropbox, ftp, sftp, scp, rsync'
    --syncers='rsync, s3'
    --encryptors='openssl, gpg'
    --compressors='gzip, bzip2, lzma'
    --notifiers='mail, twitter, campfire, presently'
