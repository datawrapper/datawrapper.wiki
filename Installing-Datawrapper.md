This is how you can install Datawrapper on your own server.

### Prerequisites
* Apache (with mod_rewrite and .htaccess enabled)
* PHP > 5.2
* MySQL server

Note that Datawrapper is designed to run on its own domain, so running it inside a sub-directory (e.g. ``http://localhost/datawrapper``) won't work.

### Webserver configuration

Datawrapper needs two 

### Basic setup


Checkout the Datawrapper repository from Github.

* Copy config.yaml.template to config.yaml. At least you need to change domain and chart_domain and the email addresses.
* Make sure your domain points to /www/, not /.
* If you decide to host charts yourself (as opposed to S3 hosting), you need to configure a subdomain on your hosting (e.g.charts.example.org). Let the subdomain point to/charts/static/. This is were the published chart files will be stored.

* Create a new MySQL database for Datawrapper. Initialize tables using /lib/core/build/sql/schema.sql.
* In path /lib/core/build/conf/ copy datawrapper-conf.php.master to datawrapper-conf.php, and insert your database config (dbname, user, password)
* Make sure the following directories are writeable for the web server:
  * /charts/static
  * /charts/data
  * /charts/images
  * /vendor/htmlpurifier/standalone/HTMLPurifier/DefinitionCache/Serializer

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