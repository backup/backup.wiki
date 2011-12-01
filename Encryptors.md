Encryptors
==========

**Currently supported encryptors:**

- OpenSSL
- GPG


Examples
--------

Below are examples you can copy/paste in to your "Backup" configuration file.
These blocks should be placed between `Backup::Model.new(:my_backup, 'My Backup') do` and `end`.

OpenSSL
-------

``` rb

Create a password-protected backup file with `my_password` as the password.

encrypt_with OpenSSL do |encryption|
  encryption.password = 'my_password'
  encryption.base64   = true
  encryption.salt     = true
end
```

Or if you prefer to read the password from a file on the filesystem:

``` rb
encrypt_with OpenSSL do |encryption|
  encryption.password_file = '/path/to/password/file'
  encryption.base64        = true
  encryption.salt          = true
end
```

This will encrypt your backup file using OpenSSL. Ensure OpenSSL is installed on your machine. It usually is by default. Additional options you can set are the `encryption.base64` and `encryption.salt`, both are booleans. `encryption.base64` makes encrypted backups readable in text editors, emails, etc. `encryption.salt` improves the security. OpenSSL encrypts the backups using the 256bit AES encryption cipher.

### Decrypting OpenSSL

To **decrypt** an OpenSSL encrypted backup file, "Backup" provides a CLI command for doing so.

``` sh
backup decrypt --encryptor openssl --base64 --salt --password-file <path/to/password/file> --in <encrypted_file> --out <decrypted_file>
```

If you set the `encryption.base64` to `false`, then don't use the `--base64` flag when decrypting. Once you run this command you will be prompted for the password you specified in the Backup configuration file. When you fill in the correct password, the backup file will be decrypted to the location you specified with the `--out` option. You can also use `--password-file` to provide the password.


GPG
---

``` rb
encrypt_with GPG do |encryption|
  encryption.key = <<-KEY
    -----BEGIN PGP PUBLIC KEY BLOCK-----
    Version: GnuPG v1.4.11 (Darwin)

        <Your GPG Public Key Here>
    -----END PGP PUBLIC KEY BLOCK-----
  KEY
end
```

To use GPG you need to have a GPG encryption (public, private) key pair.

To generate a new GPG key to use with the Backup gem, issue the following command:

``` sh
gpg --gen-key
```

And follow the instructions. Usually the defaults are fine. Once the keys have been generated you may issue the following commands to confirm they were successfully created.

``` sh
gpg --list-keys
gpg --list-secret-keys
```

If you see your keys in the list, it means it successfully generated the keys. Now, in order to get ahold of the long (public) key which you need to paste in to the Backup configuration file, issue the following command:

``` sh
gpg -a --export [EMAIL]
```

`EMAIL` being the email you specified when generating the keys.

Now copy/paste the key in to the Backup configuration file and you should be good to go. Be sure to store your keys in a safe place, otherwise you will not be able to decrypt your backups.

### Decrypting GPG

Assuming you still have your GPG keys on your machine and want to decrypt a backup file, you can do so by issuing the following command:

``` sh
backup decrypt --encryptor gpg --in <encrypted_file> --out <decrypted_file>
```

You will then be prompted for your password (the password you specified when generating your gpg keys). If you fill in the password correctly, the target backup will be decrypted to the path specified with the `--out` option.


Default Configuration for each encryptor
========================================

If you are planning to encrypt multiple backups, especially with GPG, your configuration file may become extremely verbose and long. If you are using the same GPG key to encrypt multiple backups, it is a good idea to set it as a default, using Backup's default configuration.

``` rb
Backup::Configuration::Encryptor::GPG.defaults do |encryption|
  encryption.key = <<-KEY
    -----BEGIN PGP PUBLIC KEY BLOCK-----
    Version: GnuPG v1.4.11 (Darwin)

    mQENBE12G/8BCAC4mnlSMYMBwBYTHe5zURcnYYNCORPWOr0iXGiLWuKxYtrDQyLm
    X2Nws44Iz7Wp7AuJRAjkitf1cRBgXyDu8wuogXO7JqPmtsUdBCABz9w5NH6IQjgR
    WNa3g2n0nokA7Zr5FA4GXoEaYivfbvGiyNpd6P4okH+//G2p+3FIryu5xz+89D1b
    =Yvhg
    -----END PGP PUBLIC KEY BLOCK-----
  KEY
end
```

So now, every time you wish to encrypt a backup with GPG and the above GPG key, all you have to add in to your configuration file is the following:

``` sh
encrypt_with GPG
```

Since the only option you normally specify for GPG is the GPG public key, there are no other options left to fill in and you just specify the above one-liner and it'll use the default GPG public key you specified.

You can set defaults for OpenSSL by changing the `Backup::Configuration::Encryptor::GPG.defaults` to `Backup::Configuration::Encryptor::OpenSSL.defaults`.