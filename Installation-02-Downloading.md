When downloading and installing IXP Manager, you should fork and clone directly from Github.

In this documentation, we will assume you choose to fork and clone from Github.

## Forking and / or Cloning from Github

**First, read [this page about forking vs. cloning IXP Manager](Forking-vs.-Cloning). From that page, you'll have an appropriate `$CLONE_URL` for below.**

Now, log into the server where you wish to install IXP Manager.

Move to the directory where you wish to store the source. Note that it **should not** be checked out into any web exposed directory (e.g. do not checkout to `/var/www`). In my case, I'm going to use `/usr/local/ixp` so I:

    cd /usr/local
    git clone {$CLONE_URL} ixp

If you have not forked, you can skip to [the third party libraries section below](https://github.com/inex/IXP-Manager/wiki/Installation-02-Downloading#install-third-party-libraries).

If you have forked, you should try to avoid using your own **master** branch and keep that for pulling conflict free updates from INEX's canonical repository. Instead, create a new branch now for your own IXP:

    cd /usr/local/ixp
    git checkout -b production
    git push origin production

You can now develop / edit your production branch and push changes back to your own fork on GitHub.

Also, if you have forked, add a remote for the INEX canonical repository as well:

    git remote add inex https://github.com/inex/IXP-Manager.git

## Install Third Party Libraries

IXP Manager requires a number of third party libraries as outlined in the [requirements page](https://github.com/inex/IXP-Manager/wiki/Installation---Requirements).

Some of the required libraries (especially Zend, Smarty and Doctrine) are often available as packages with Linux / BSD distributions. While you are free to use these packaged versions and link to them from the `library/` directory, this is not recommended as these may (and often are) updated out of step with IXP Manager - so, for maximum stability you are strongly advised to use out methods below.

All of the libraries bar one are included as git submodules and can be installed by executing the following commands:

    cd /usr/local/ixp
    git submodule init
    git submodule update

This will download and install all the required libraries under `library/`.

Doctrine ORM 2.3 is installed using PHP PEAR:

    pear channel-discover pear.symfony.com
    pear channel-discover pear.doctrine-project.org
    pear install doctrine/DoctrineORM

I've found a quirk here which requires a symbolic link to be added. Find the Doctrine directory where the above was installed:

* for Ubuntu: `/usr/share/php/Doctrine`
* for FreeBSD: `/usr/local/share/pear/Doctrine`
* for Mac OS/X: `/usr/lib/php/pear/Doctrine`
* for Mac OS/X via Brew: `/usr/local/Cellar/phpXX/x.x.x/lib/php/Doctrine`

and then (using Ubuntu as an example):

    cd /usr/share/php/Doctrine
    ln -s ../Symfony


## Next Step

Continue your installation with [Creating a Database](Installation-03-Database-Creation).