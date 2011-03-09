Automatic Backups
=================

Simple. Just use a cron task to invoke the Backup CLI.
I recommend you use the [Whenever Gem](https://github.com/javan/whenever), a Ruby gem that enables elegant syntax for managing the crontab.

A quick example of what you could do using the Whenever Gem.
Generate a `schedule.rb` file with the Whenever gem by issuing the following command:

    wheneverize .

Next, open the `config/schedule.rb` file and add the following:

    every 3.hours do
      command "backup -t my_backup"
    end

Save the file and run:

    whenever --update-crontab my_backup

This'll write to the crontab, telling the crontab to invoke the `backup -t my_backup` command every 3 hours.

Check out the Whenever gem's README and Wiki for more information.