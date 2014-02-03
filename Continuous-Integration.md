IXP Manager grew out of a code base and schema that started in the early '90s. Long before [test driven development](http://phpunit.de/) or [behaviour driven development](http://behat.org/) was fashionable for PHP. However, as IXP Manager is taking over more and more critical configuration tasks, we need to back fill some automated testing with continuous integration.

For this we have chosen [Travis-CI](https://travis-ci.org/inex/IXP-Manager) which provides free cloud based CI linked with GitHub for open source projects. Our current build status is: [![Build Status](https://travis-ci.org/inex/IXP-Manager.png?branch=master)](https://travis-ci.org/inex/IXP-Manager)

We won't be aggressively writing tests for the existing codebase but will add tests as appropriate as we continue development. What follows is some basic instructions on how to set up tests and an overview (or links) to tests we have implemented.

## Setting Up phpunit Tests

**DISCLAIMER:** This is not a tutorial on unit testing, phpunit or anything else. If you have no experience with these tools, please read up on them elsewhere first.

Documentation by real example can be found via the [.travis.yml](https://github.com/inex/IXP-Manager/blob/master/.travis.yml) file and [the Travis data directory](https://github.com/inex/IXP-Manager/tree/master/data/travis-ci) which contains scripts, database dumps and configurations.

Testing assumes *a known good sample database* which contains a small mix of customers with different configuration options. You first need to create a database, add a database user, import this testing database and then configure an `application.ini` section for testing.

In MySQL:

```mysql
CREATE DATABASE ixp_ci CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_unicode_ci';;
GRANT ALL ON `ixp_ci`.* TO `ixp_ci`@`localhost` IDENTIFIED BY 'somepassword';
FLUSH PRIVILEGES;
```

Then import the sample database:

```sh
bzcat data/travis-ci/travis_ci_test_db.sql.bz2  | mysql -h localhost -u ixp_ci -psomepassword ixp_ci
```

Now, in your `application.ini`, add a section such as:

```ini
[ci : development]

resources.doctrine2.connection.options.dbname   = 'ixp_ci'
resources.doctrine2.connection.options.user     = 'ixp_ci'
resources.doctrine2.connection.options.password = 'somepassword'
resources.doctrine2.connection.options.host     = 'localhost'

resources.smarty.skin = "myskin"
```

Lastly, edit the [`phpunit.xml`](https://github.com/inex/IXP-Manager/blob/master/phpunit.xml) in the root directory and update as appropriate for your system with the following notes:

* `IXP_PHPUNIT_PREFIX` is the path under which IXP Manager is served by your web server. If using the PHP built in server (see below), leave as is. If, for example, your Apache configuration serves IXP Manager from `/ixp` then set it to `/ixp`.
* `IXP_PHPUNIT_API_URL` is the path to where the API is served from.
* `IXP_PHPUNIT_API_KEY` is set to an administrator key as per the included testing database. No need to change this.
* `IXP_PHPUNIT_HOMEDIR` - **change this** to the full path to your IXP Manager source code directory.

## Running Tests

Here we assume we are location in the base directory of where you cloned IXP Manager. First, update the application environment by editing `public/.htaccess` and setting:

    SetEnv APPLICATION_ENV ci

Start the built in PHP web server if you wish to use it:

    php -S 127.0.0.1:8080 -t public/

And then kick off the tests:

    phpunit

Sample output:

```
PHPUnit 3.7.28 by Sebastian Bergmann.

Configuration read from /Users/barryo/dev/IXP-Manager/phpunit.xml

..

Time: 917 ms, Memory: 3.00Mb

OK (2 tests, 25 assertions)
```

## Some Implemented Tests

* [Configuration Generation](CI - Configuration Generation)

