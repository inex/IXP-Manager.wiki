IXP Manager requires a MySQL(*) database. In this step we will just create the database and access details, in a later step we will use Doctrine to create the schema.

(*) Doctrine ORM uses a Database Abstraction Layer (DBAL) meaning that [any supported database](http://www.doctrine-project.org/projects/dbal.html) by Doctrine should work fine but we have used MySQL / MariaDB exclusively and do not support any others. Nor do we guarantee that at some point we will start using MySQL specific features.


## Database and User Creation

Use whatever means you like to create a database and user for IXP Manager. For example:

    $ mysql -u root -p
    mysql> CREATE DATABASE `ixp` CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_unicode_ci';
    mysql> GRANT ALL ON `ixp`.* TO `ixp`@`127.0.0.1` IDENTIFIED BY 'password';
    mysql> GRANT ALL ON `ixp`.* TO `ixp`@`localhost` IDENTIFIED BY 'password';
    mysql> FLUSH PRIVILEGES;

If you get an error above in relation to `utfmb4`, it's probably because you're running MySQL < 5.5.3 (and you should upgrade!). As an alternative you can:

    mysql> CREATE DATABASE `ixp` CHARACTER SET = 'utf8' COLLATE = 'utf8_unicode_ci';

## Schema Diagrams

Schema diagrams are available [here](https://github.com/inex/IXP-Manager/tree/master/data/schemas).

## Next Step

Continue you installation with [Configuring IXP Manager](Installation-04-Configuration).