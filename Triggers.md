Triggers
========

This is how you invoke a backup procedure.

Install the Backup gem:

    $ gem install backup

And invoke the backup procedure with:

    $ backup perform --trigger my_backup

If you want to invoke multiple backups at the same time:

    $ backup perform --triggers my_backup_1,my_backup_2,my_backup_3

then provide multiple triggers, each separated by a comma. These will not invoke asynchronous, but in order, one after one in the order specified.