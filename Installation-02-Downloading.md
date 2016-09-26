When downloading and installing IXP Manager, you should fork and clone directly from Github.

In this documentation, we will assume you choose to fork and clone from Github.

## Forking and / or Cloning from Github

**First, read [this page about forking vs. cloning IXP Manager](Forking-vs.-Cloning). From that page, you'll have an appropriate `$CLONE_URL` for below.**

Now, log into the server where you wish to install IXP Manager.

Move to the directory where you wish to store the source. Note that it **should not** be checked out into any web exposed directory (e.g. do not checkout to `/var/www`). In my case, I'm going to use `/usr/local/ixp` so I:

    cd /usr/local
    git clone {$CLONE_URL} ixp

**NB: please checkout the v3.8 branch now as IXP Manager clone may use the in development v4 branch / master branch by default:**

    git checkout v3.8

For a discussion on this, see: https://www.inex.ie/pipermail/ixpmanager/2016-September/000834.html

Note that v3.8 was created as a temporary bridge pending official release of v4 as the Doctrine project removed PEAR support and so we needed to allow for Composer at the very end of v3's lifetime.

If you have not forked, you can skip to [the third party libraries section below](https://github.com/inex/IXP-Manager/wiki/Installation-02-Downloading#install-third-party-libraries).

If you have forked, you should try to avoid using your own **v3.8** branch and keep that for pulling conflict free updates from INEX's canonical repository. Instead, create a new branch now for your own IXP:

    cd /usr/local/ixp
    git checkout -b production
    git push origin production

You can now develop / edit your production branch and push changes back to your own fork on GitHub.

Also, if you have forked, add a remote for the INEX canonical repository as well:

    git remote add inex https://github.com/inex/IXP-Manager.git

## Install Third Party Libraries

IXP Manager requires a number of third party libraries as outlined in the [requirements page](https://github.com/inex/IXP-Manager/wiki/Installation---Requirements).

First, install Composer: https://getcomposer.org/download/

Then, run:

    cd /usr/local/ixp
    /path/to/composer.phar update


## Perl Libraries

While most standalone IXP Manager Perl scripts have been migrated to PHP, there are still a few left which depend on the IXP Manager perl library. This library should be installed on all servers which use any IXP Manager perl scripts.

To install this library, it is first necesssary to install the perl libraries listed in the [Installation Requirements](https://github.com/inex/IXP-Manager/wiki/Installation-01-Requirements).  Once this has been completed, the IXP Manager perl library can be installed using the following commands:

    cd $APPLICATION_PATH/tools/perl-lib/IXPManager
    perl Makefile.PL
    make install

Then copy and edit the configuration file to set the database connection settings:

    cp $APPLICATION_PATH/tools/perl-lib/IXPManager/ixpmanager.conf.dist /usr/local/etc/ixpmanager.conf
    joe /usr/local/etc/ixpmanager.conf                 # and set database settings

If you need to install the IXP Manager Perl library on another server which doesn't have IXP manager installed (e.g. route server, route collector, etc), you can easily create a library distribution tar file:

    cd $APPLICATION_PATH/tools/perl-lib/IXPManager
    make dist

This file can then be copied separately to the rest of IXP Manager.

## Next Step

Continue your installation with [Creating a Database](Installation-03-Database-Creation).