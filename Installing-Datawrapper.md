This is how you can install Datawrapper on your own server.

### Prerequisites
* Apache (with mod_rewrite and .htaccess enabled)
* PHP > 5.2
* MySQL server

Note that Datawrapper is designed to run on its own domain, so running it inside a sub-directory (e.g. ``http://localhost/datawrapper``) won't work.

### Webserver configuration

Datawrapper needs two 

### Basic setup

1. Clone the Datawrapper repository to your server or download and unpack the repository as ZIP file.
2. Configure a new domain for your Datawrapper instance, for instance by adding a virtual host in your Apache config (e.g. http://datawrapper.local). The domain must point to the /www directory in the Datawrapper repository. Make sure to also add the new domain to your hosts file.
3. Create the configuration file by copying config.yaml.template to config.yaml, edit the file, and change domain and chart_domain and the email addresses.
4. Make sure the web server process has write access to the following directories:
  - charts/static
  - charts/data
  - charts/data/tmp
  - charts/images
  - vendor/htmlpurifier/standalone/HTMLPurifier/DefinitionCache/Serializer
5. Create a new MySQL database. Initialize the table schema using /lib/core/build/sql/schema.sql.
6. Copy lib/core/build/conf/datawrapper-conf.php.master to lib/core/build/conf/datawrapper-conf.php and update your database settings (dbname, user, password) according to your server configuration.
7. Open the Datawrapper domain in a web browser. You should now see  something like "You have successfully installed Datawrapper.".

### Configure datawrapper cronjobs

Datawrapper plugins might want to do maintenance tasks on a regular basis, such as cleaning up files every day. To make them work properly you need to configure a set of cron jobs:

```crontab
# execute datawrapper cronjobs
0 0 * * *       php /path/to/datawrapper/scripts/hook.php cron_daily
55 * * * *      php /path/to/datawrapper/scripts/hook.php cron_hourly
0,30 * * * *    php /path/to/datawrapper/scripts/hook.php cron_half_hourly
0,15,30,45 * * * *  php /path/to/datawrapper/scripts/hook.php cron_quarter_hourly
0,5,10,15,20,25,30,35,40,45,50,55 * * * * php /path/to/datawrapper/scripts/hook.php cron_five_minutely
* * * * *       php /path/to/datawrapper/scripts/hook.php cron_minutely
```

### Configure background daemon
* Run daemon for running background tasks