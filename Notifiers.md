Notifiers
=========

**Currently supported notifiers:**

- Mail
- Twitter
- Campfire
- Prowl
- Hipchat
- Pushover
- HttpPost

Examples
--------

The following examples should be placed in your Backup configuration file.

``` rb
Backup::Model.new(:my_backup, 'My Backup') do
  # examples go here...
end
```

Mail
-------

``` rb
notify_by Mail do |mail|
  mail.on_success           = true
  mail.on_warning           = true
  mail.on_failure           = true

  mail.from                 = 'sender@email.com'
  mail.to                   = 'receiver@email.com'
  mail.address              = 'smtp.gmail.com'
  mail.port                 = 587
  mail.domain               = 'your.host.name'
  mail.user_name            = 'sender@email.com'
  mail.password             = 'my_password'
  mail.authentication       = 'plain'
  mail.encryption           = :starttls
end
```

This will make `sender@email.com` send an email to `receiver@email.com` every time a Backup process ends.

To receive an email only if a problem occurs, use:

``` rb
  mail.on_success           = false
  mail.on_warning           = true
  mail.on_failure           = true
```

`on_warning` notifications are sent when warnings occur, but the backup process was still successful.
`on_success` implies `on_warning`. If `on_success` is `true`, then warning notifications will be sent regardless of the
setting of `on_warning`.

To ignore warnings and only receive an email if the backup process fails, use:

``` rb
  mail.on_success           = false
  mail.on_warning           = false
  mail.on_failure           = true
```

**Attached Log File**

By default, `on_warning` and `on_failure` notifications will have a copy of Backup's log file attached. If you wish to
have the log file attached to `on_success` notifications, or not attached to others, you can configure this using
`send_log_on`.

```rb
  mail.send_log_on = [:warning, :failure] # default setting
  mail.send_log_on = [:success, :warning, :failure] # attach to all notifications
  mail.send_log_on = [] # attach to none
```

**SMTP Connection Security**

`mail.encryption` may be set to `:starttls` to use `STARTTLS` to upgrade the initial connection to `SSL/TLS`.  
It may also be set to `:ssl` (or `:tls`) to initiate a direct `SSL/TLS` connection.  
For no encryption (default), set to `:none`.


**Other Delivery Methods**


The Mail Notifier uses the [Mail][] library. Mail notifications are sent using [Mail::SMTP][] by default,
but the [Mail::Sendmail][], [Mail::Exim][] and [Mail::FileDelivery][] delivery methods are also supported.

* To use [Mail::Sendmail][], use the following:

``` rb
notify_by Mail do |mail|
  mail.on_success           = true
  mail.on_warning           = true
  mail.on_failure           = true

  mail.delivery_method      = :sendmail
  mail.from                 = 'sender@email.com'
  mail.to                   = 'receiver@email.com'

  # optional settings:
  mail.sendmail_args        # string of arguments to to pass to `sendmail`
end
```

**Note:** `sendmail_args` will _override_ the defaults set by [Mail::Sendmail][].
See the source for [Mail::Sendmail:initialize][] for details.

* To use [Mail::Exim][], use the following:

``` rb
notify_by Mail do |mail|
  mail.on_success           = true
  mail.on_warning           = true
  mail.on_failure           = true

  mail.delivery_method      = :exim
  mail.from                 = 'sender@email.com'
  mail.to                   = 'receiver@email.com'

  # optional settings:
  mail.exim_args            # string of arguments to to pass to `exim`
end
```

**Note:** `exim_args` will _override_ the defaults set by [Mail::Exim][].
See the source for [Mail::Sendmail:initialize][] for details,
as [Mail::Exim][] inherits it's constructor from [Mail::Sendmail][].

* To use [Mail::FileDelivery][], use the following:

``` rb
notify_by Mail do |mail|
  mail.on_success           = true
  mail.on_warning           = true
  mail.on_failure           = true

  mail.delivery_method      = :file
  mail.from                 = 'sender@email.com'
  mail.to                   = 'receiver@email.com'
  mail.mail_folder          = '/path/to/store/emails' # default: ~/Backup/emails
end
```

Twitter
-------

``` rb
notify_by Twitter do |tweet|
  tweet.on_success = true
  tweet.on_warning = true
  tweet.on_failure = true

  tweet.consumer_key       = 'my_consumer_key'
  tweet.consumer_secret    = 'my_consumer_secret'
  tweet.oauth_token        = 'my_oauth_token'
  tweet.oauth_token_secret = 'my_oauth_token_secret'
end
```

