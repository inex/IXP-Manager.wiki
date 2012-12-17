When downloading and installing IXP Manager, you can download a tarball from the [download manager](https://github.com/inex/IXP-Manager/downloads) or you can clone directly from Github.

In this documentation, we will assume you choose to clone from Github.

## Cloning from Github

Log into the server where you wish to install IXP Manager.

Move to the directory where you wish to store the source. Note that it **should not** be checked out into any web exposed directory (e.g. do not checkout to `/var/www`). In my case, I'm going to use `/usr/local/ixp` so I:

    cd /usr/local
    git clone git@github.com:inex/IXP-Manager.git ixp

or using https:

    cd /usr/local
    git clone https://github.com/inex/IXP-Manager.git ixp

As it stands, there are two branches of interest:

* **master** - this reflects tagged stable releases as found in the `.tar.gz` downloads. Use this if you want a stable system.
* **develop** - the branch under active development. Use this if you want the latest but possibly unstable updates.

Regularly *pulling* from either will keep you up to date. Any other branches are typically feature branches representing work in progress.

If you plan to use *master* then nothing further is required. To use *develop*, switch your clone to that branch:

    cd /usr/local/vimbadmin
    git checkout develop

It is strongly advised that you use the master branch. Any code under active development will be merged into master when it is considered ready.


## Install Third Party Libraries

IXP Manager requires a number of third party libraries as outlined in the [requirements page](https://github.com/inex/IXP-Manager/wiki/Installation---Requirements).

Some of the required libraries (especially Zend, Smarty and Doctrine) are often available as packages with Linux / BSD distributions. You are free to use these packaged versions and link to them from the `library/` directory. However, these may (and often are) updated out of step with IXP Manager - so, for maximum stability you are strongly advised to use out methods below.

All of the libraries bar one can be installed by executing the following commands:

    cd /usr/local/ixp
    ./bin/library-init.sh

This will download and install all the required libraries under `library/`.

These libraries can be updated later using `bin/library-update.sh`.

Doctrine ORM 2.3 is installed using PHP PEAR:
    
    pear channel-discover pear.symfony.com
    pear channel-discover pear.doctrine-project.org
    pear install doctrine/DoctrineORM-2.3.0

I've found a quirk here which requires a symbolic link to be added. Find the Doctrine directory where the above was installed:

* for Ubuntu: `/usr/share/php/Doctrine`
* for FreeBSD: 1/usr/local/share/pear/Doctrine`

and then (using Ubuntu as an example):

    cd /usr/share/php/Doctrine
    ln -s ../Symfony


## Next Step

Continue you installation with [Creating a Database](Installation-03-Database-Creation).