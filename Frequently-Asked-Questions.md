**Q: I always get a database error, what am I doing wrong?**

A: Check your database configuration at `application/config/database.php`. Make sure that you have the right host, username, and password. Also make sure that the database name you entered exists.

**Q: I can’t upload photos, logos, or import voters!**

A: Make sure that your web server has write permissions on your `public/uploads/pictures/`, `public/uploads/logos/`, or `public/uploads/csvs/` respectively.

**Q: I encountered an error saying "In order to use the Session class you are required to set an encryption key in your config file", what should I do?**

A: Open `application/config/config.php` and set `$config['encryption_key']`.  To quote `http://codeigniter.com/user_guide/libraries/encryption.html`,

```
To take maximum advantage of the encryption algorithm, your key should be 32
characters in length (128 bits). The key should be as random a string as you can
concoct, with numbers and uppercase and lowercase letters. Your key should not be a
simple text string. In order to be cryptographically secure it needs to be as
random as possible.
```