In order to use [Twitter](http://twitter.com/) as a notifier you will need a Twitter account.
Once you create a Twitter account for the notifier,
you need to [register a new application](http://dev.twitter.com/apps) for your Twitter account.
After registering an application you will acquire the following credentials:

* `consumer_key`
* `my_consumer_secret`
* `my_oauth_token`
* `my_oauth_token_secret`

You can find these credentials on your application's pages.

Campfire
--------

``` rb
notify_by Campfire do |campfire|
  campfire.on_success = true
  campfire.on_warning = true
  campfire.on_failure = true

  campfire.api_token = 'my_token'
  campfire.subdomain = 'my_subdomain'
  campfire.room_id   = 'the_room_id'
end
```

In order to use [Campfire](http://campfirenow.com/) as a notifier you will need a Campfire account.
Once you create a Campfire account for the notifier, you need to create a room and take note of its id (*room_id*)
(https://<your-subdomain>.campfirenow.com/room/<room_id>), get your *api authentication token* from the "My info" page,
and take note of your *subdomain* (https://<your-subdomain>.campfirenow.com/).

Long story short, this is the information you will need:

* `api authentication token`
* `subdomain`
* `room id`


Prowl
---------
``` rb
notify_by Prowl do |prowl|
  prowl.on_success = true
  prowl.on_warning = true
  prowl.on_failure = true

  prowl.application = 'my_application'  # Example: Server Backup
  prowl.api_key     = 'my_api_key'
end
```

Prowl is an iOS push notification gateway. Backup can connect to Prowl and deliver success and/or failure notifications
directly to your iOS device. All you need is a [Prowl](http://www.prowlapp.com/) account. Go to the _API keys_ tab after
registration, generate a key and copy/paste it into your notifier configuration.


Hipchat
-------
``` rb
notify_by Hipchat do |hipchat|
  hipchat.on_success = true
  hipchat.on_warning = true
  hipchat.on_failure = true

  hipchat.success_color = 'green'
  hipchat.warning_color = 'yellow'
  hipchat.failure_color = 'red'

  hipchat.token = 'hipchat api token' # required
  hipchat.from = 'DB Backup' # required
  hipchat.rooms_notified = ['activity'] # required
end
```

Hipchat is a hosted private chat service. Backup can connect to Hipchat to post notices in room via the API. To get an
API token, you must be logged in as an admin. Click the _Group Admin_ tab at the top, then click _API_ and then create a
new token for backup. A "notification" key type is sufficient.

The Hipchat notifier can notify on multiple rooms that you specify by name. `rooms_notified` may be set using a single
room name (`hipchat.rooms_notified = 'my_room'`), a comma-delimited list of names (`hipchat.rooms_notified = 'my_room,
another room'`), or an Array of names (as shown above).

Please see the [Hipchat API documents](https://www.hipchat.com/docs/api/method/rooms/message) for a list of available colors.


Pushover
--------
``` rb
notify_by Pushover do |pushover|
  pushover.on_success = true
  pushover.on_warning = true
  pushover.on_failure = true

  pushover.user = 'USER_KEY' # required
  pushover.token = 'API_KEY' # required
  pushover.title = 'The message title' # optional
  pushover.device = 'The device identifier' # optional
  pushover.priority = '1' # optional
end
```

Pushover is a platform for sending and receiving push notifications to Android and iOS devices. Authentication requires the supply of
two keys; an Application (API) token and a user token. Every connected device will require a device name which can then be used for
targeting push notifications.

Messages sent through this notifier are restricted to 512 characters including the supplied title. Applications can send a maximum
of 7,500 messages per month per application (API) key.

Please read the [Pushover API documentation](https://pushover.net/api) for further details of the configuration parameters. Registration
is free, but you do need to purchase the device clients.


HttpPost
--------

```rb
notify_by HttpPost do |post|
  post.on_success = true
  post.on_warning = true
  post.on_failure = true

  # URI to post the notification to.
  # Port may be specified if needed.
  # If Basic Authentication is required, supply user:pass.
  post.uri = 'https://user:pass@your.domain.com:8443/path'

  ##
  # Optional
  #
  # Additional headers to send.
  # post.headers = { 'Authentication' => 'my_auth_info' }
  #
  # Additional form params to post.
  # post.params = { 'auth_token' => 'my_token' }
  #
  # Successful response codes. Default: 200
  # post.success_codes = [200, 201, 204]
  #
  # Defaults to true on most systems.
  # Force with +true+, disable with +false+
  # post.ssl_verify_peer = false
  #
  # Supplied by default. Override with a custom 'cacert.pem' file.
  # post.ssl_ca_file = '/my/cacert.pem'
end
```

The `HttpPost` Notifier allows you to POST the result status of your backup to the URI of your choosing.

By default, the notifier will post the following parameters:

- `status`

  The value of `status` will be one of `success`, `warning` or `failure`.

- `message`

  If your backup model was defined as `Backup::Model.new(:my_backup, 'My Backup')`, then a success message
  would be `Backup::Success My Backup (my_backup)`. The `message` may be overridden in `params`. If set to
  `nil`, then the `message` parameter will not be sent.

Notifiers are retried if failures occur, and therefore `success_codes` should be set to the return codes
that would be acceptable for your POST. By default, only a return code of `200` will be considered successful.
Any other return code would cause Backup to retry sending the notification.


Nagios
------

```rb
notify_by Nagios do |nagios|
  nagios.on_success = true
  nagios.on_warning = true
  nagios.on_failure = true

  nagios.nagios_host  = 'nagioshost'
  nagios.nagios_port  = 5667
  nagios.service_name = 'My Backup'
  nagios.service_host = 'backuphost'
end
```

The Nagios Notifier allows you to send notifications to a central monitoring server running [Nagios](http://www.nagios.org/).
It uses the [NSCA][] (Nagios Service Check Acceptor) addon, available from the [Nagios SourceForge][] project page.
The Notifier sends `service_host`, `service_name`, the model's exit status code and a message to the `nagios_host`.

Model exit status codes are:

  - **0**: Successful
  - **1**: Successful with Warnings
  - **2**: Failed, but other triggers will be processed.
  - **3**: Failed, no other triggers will be processed.

[NSCA]: http://exchange.nagios.org/directory/Addons/Passive-Checks/NSCA--2D-Nagios-Service-Check-Acceptor/details
[Nagios SourceForge]: http://sourceforge.net/projects/nagios/files/

Default Configuration
=====================

If you are planning to set up a Mail notifier for multiple Backup processes, it'll become quite verbose and redundant,
very quickly. Consider setting up some default configuration. For example, if in most cases you want to use the same
"sender" to send email notifications, you could set up a default Mail configuration, like so:

``` rb
Backup::Notifier::Mail.defaults do |mail|
  mail.from                 = 'sender@email.com'
  mail.to                   = 'receiver@email.com'
  mail.address              = 'smtp.gmail.com'
  mail.port                 = 587
  mail.domain               = 'your.host.name'
  mail.user_name            = 'sender@email.com'
  mail.password             = 'my_password'
  mail.authentication       = 'plain'
  mail.encryption           = :starttls
end
```

So now, every time you wish to setup Mail notifications for a Backup process,
you only have to define the following inside the Backup::Model block:

``` rb
notify_by Mail
```

Then you won't have to specify all the SMTP configuration, sender, receiver, credentials, etc.
It will always use the defaults unless you explicitly overwrite them within the `notify_by` block.

For example, the `on_success`, `on_warning` and `on_failure` notifications are always `true` by default.
To turn off `on_success` notifications, use:

``` rb
notify_by Mail do |mail|
  mail.on_success = false
end
```

Notifier Failures
=================

By default, all notifiers are configured to retry failed attempts 10 times, pausing 30 seconds between each retry.
These defaults may be adjusted using `max_retries` and `retry_waitsec`.

```rb
notify_by Mail do |mail|
  mail.max_retries = 5
  mail.retry_waitsec = 60
end
# OR...
Backup::Notifier::Mail.defaults do |mail|
  mail.max_retries = 5
  mail.retry_waitsec = 60
end
```

All retry attempts will be logged. If a notifier exceeds `max_retries`, the failure will be logged.
Notifier failures will not cause your backup job to fail, or change the exit status of `backup perform`.

It's recommended that you setup at least one notifier to send `on_success` notifications.
If you only setup `on_failure` notifications, your backup and notifier could fail due to some network issue and you
would never know it.

[Mail]: http://rubydoc.info/gems/mail/frames
[Mail::SMTP]: http://rubydoc.info/gems/mail/Mail/SMTP
[Mail::Sendmail]: http://rubydoc.info/gems/mail/Mail/Sendmail
[Mail::Exim]: http://rubydoc.info/gems/mail/Mail/Exim
[Mail::FileDelivery]: http://rubydoc.info/gems/mail/Mail/FileDelivery
[Mail::Sendmail:initialize]: http://rubydoc.info/gems/mail/Mail/Sendmail:initialize