Storages
=========

**Currently supported storages:**

- Amazon Simple Storage Service (S3)
- Rackspace Cloud Files (Mosso)
- Ninefold Cloud Storage
- Dropbox Web Service
- Remote Server (Protocols: FTP, SFTP, SCP, RSync)
- Local Storage

**Third gems for support more storages:**

- [backup-aliyun](https://github.com/huacnlee/backup-aliyun/) - Aliyun OSS (oss.aliyun.com)
- [backup-kanbox](https://github.com/huacnlee/backup-kanbox/) - Kanbox (kanbox.com)
- [backup2qiniu](https://github.com/lidaobing/backup2qiniu/) - Qiniu (qiniu.com)

Amazon Simple Storage Service (S3)
----------------------------------

You will need an Amazon AWS (S3) account. You can get one [here](http://aws.amazon.com/s3/).

``` rb
store_with S3 do |s3|
  s3.access_key_id      = 'my_access_key_id'
  s3.secret_access_key  = 'my_secret_access_key'
  s3.region             = 'us-east-1'
  s3.bucket             = 'bucket-name'
  s3.path               = 'path/to/backups'
end
```

**[AWS Regions](http://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region)**

* `us-east-1` - US Standard (_Default_)
* `us-west-2` - US West (Oregon)
* `us-west-1` - US West (Northern California)
* `eu-west-1` - EU (Ireland)
* `ap-southeast-1` - Asia Pacific (Singapore)
* `ap-southeast-2` - Asia Pacific (Sydney)
* `ap-northeast-1` - Asia Pacific (Tokyo)
* `sa-east-1` - South America (Sao Paulo)

**Multipart Uploading**

Amazon's [Multipart Uploading][] will be used to upload each of your final package files which are larger than the
default `chunk_size` of 5 MiB. Each package file less than or equal to the `chunk_size` will be uploaded using a single
request. This may be changed using:

```rb
store_with S3 do |s3|
  # Minimum allowed setting is 5.
  s3.chunk_size = 10 # MiB
end
```

Each file uploaded using Multipart Uploading can consist of up to 10,000 chunks. If the file being uploaded is too
large to be divided into 10,000 chunks at the configured `chunk_size`, the `chunk_size` will be automatically
adjusted and a warning will be logged. To enforce your desired `chunk_size`, you should use the [Splitter](Splitter).

For example, with the default `chunk_size` of 5 MiB, the maximum file size would be 5 MiB * 10,000 (52,428,800,000 -
or ~48.5 GiB). If your final backup package might be larger than this, you should configure the Splitter to
`split_into_chunks_of 50_000` (chunk_size x 10,000).

The maximum `chunk_size` is 5120 (5 GiB), but it's best to keep this small. First, this is the amount of data that will be
retransmitted should a failure occur. Second, each `chunk_size` of data must be read into memory when uploading the chunk.

[Multipart Uploading]: http://docs.aws.amazon.com/AmazonS3/latest/dev/mpuoverview.html


**Error Handling**

Each request involved in transmitting your package files will be retried if an error occurs. By default, each failed
request will be retried 10 times, pausing 30 seconds before each retry. These defaults may be changed using:

```rb
store_with S3 do |s3|
  s3.max_retries = 10
  s3.retry_waitsec = 30
end
```

If the request being retried was a failed request to upload a `chunk_size` portion of the file being uploaded,
only that `chunk_size` portion will be re-transmitted. For files less than `chunk_size` in size, the whole file upload
will be attempted again. For this reason, it's best not to set `chunk_size` too high.

When an error occurs that causes Backup to retry the request, the error will be logged. Note that these messages
will be logged as _informational_ messages, so they will not generate warnings.

**Data Integrity**

All data is uploaded along with a MD5 checksum which AWS uses to verify the data received. If the data uploaded fails
this integrity check, the error will be handled as stated above and the data will be retransmitted.

**Server-Side Encryption**

You may configure your AWS S3 stored files to use [Server-Side Encryption][] by adding the following:

```rb
store_with S3 do |s3|
  s3.encryption = :aes256
end
```

[Server-Side Encryption]: http://docs.aws.amazon.com/AmazonS3/latest/dev/UsingServerSideEncryption.html

**Reduced Redundancy Storage**

You may configure your AWS S3 stored files to use [Reduced Redundancy Storage][] by adding the following:

```rb
store_with S3 do |s3|
  s3.storage_class = :reduced_redundancy
end
```

[Reduced Redundancy Storage]: http://docs.aws.amazon.com/AmazonS3/latest/dev/Introduction.html#RRS

**Amazon Glacier**

Backup does not have direct Amazon Glacier support. However, using AWS [Object Lifecycle Management][],
you can setup rules to [transition objects to Glacier][]. A major benefit of this is that these these backups
can be [restored using the S3 console][].


**Cycling Backups**

Backup's [Cycler](Cycling) may be used to keep a specified number of backups in storage.
After each backup is performed, it will remove older backup package files based on the `keep` setting.

However, you may want to consider using AWS [Object Lifecycle Management][] to [automatically remove][]
your backups after a specified period of time. This may also be used in conjunction with Amazon Glacier,
so you could transition backups to Glacier after a period of time, then have them automatically removed
at a later date.


[Object Lifecycle Management]: http://docs.aws.amazon.com/AmazonS3/latest/dev/object-lifecycle-mgmt.html
[transition objects to Glacier]: http://docs.aws.amazon.com/AmazonS3/latest/dev/object-archival.html
[restored using the S3 console]: http://docs.aws.amazon.com/AmazonS3/latest/dev/restoring-objects-console.html
[automatically remove]: http://docs.aws.amazon.com/AmazonS3/latest/dev/ObjectExpiration.html

Rackspace Cloud Files
---------------------

You will need a Rackspace Cloud Files account. You can get one [here](http://www.rackspace.com/cloud/).

```rb
store_with CloudFiles do |cf|
  cf.api_key            = 'my_api_key'
  cf.username           = 'my_username'
  cf.container          = 'my_container'
  cf.segments_container = 'my_segments_container' # must be different than `container`
  cf.segment_size       = 5 # MiB
  cf.path               = 'path/to/backups' # path within the container
end
```

**Endpoints and Regions**

By default, the US endpoint `identity.api.rackspacecloud.com/v2.0` will be used.
If you need to use another endpoint, specify the `auth_url`:

```rb
store_with CloudFiles do |cf|
  cf.auth_url = 'lon.identity.api.rackspacecloud.com/v2.0'
end
```

The default region is `:dfw` (Dallas). You may specify another region using:

```rb
store_with CloudFiles do |cf|
  cf.region = :ord # Chicago
end
```

If Backup is running on a Rackspace Cloud Server in the same data center as your Cloud Files server,
you can enable the use of Rackspace's ServiceNet to avoid bandwidth charges by setting:

```rb
store_with CloudFiles do |cf|
  cf.servicenet = true
end
```

**Static Large Object Support**

When backup package files are stored, each file that is larger than `segment_size` will be created
as a Static Large Object (SLO). Segments of `segment_size` are uploaded into your `segments_container`,
then a SLO Manifest object is uploaded into your `container` which references all of it's associated segments.
To retrieve your backup, you only have to download the files within your `container`.
The segments are automatically streamed to you by the server when you download the SLO Manifest object.

A SLO may have a maximum of 1,000 segments. If you use 5 MiB as your `segment_size`, then the maximum size
of this object would be close to 5 GiB (1024^2 x 5 x 1000 = 5,242,880,000 bytes). If your final backup package
is larger than this, Backup will automatically adjust your `segment_size` to fit the object within the 1,000
segment limit _and log a warning_.

To control the `segment_size` while allowing for larger backups, you should use the [Splitter](Splitter) to split your
final backup package into files based on your `segment_size`. If your `segment_size` is 5 MiB, then you would
configure the Splitter with `split_into_chunks_of 5000` (segment_size x 1,000).

Each segment is uploaded using _chunked transfer encoding_ with a 1 MiB buffer, so `segment_size` will not affect
memory usage. However, `segment_size` is the amount of data that will be re-transmitted should an error occur.
Therefore, it's best to keep the `segment_size` low.


**Cyling Backups**

Backup's [Cycler](Cycling) may be used to keep a specified number of backups in storage.
After each backup is performed, it will remove older backup package files based on the `keep` setting.

You may alternately use the `days_to_keep` setting to schedule your backup to removed after the specified
number of days by the Rackspace Cloud Files server.

```rb
store_with CloudFiles do |cf|
  cf.days_to_keep = 90
end
```

If you are transitioning from using `keep` to `days_to_keep`, you should leave your `keep` setting configured until all
previous backups that were stored using `keep` are removed by the Cycler. As long as `keep` is configured, all backups
performed while `days_to_keep` is also configured will be tracked by the Cycler. These backups will count towards the
number of backups stored so the Cycler knows when to remove those stored prior to using `days_to_keep`. The Cycler will
not attempt to remove any backup that was stored with `days_to_keep` set.


**Error Handling**

Each request involved in transmitting your package files will be retried if an error occurs. By default, each failed
request will be retried 10 times, pausing 30 seconds before each retry. These defaults may be changed using:

```rb
store_with CloudFiles do |cf|
  cf.max_retries = 10
  cf.retry_waitsec = 30
end
```
When an error occurs that causes Backup to retry the request, the error will be logged. Note that these messages
will be logged as _informational_ messages, so they will not generate warnings.

If the request being retried was a failed request to upload a SLO segment, only that `segment_size` of the package
file being uploaded will be re-transmitted.


**Data Integrity**

All data is uploaded along with a MD5 checksum which Cloud Files uses to verify the data received. If the data uploaded
fails this integrity check, the error will be handled as stated above and the data will be retransmitted.


Ninefold Cloud Storage
----------------------

``` rb
store_with Ninefold do |nf|
  nf.storage_token   = 'my_storage_token'
  nf.storage_secret  = 'my_storage_secret'
  nf.path            = '/path/to/my/backups'
  nf.keep            = 10
end
```

You will need a Ninefold account. You can get one [here](http://ninefold.com/cloud-storage/).

Dropbox Web Service
-------------------

``` rb
store_with Dropbox do |db|
  db.api_key    = 'my_api_key'
  db.api_secret = 'my_api_secret'
  # Dropbox Access Type
  # The default value is :app_folder
  # Change this to :dropbox if needed
  # db.access_type = :dropbox
  db.path       = '/path/to/my/backups'
  db.keep       = 25
end
```

To use the Dropbox service as a backup storage, you need two things:

* A Dropbox Account (Get one for free here: [dropbox.com](http://db.tt/o86KsPX))
* A Dropbox App (Create one for free here: [developer.dropbox.com](https://www.dropbox.com/developers/apps))

The default `db.access_type` is `:app_folder`. This is the default for Dropbox accounts.
If you have contacted Dropbox and upgraded your account to _Full Dropbox Access_, then you will need to set the
`db.access_type` to `:dropbox`.

**NOTE** The first link I provided is a referral link. If you create your account through that link, then you should
receive an additional 500MB storage (2.5GB total, instead of 2GB) for your newly created account.

**FOR YOUR INFORMATION** you must run your backup to Dropbox manually the first time to authorize your machine with your
Dropbox account. When you manually run your backup, backup will provide you with a URL which you must visit with your
browser. Once you've authorized your machine, Backup will write out the session to a cache file and from there on Backup
will use the cache file and won't prompt you to manually authorize, meaning you can run it in the background as normal
using for example a Cron task.  


**Chunked Uploader**

The Dropbox Storage uses Dropbox's [/chunked_upload](https://www.dropbox.com/developers/core/api#chunked-upload) API.
By default, this will upload the final backup package file(s) in chunks of 4 MiB. If an error occurs while uploading a
chunk, Backup will retry the failed chunk 10 times, pausing 30 seconds between retries. If you wish to customize these
values, you can do so as follows:

```rb
store_with Dropbox do |db|
  db.chunk_size     = 4 # MiB
  db.max_retries    = 10
  db.retry_waitsec  = 30
end
```

**Note:** This has nothing to do with Backup's [Splitter](Splitter). If you have a Splitter defined on your _model_
using `split_into_chunks_of`, your final backup package will still be split into multiple files, and each of those files
will be uploaded to Dropbox.

Also note that in Backup versions prior to `3.3.0`, the [Splitter](Splitter) was required to upload files to Dropbox
that were larger than 150MB. This is no longer the case. You may still use the Splitter, and you may now split your
final backup package into chunks larger than 150MB.


Remote Server (FTP)
-------------------

``` rb
store_with FTP do |server|
  server.username = 'my_username'
  server.password = 'my_password'
  server.ip       = '123.45.678.90'
  server.port     = 21
  server.path     = '~/backups/'
  server.keep     = 5
end
```

**TIP** use SFTP if possible, it's a more secure protocol.

Remote Server (SFTP)
-------------------

``` rb
store_with SFTP do |server|
  server.username = 'my_username'
  server.password = 'my_password'
  server.ip       = '123.45.678.90'
  server.port     = 22
  server.path     = '~/backups/'
  server.keep     = 5
end
```

Remote Server (SCP)
-------------------

``` rb
store_with SCP do |server|
  server.username = 'my_username'
  server.password = 'my_password'
  server.ip       = '123.45.678.90'
  server.port     = 22
  server.path     = '~/backups/'
  server.keep     = 5
end
```

Remote/Local Server (RSync)
---------------------------

Say you just transferred a backup of about 2000MB in size. 12 hours later the Backup gem packages a new backup file for
you and it appears to be 2050MB in size. Rather than transferring the whole 2050MB to the remote server, it'll lookup
the difference between the source and destination backups and only transfer the bytes that changed. In this case it'll
transfer only around 50MB rather than the full 2050MB.

**Note:** If you only want to sync particular folders on your filesystem to a backup server then be sure to take a look
at [Syncers](Syncers). They are, in most cases, more suitable for this purpose.

#### Configuring the RSync Storage

There are 3 different **modes** of _remote_ operation available:

- **:ssh** (default) -- Connects to the remote host via SSH and does not require the use of an rsync daemon.

- **:ssh_daemon** -- Connects via SSH, then spawns a single-use rsync daemon to allow certain daemon features to be used.

- **:rsync_daemon** -- Connects directly to an rsync daemon on the remote host via TCP.

Note that `:ssh` and `:ssh_daemon` modes transfer data over an encrypted connection. `:rsync_daemon` does not.

The following is all of the configuration options available, along with information about there use depending on which
`mode` you are using:

```rb
store_with RSync do |storage|
  ##
  # :ssh is the default mode if not specified.
  storage.mode = :ssh # or :ssh_daemon or :rsync_daemon
  ##
  # May be a hostname or IP address.
  storage.host = "123.45.678.90"
  ##
  # When using :ssh or :ssh_daemon mode, this will be the SSH port (default: 22).
  # When using :rsync_daemon mode, this is the rsync:// port (default: 873).
  storage.port = 22
  ##
  # When using :ssh or :ssh_daemon mode, this is the remote user name used to connect via SSH.
  # This only needs to be specified if different than the user running Backup.
  #
  # The SSH user must have a passphrase-less SSH key setup to authenticate to the remote host.
  # If this is not desirable, you can provide the path to a specific SSH key for this purpose
  # using SSH's -i option in #additional_ssh_options
  storage.ssh_user = "ssh_username"
  ##
  # If you need to pass additional options to the SSH command, specify them here.
  # Options may be given as a String (as shown) or an Array (see additional_rsync_options).
  # These will be added to the rsync command like so:
  #   rsync -a -e "ssh -p 22 <additional_ssh_options>" ...
  storage.additional_ssh_options = "-i '/path/to/id_rsa'"
  ##
  # When using :ssh_daemon or :rsync_daemon mode, this is the user used to authenticate to the rsync daemon.
  # This only needs to be specified if different than the user running Backup.
  storage.rsync_user = "rsync_username"
  ##
  # When using :ssh_daemon or :rsync_daemon mode, if a password is needed to authenticate to the rsync daemon,
  # it may be supplied here. Backup will write this password to a temporary file, then use it with rsync's
  # --password-file option.
  storage.rsync_password = "my_password"
  # If you prefer to supply the path to your own password file for this option, use:
  storage.rsync_password_file = "/path/to/password_file"
  ##
  # If you need to pass additional options to the rsync command, specify them here.
  # Options may be given as an Array (as shown) or as a String (see additional_ssh_options).
  storage.additional_rsync_options = ['--sparse', "--exclude='some_pattern'"]
  ##
  # When set to `true`, rsync will compress the data being transerred.
  # Note that this only reduces the amount of data sent.
  # It does not result in compressed files on the destination.
  storage.compress = true
  ##
  # The path to store the backup package file(s) to.
  #
  # If no `host` is specified, this will be a local path.
  # Otherwise, this will be a path on the remote server.
  #
  # In :ssh mode, relative paths (or paths that start with '~/') will be relative to the directory
  # the `ssh_user` is placed in upon logging in via SSH.
  #
  # For both local and :ssh mode operation, if the given path does not exist, it will be created.
  # (see additional notes about `path` below)
  #
  # For :ssh_daemon and :rsync_daemon modes, `path` will be a named rsync module; optionally followed
  # by a path. In these modes, the path referenced must already exist on the remote server.
  #
  storage.path = "~/backups"
end
```

If no `host` is configured, the operation will be _local_ and the only options used would be `path` and
`additional_rsync_options`.

**Using Compression:**  
Only the `Gzip` [Compressor](Compressors) should be used with your backup model if you use this storage option. And only
if your version of `gzip` supports the `--rsyncable` option, which allows `gzip` to compress data using an algorithm
that allows `rsync` to efficiently detect changes. Otherwise, even a small change in the original data will result in
nearly the entire archive being transferred.  
See the [Compressor](Compressors) page for more information.

**Using Encryption:**  
An [Encryptor](Encryptors) should **not** be added to your backup model when using this storage option. Encrypting the
final archive will make it impossible for `rsync` to distinguish changes between the source and destination files.
This will result in the entire backup archive will be transferred, even if only a small change was made to the original
files.

**Additional Notes Regarding `path`:**  
Currently for `:ssh` mode or when operating locally, the given `path` will have an additional directory added to it named
after the backup model's trigger. For example, if you set `path` to `~/backups`, and your trigger is `:my_backup`, then
the final path where your backup package file(s) will be stored will be `~/backups/my_backup/`. As mentioned above, this
path will be created if needed.

This will be changed with Backup v4.0. At that time, the creation of this additional directory will no longer be done
and your backup package file(s) will simply be stored in the `path` as given.

Note that this **is** the current behavior for `:ssh_daemon` and `:rsync_daemon` modes. No additional directory will be
added to the `path` given in these modes. However, the `path` you specify must already exist for these modes.

I encourage you to look into using `:ssh_daemon` mode. Setting this up can be as simple as adding a `rsyncd.conf` file
(with 0644 permissions) in the $HOME dir of the `ssh_user` on the remote system (most likely the same username running
the backup) with the following contents:

```text
[backup-module]
path = backups
read only = false
use chroot = false
```

Then simply use `storage.path = 'backup-module'`, making sure `~/backups` exists on the remote.

**Splitter:**  
If you use the [Splitter](Splitter) with your backup model, understand that the RSync Storage will never remove any
files from `path`. For example, say your backup usually results in 2 chunk files being stored: `my_backup.tar-aa` and
`my_backup.tar-ab`. Then one day, it results in 3 chunks for some reason - an additional `my_backup.tar-ac` file.
You discover a ton of files you meant to delete the next day, and your backup returns to it's normal 2 chunks.
That 3rd `my_backup.tar-ac` file will remain until you delete it.

**Cycling:**  
The RSync Storage option _does not_ support cycling, so you cannot specify `server.keep = num_of_backups` here. With
this storage, only **one** copy of your backup archive will exist on the remote, which `rsync` _updates_ with the changes
it detects.

If you're looking for a way to keep rotated backups, you can simply change the `path` each time the backup runs.  
For example, to keep:

- Monthly backups
- Weekly backups, rotated each month
- Daily backups, rotated each week
- Hourly backups, rotated every 4 hours

Create the following backup model:

```rb
Backup::Model.new(:my_backup, 'My Backup') do
  # Archives, Databases...

  # Make sure you compress your Archives and Databases
  # using an rsync-friendly algorithm  
  compress_with Gzip do |gzip|
    gzip.rsyncable = true
  end

  store_with RSync do |storage|
    time = Time.now
    if time.hour == 0   # first hour of the day
      if time.day == 1  # first day of the month
        # store a monthly
        path = time.strftime '%B'             # January, February, etc...
      elsif time.sunday?
        # store a weekly
        path = "Weekly_#{ time.day / 7 + 1 }" # Weekly_1 thru Weekly_5
      else
        # store a daily
        path = time.strftime '%A'             # Monday thru Saturday
      end
    else
      # store an hourly
      path = "Hourly_#{ time.hour % 4 + 1 }"  # Hourly_1 thru Hourly_4
    end
    storage.path = "~/backups/#{ path }"
  end
end
```

Then simply setup cron to run the job every hour.  
Note that this will require space for 27 full backups.  
You could use a different `storage.host` for the monthly, weekly, etc...  
Remember that for `:ssh_daemon` and `:rsync_daemon` modes, each of these paths must already exist.

Or of course, think of your own use cases (and let me know if you figure out any good ones!).

Local Storage (Copy)
--------------------

``` rb
store_with Local do |local|
  local.path = '~/backups/'
  local.keep = 5
end
```

If multiple Storage options are configured for your backup, then the Local Storage option should be listed **last**.
This is so the Local Storage option can transfer the final backup package file(s) using a _move_ operation.
If you configure a Local Storage and it is _not_ the last Storage option listed in your backup model, then a warning
will be issued and the final backup package file(s) will be transferred locally using a _copy_ operation. This is due to
the fact that the each Storage configured is performed in the order in which you configure it in you model.

Storage File Size Restrictions
-----------------------------
Most storage services place restrictions on the size of files being stored.
To work around these limits, see the [Splitter](Splitter) page.

Storage Cycling
---------------
Each Storage (except for RSync) supports the `keep` setting, which specifies how many backups to keep at this location.

``` rb
store_with SFTP do |sftp|
  sftp.keep = 5
end
```

Once the `keep` limit has been reached, the oldest backup will be removed.

Note that if `keep` is set to 5, then the 6th backup will be transferred and stored, _before_ the oldest is removed.

For more information, see the [Cycling](https://github.com/meskyanichi/backup/wiki/Cycling) page.

Default Configuration
=====================

If you are backing up to multiple storage locations, you may want to specify default configuration so that you don't
have to rewrite the same lines of code for each of the same storage types. For example, say that the Amazon S3 storage
always has the same `access_key_id` and `secret_access_key`. You could add the following to your `~/Backup/config.rb`:

``` rb
Backup::Storage::S3.defaults do |s3|
  s3.access_key_id     = "my_access_key_id"
  s3.secret_access_key = "my_secret_access_key"
end
```

So now for every S3 database you wish to back up that requires the `access_key_id` and `secret_access_key` to be filled
in with the defaults we just specified above, you may omit them in the actual `store_with` block, like so:

``` rb
store_with S3 do |s3|
  s3.bucket = "some-bucket"
  # no need to specify access_key_id
  # no need to specify my_secret_access_key
end
```

You would set defaults for `CloudFiles` by using:

``` rb
Backup::Storage::CloudFiles.defaults do |storage|
  # ...and so forth for every supported storage location.
end
```