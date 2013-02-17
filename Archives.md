Archives
========

**Archives support:**

- Files
- Directories


Examples
--------

The following examples should be placed in your Backup configuration file.

``` rb
Backup::Model.new(:my_backup, 'My Backup') do
  # examples go here...
end
```

Files and Folders
-----------------

The following creates a single `.tar` file called `my_archive.tar`

``` rb
archive :my_archive do |archive|
  # add a file
  archive.add '/path/to/a/file.rb'
  # add a folder (including sub-folders)
  archive.add '/path/to/a/folder/'
  # exclude a file
  archive.exclude '/path/to/a/excluded_file.rb'
  # exclude a folder (including sub-folders)
  archive.exclude '/path/to/a/excluded_folder/'
end
```

- You can archive as many files and folders as you like within the `archive` block
- You can have as many `archive` blocks as you like within your configuration file

The archive above would be saved as `archives/my_archive.tar`. If a [Compressor](Compressors) has been added to the
backup, then the output of the _tar_ command will be piped through the selected compressor. So, if Gzip is the
compressor, the output would be `archives/my_archive.tar.gz`.


Additional Tar Options
----------------------

Archives also have a `tar_options` method, which can be used to add additional options to the `tar` command used to
create the archive.

For example, to have `tar` follow symlinks and store extended attributes, you could use:

``` rb
archive :my_archive do |archive|
  archive.add '/path/to/a/file.rb'
  archive.tar_options '-h --xattrs'
end
```

**Note:** Do not add compression flags using `tar_options`. To compress your archives, add a [Compressor](Compressors).


Archiving Files That May Change
===============================

Creating an Archive that includes files that may change during the backup process may cause your backup to complete
_with Warnings_. If you have any [Notifiers](Notifiers) configured to send messages `on_success` or `on_warning`, you
will be notified that the job completed _with Warnings_.

Backup supports both **GNU** and **BSD** tar, and each will behave differently when the following actions occur.


File is Removed
---------------

If a file is _removed_ while it is being archived, **GNU** tar will detect this and issue a warning.
However, you may elect to ignore this warning by adding `--warning=no-file-removed` to your `tar_options`.

``` rb
archive :logs do |archive|
  archive.add '/var/apps/my_app/logs/'
  archive.tar_options '--warning=no-file-removed'
end
```

**BSD** tar will issue a warning if this occurs. There is no way to suppress this.

In all cases, the archive will continue to be created and the backup job will continue.
If warnings are issued, this will cause your backup to complete _with Warnings_.


File is Changed
---------------

If a file is _changed_ while it is being archived, **GNU** tar will detect this and issue a warning.
However, you may elect to ignore these warnings by adding `--warning=no-file-changed` to your `tar_options`.

``` rb
archive :logs do |archive|
  archive.add '/var/apps/my_app/logs/'
  archive.tar_options '--warning=no-file-changed'
end
```

Note that if you wish to have **GNU** tar ignore warnings when files are changed **or** removed, both options must be used.

``` rb
archive :logs do |archive|
  archive.add '/var/apps/my_app/logs/'
  archive.tar_options '--warning=no-file-changed --warning=no-file-removed'
end
```

**BSD** tar will _not_ issue a warning if this occurs.

In all cases, the archive will continue to be created and the backup job will continue.
If warnings are issued, this will cause your backup to complete _with Warnings_.


File or Folder Does Not Exist
-----------------------------

If a file or folder you have explicitly added using `archive.add` does not exist when the archive is performed, then
both **GNU** and **BSD** tar will output warnings. These warnings may not be suppressed. The archive will continue to be
created, and your backup will be completed _with Warnings_.

If possible, only add parent folders you know will exist. This way if files/folders are removed below the parent
_before_ the archive is performed, no warnings will occur. If they are removed _while_ the archive is being performed,
this will fall under the previous sections where suppressing warnings may be possible.


File or Folder is Not Readable
------------------------------

If any files or folders are encountered that can not be read, both **GNU** and **BSD** tar will output warnings.
These warnings may not be suppressed. The archive will continue to be created, and your backup will be completed _with Warnings_.
