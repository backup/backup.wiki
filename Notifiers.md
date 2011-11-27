Notifiers
=========

**Currently supported notifiers:**

- Mail
- Twitter
- Campfire
- Presently
- Prowl
- Hipchat


Examples
--------

Below are examples you can copy/paste in to your "Backup" configuration file.
These blocks should be placed between `Backup::Model.new(:my_backup, 'My Backup') do` and `end`.

Mail
-------

``` rb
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
```

This will make `sender@email.com` send an email to `receiver@email.com` every time a Backup process ends with, or without any errors.

In case a Backup process succeeds without any errors, it'll notify `receiver@email.com` with a plain email.
In case a Backup process raises an error, it'll (try to) notify `receiver@email.com` with a more detailed email that includes the raised exception name, the backtrace, the Ruby version, the Backup Gem version, etc. for debugging purposes.


Twitter
-------

``` rb
notify_by Twitter do |tweet|
  tweet.on_success = true
  tweet.on_failure = true

  tweet.consumer_key       = 'my_consumer_key'
  tweet.consumer_secret    = 'my_consumer_secret'
  tweet.oauth_token        = 'my_oauth_token'
  tweet.oauth_token_secret = 'my_oauth_token_secret'
end
```

In order to use [Twitter](http://twitter.com/) as a notifier you will need a Twitter account. Once you create a Twitter account for the notifier, you need to [register a new application](http://dev.twitter.com/apps) for your Twitter account.
After registering an application you will acquire the following credentials:

* consumer_key
* my_consumer_secret
* my_oauth_token
* my_oauth_token_secret

You can find these credentials on your application's pages.


Campfire
--------

``` rb
notify_by Campfire do |campfire|
  campfire.on_success = true
  campfire.on_failure = true

  campfire.api_token = 'my_token'
  campfire.subdomain = 'my_subdomain'
  campfire.room_id   = 'the_room_id'
end
```

In order to use [Campfire](http://campfirenow.com/) as a notifier you will need a Campfire account. Once you create a Campfire account for the notifier, you need to create a room and take note of its id (*room_id*) (https://<your-subdomain>.campfirenow.com/room/<room_id>), get your *api authentication token* from the "My info" page, and take not of your *subdomain* (https://<your-subdomain>.campfirenow.com/). Long story short, this is the information you will need:

* api authentication token
* subdomain
* room id


Presently
---------

``` rb
notify_by Presently do |presently|
  presently.on_success = true
  presently.on_failure = true

  presently.subdomain = 'my_subdomain'
  presently.user_name = 'my_user_name'
  presently.password  = 'my_password'
  presently.group_id  = 'my_group_id' # optional
end
```

In order to use [Presently](http://www.presently.com/) as a notifier you will need a Presently account.


Prowl
---------
``` rb
notify_by Prowl do |prowl|
  prowl.on_success = true
  prowl.on_failure = true

  prowl.application = 'my_application'  # Example: Server Backup
  prowl.api_key     = 'my_api_key'
end
```

Prowl is an iOS push notification gateway. Backup can connect to Prowl and deliver success and/or failure notifications directly to your iOS device.
All you need is a [Prowl](http://www.prowlapp.com/) account. Go to the _API keys_ tab after registration, generate a key and copy/paste it into your notifier configuration.


Hipchat
-------
``` rb
notify_by Hipchat do |hipchat|
  hipchat.token = 'hipchat api token' # required
  hipchat.from = 'DB Backup' # required
  hipchat.rooms_notified = ['activity'] # required and should be an array
  hipchat.on_success = true
  hipchat.on_failure = true
  hipchat.success_color = 'green'
  hipchat.failure_color = 'red'
end
```

Hipchat is a hosted private chat service. Backup can connect to Hipchat to post notices in room via the API. To get an API token, you must be
logged in as an admin. Click the _Group Admin_ tab at the top, then click _API_ and then create a new token for backup. A "notification" key
type is sufficient.

The Hipchat notifier can notify on multiple rooms that you specify by name.

Please see the [Hipchat API documents](https://www.hipchat.com/docs/api/method/rooms/message) for a list of available colors.


Default Configuration for each notifier
=======================================

If you are planning to set up a Mail notifier for multiple Backup processes, it'll become quite verbose and redundant, very quickly. Consider setting up some default configuration. For example, if in most cases you want to use the same "sender" to send email notifications, you could set up a default Mail configuration, like so:

``` rb
Backup::Configuration::Notifier::Mail.defaults do |mail|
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
```

So now, every time you wish to setup Mail notifications for a Backup process, you only have to define the following inside the Backup::Model block

``` rb
notify_by Mail do |mail|
  mail.on_success = true
  mail.on_failure = true
end
```

and you won't have to specify all the SMTP configuration, sender, receiver, credentials, etc. It'll always use these as default unless you explicitly overwrite them within the `notify_by` block.