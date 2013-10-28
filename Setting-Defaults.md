Setting Defaults
================

Model Component Defaults
------------------------

The following Model components may have default values set:

  - Databases - `Database::MySQL`, etc...
  - Compressors - `Compressor::Gzip`, etc...
  - Encryptors - `Encryptor::GPG`, etc...
  - Storages - `Storage::S3`, etc...
  - Syncers - `Syncer::Cloud::S3`, `Syncer::RSync::Push`, etc...
  - Notifiers - `Notifier::Mail`, etc...

For example, in your `config.rb`:

``` rb
Notifier::Mail.defaults do |mail|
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

This allows you to add these components to any Model, with some or all options already set.

```rb
Model.new(:john_smith, 'John Smith Backup') do

  archive :user_music do |archive|
    archive.add '~/music'
  end

  # this will notify using the default settings
  notify_by Mail

  # this will use the defaults, except for the new recipient
  notify_by Mail do |mail|
    mail.to = 'john.smith@email.com'
  end

end
```

Any value you specify when defining your Model will override default values.

_Note that some components have settings that can not have default values._


Preconfigured Models
--------------------

If you have several Models that will always contain the same components,
you can preconfigure custom Models.

In your `config.rb`, _below your Component Defaults_:

```rb
preconfigure 'MyModel' do

  archive :user_pictures do |archive|
    archive.add '~/pictures'
  end

  notify_by Mail do |mail|
    mail.to = 'admin@email.com'
  end

end
```

You can now create multiple Models that will archive `~/pictures`, and notify you by mail.

```rb
MyModel.new(:john_smith, 'John Smith Backup') do

  archive :user_music do |archive|
    archive.add '~/music'
  end

  notify_by Mail do |mail|
    mail.to = 'john.smith@email.com'
  end

end
```
John Smith's backup will archive his `~/pictures` and `~/music` directories.  
It will then send a notification to both `admin@email.com` and `john.smith@email.com`.

```rb
MyModel.new(:mary_joe, 'Mary Joe Backup') do

  archive :user_documents do |archive|
    archive.add '~/documents'
  end

  notify_by Mail do |mail|
    mail.to = 'mary.joe@email.com'
  end

end
```
Mary Joe's backup will archive her `~/pictures` and `~/documents` directories.  
It will then send a notification to both `admin@email.com` and `mary.joe@email.com`.

It's important to understand that components you add within your Model will **add to** the preconfigured components.  
There are a few exceptions:

- split_into_chunks_of
- encrypt_with
- compress_with
- before/after hooks

Any of these used within your Model definition will override a preconfigured setting.

