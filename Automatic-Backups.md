Automatic Backups
=================

Simple. Just use a cron task to invoke the Backup CLI.
I recommend you use [Whenever](https://github.com/javan/whenever), a Ruby Gem that allows you to write elegant syntax for managing the crontab.

A quick example of what you could do using the Whenever Gem.
Generate a `schedule.rb` file with the Whenever gem by issuing the following command:

``` sh
wheneverize .
```

Next, open the `config/schedule.rb` file and add the following:

``` rb
every 3.hours do
  command "backup perform -t my_backup"
end
```

Save the file and run:

``` sh
whenever --update-crontab my_backup
```

This'll write to the crontab, telling the crontab to invoke the `backup -t my_backup` command every 3 hours.

Check out the Whenever gem's README and Wiki for more information.