With 1.3.2 Datawrapper supports a higher level of password storage security. Now the passwords can be hashed with a second, secrete auth key.

To enable this second level of security you must do the following steps:

1. Create a backup of your database, so if something goes wrong you can restore the old passwords.
2. In your config.yaml add the following line. Please replace *YOUR_PRIVATE_...* with your own secret key.
   ```yaml
   secure_auth_key: "YOUR_PRIVATE_SECURITY_AUTH_KEY"
   ```
3. cd to ``/scripts/migrate/`` and run
   ```
   php secure_passwords.php
   ```
   This will hash all existing password hashs with the new secure key.



