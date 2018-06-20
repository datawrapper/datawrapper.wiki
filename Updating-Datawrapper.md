Feel free to update or extend these instructions.

* Note the version you're updating from 
* Update code base from repository
* You need to get your database schema up-to-date. In `scripts/migrate/sql` we are documenting all the schema changes. Run all the scripts with versions higher than your old version. 
* Run `composer install` and `composer dumpautoload`
* Run `npm install`
* Run `grunt`
