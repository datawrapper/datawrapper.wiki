There are several tests you can perform to check Datawrapper is still functional:

All instructions assume that you are in your Datawrapper root directory.

## Testing the API

This test calls a couple of API functions to check they're working properly.

```bash
❯ cd test
❯ python api.test.py 
```

The result should look something like this, (of source using whatever domain you're testing on):

```txt
testing on http://datawrapper.local
...............
----------------------------------------------------------------------
Ran 15 tests in 26.359s

OK
```

## Testing a user session

This test simulates an entire user life-cycle, from browsing around as guest, signing up for an account, logging in, creating charts, and finally deleting that account again. Requires [casperjs](http://casperjs.org/).

```bash
❯ cd test/
❯ casperjs session.test.coffee 
```

## Testing charts in different browsers

At first you need to create a few test charts using ``create-test-charts.php``. The script will add a new user "test" who owns the charts for easier removal.

```bash
❯ cd scripts/
❯ php create_test_charts.php
To see the charts, please visit
http://datawrapper.local/admin/charts/12
```

Then you have several options. One is to login as "test" and check the charts yourself. The other is to use [Selenium Grid](http://selenium-grid.seleniumhq.org/) to run the tests automatically against multiple browsers and operating systems.