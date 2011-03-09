Storages
=========

**Currently supported storages:**

- Amazon Simple Storage Service (S3)
- Rackspace Cloud Files (Mosso)
- Dropbox Web Service
- Remote Server (Protocols: FTP, SFTP, SCP, RSync)


Examples
--------

Below are examples you can copy/paste in to your "Backup" configuration file.
These blocks should be placed between `Backup::Model.new(:my_backup, 'My Backup') do` and `end`.

Amazon Simple Storage Service (S3)
----------------------------------

    store_with S3 do |s3|
      s3.access_key_id      = 'my_access_key_id'
      s3.secret_access_key  = 'my_secret_access_key'
      s3.region             = 'us-east-1'
      s3.bucket             = 'bucket-name'
      s3.path               = '/path/to/my/backups'
      s3.keep               = 10
    end

You will need an Amazon AWS (S3) account. You can get one [here](http://aws.amazon.com/s3/).

The `s3.keep` option allows you to "cycle" backups. If the `s3.keep` limit you specified gets exceeded, the oldest backed up file will be removed from the S3 bucket.

Rackspace Cloud Files (Mosso)
-----------------------------

    store_with CloudFiles do |cf|
      cf.api_key   = 'my_api_key'
      cf.username  = 'my_username'
      cf.container = 'my_container'
      cf.path      = '/path/to/my/backups'
      cf.keep      = 5
    end

You will need a Rackspace Cloud Files account. You can get one [here](http://www.rackspace.com/cloud/).

The `cf.keep` option allows you to "cycle" backups. If the `cf.keep` limit you specified gets exceeded, the oldest backed up file will be removed from the Cloud Files container.


Dropbox Web Service
-------------------

    store_with Dropbox do |db|
      db.email      = 'my@email.com'
      db.password   = 'my_password'
      db.api_key    = 'my_api_key'
      db.api_secret = 'my_api_secret'
      db.path       = '/path/to/my/backups'
      db.keep       = 25
    end

If you have a Dropbox account, which you can get for free over at the [Dropbox website](http://dropbox.com/), you can also get your `api key` and `api secret` from [here](https://www.dropbox.com/developers) by creating an "app".

The `db.keep` option allows you to "cycle" backups. If the `db.keep` limit you specified gets exceeded, the oldest backed up file will be removed from the Dropbox account.


Remote Server (FTP)
-------------------

    store_with FTP do |server|
      server.username = 'my_username'
      server.password = 'my_password'
      server.ip       = '123.45.678.90'
      server.port     = 21
      server.path     = '~/backups/'
      server.keep     = 5
    end

The `server.keep` option allows you to "cycle" backups. If the `server.keep` limit you specified gets exceeded, the oldest backed up file will be removed from the remote server.

Remote Server (SFTP)
-------------------

    store_with SFTP do |server|
      server.username = 'my_username'
      server.password = 'my_password'
      server.ip       = '123.45.678.90'
      server.port     = 22
      server.path     = '~/backups/'
      server.keep     = 5
    end

The `server.keep` option allows you to "cycle" backups. If the `server.keep` limit you specified gets exceeded, the oldest backed up file will be removed from the remote server.

Remote Server (SCP)
-------------------

    store_with SCP do |server|
      server.username = 'my_username'
      server.password = 'my_password'
      server.ip       = '123.45.678.90'
      server.port     = 22
      server.path     = '~/backups/'
      server.keep     = 5
    end

The `server.keep` option allows you to "cycle" backups. If the `server.keep` limit you specified gets exceeded, the oldest backed up file will be removed from the remote server.

Remote Server (RSync)
-------------------

    store_with RSync do |server|
      server.username = 'my_username'
      server.password = 'my_password'
      server.ip       = '123.45.678.90'
      server.port     = 22
      server.path     = '~/backups/'
    end

**Additional Notes**

You cannot specify the `server.keep = amount` here. The reason you use RSync is probably because you want to benefit from the incremental backup feature it provides to reduce bandwidth costs, heavy transfer load, etc. the RSync protocol allows you to transfer only the *changes* of each backup, rather than the whole backup.

Example:
Say you just transferred a backup of about 2000MB in size. 12 hours later the Backup gem packages a new backup file for you and it appears to be 2050MB in size. Rather than transferring the whole 2050MB to the remote server, it'll lookup the difference between the source and destination backups and only transfer the bytes that changed. In this case it'll transfer only around 50MB rather than the full 2050MB.

Note that you should **NOT** use any *compressor* (like Gzip) or *encryptor* (like OpenSSL or GPG) when using RSync. RSync has a hard time determining the difference between the source and destination files when compressed or encrypted, which'll resort in high bandwidth usage again.


Default Configuration for each storage
======================================

If you are backing up to multiple storage locations, you may want to specify default configuration so that you don't have to rewrite the same lines of code for each of the same storage types. For example, say that the Amazon S3 storage always has the same `access_key_id` and `secret_access_key`. You could write this **above** the Model configurations.

    Backup::Configuration::Storage::S3.defaults do |s3|
      s3.access_key_id     = "my_access_key_id"
      s3.secret_access_key = "my_secret_access_key"
    end

So now for every S3 database you wish to back up that requires the `access_key_id` and `secret_access_key` to be filled in with the defaults we just specified above, you may omit them in the actual `store_with` block, like so:

    store_with S3 do |s3|
      s3.bucket = "some-bucket"
      # no need to specify access_key_id
      # no need to specify my_secret_access_key
    end

You can set defaults for CloudFiles by changing the `Backup::Configuration::Storage::S3.defaults` to `Backup::Configuration::Storage::CloudFiles.defaults`, and so forth for every supported storage location.