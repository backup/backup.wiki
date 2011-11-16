
**IMPORTANT** If you upgraded from Backup 3.0.19 or earlier versions, backup **cycling** is not backwards compatible. Your existing backup configuration in `config.rb` **is** compatible and will continue to work, but the cycling for files stored with Backup <= 3.0.19 will not. Cycling does of course work when all backups are stored with Backup >= 3.0.20. So for new installations on your servers it will just work, for upgrades be aware that currently uploaded files will not be removed automatically when you upgrade from Backup <= 3.0.19.

What does it do?
----------------

**Available as of Backup 3.0.20**

It removes the file size constraints of remote storage locations such as Amazon S3, Rackspace Cloud Files, Ninefold and Dropbox. For example, you cannot store files larger than 5GB in size on Amazon S3. You can now configure backup with `split_into_chunks_of(5000)` to tell Backup to split the entire backup file in to chunks of 5000 megabytes (5gb) before storing it to Amazon S3. So assuming your backup is 15GB in size, it will split the backup file in 3 chunks and upload them separately.


### Enabling backup splitting

Every Backup model now consists of a new option: `split_into_chunks_of(int)` in megabytes. For example, say you wish to split any backups that exceed 500 megabytes in size.

```ruby
Backup::Model.new(:my_backup, "My chunked backup in chunks of 500mb") do
  split_into_chunks_of(500)

  # ... the rest of the usual configuration: storages, syncers, encryptors, compressors, notifiers, etc.
end
```

Simply specify the `split_into_chunks_of(int)` in your Backup::Model and backup will ensure all files exceeding 500mb will be split to ensure no files larger than 500mb will be uploaded to the storage location(s).


### Assembling a backup that has been split in to multiple chunks

Just download the chunks you would like to assemble to your local or remote machine and perform the following `cat` command.

```shell
cat my-backup.tar.gz.enc-aa my-backup.tar.gz.enc-ab my-backup.tar.gz.enc-ac > my-backup.tar.gz.enc
```

The end result will be a fully assembled `my-backup.tar.gz.enc`.

A shorthand way of assembling a backup that has been split in to multiple chunks can be done like so:

```shell
cat my-backup.tar.gz.enc-a[a-c] > my-backup-tar.gz.enc
```
