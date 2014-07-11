This is how you can install Datawrapper on your own server.

### Prerequisites
* Apache (with mod_rewrite and .htaccess enabled)
* PHP > 5.2
* MySQL server

Note that Datawrapper is designed to run on its own domain, so running it inside a sub-directory (e.g. ``http://localhost/datawrapper``) won't work.

### Basic setup

1. Clone the Datawrapper repository to your server or download and unpack the repository as ZIP file.
2. If Composer is not installed on your server, download and install it into the Datawrapper directory using ``curl -sS https://getcomposer.org/installer | php``.
3. Run ``php composer.phar install`` to download third-party libraries used by Datawrapper.
4. Configure a new domain for your Datawrapper instance, for instance by adding a virtual host in your Apache config (e.g. http://datawrapper.local). The domain must point to ``/www`` in the Datawrapper repository. Make sure to also add the new domain to your hosts file.
5. Configure a second virtual host for the Datawrapper charts, which are designed to be hosted separately from Datawrapper. You can setup the hostname http://chart.datawrapper.local and point it to ``/charts/static``. Later you can reach your local charts at http://chart.datawrapper.local/chart_id/.  
6. Create the configuration file by copying config.yaml.template to config.yaml, edit the file, and change domain and chart_domain and the email addresses.
7. Make sure the web server process has write access to the following directories:
  - charts/static
  - charts/data
  - charts/data/tmp
  - charts/images
  - vendor/htmlpurifier/standalone/HTMLPurifier/DefinitionCache/Serializer
8. Create a new MySQL database. Initialize the table schema using /lib/core/build/sql/schema.sql.
9. Copy lib/core/build/conf/datawrapper-conf.php.master to lib/core/build/conf/datawrapper-conf.php and update your database settings (dbname, user, password) according to your server configuration.
10. Install the core plugins by running ``php scripts/plugin.php install "*"``.
11. Run ``make`` once to build the JavaScript library.
12. Open the Datawrapper domain in a web browser. You should now see  something like "You have successfully installed Datawrapper.".

### Configure datawrapper cronjobs

You won't need this step to run Datawrapper.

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

