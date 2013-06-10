**IXP Manager** uses [MRTG](http://oss.oetiker.ch/mrtg/) to poll switches and create traffic graphs for:

* aggregate (total) traffic over the entire exchange (all infrastructures);
* aggregate graphs for each infrastructure;
* aggregate graphs for each switch;
* aggregate graphs for inter-switch links; and
* aggregate and per port graphs for each member / customer.

Please ensure you have configured your port types correct as discussed in the *Port Types* section [of this page](Switch-and-Switch-Port-Management).

## Setting Up Your Server for Mrtg Collection

You need to install some basic packages for MRTG to work - on Ubuntu for example, install:

    apt-get install libconfig-general-perl libnetaddr-ip-perl mrtg

If you haven't already, install the Perl library for IXP Manager:

    cd tools/perl-lib/IXPManager
    perl Makefile.PL
    make install

Then copy and edit the configuration file to set the database connection settings:

    cp tools/perl-lib/IXPManager/ixpmanager.conf /usr/local/etc/
    joe /usr/local/etc/ixpmanager.conf #and set database settings

You also need a folder to store all MRTG files. For example:

    mkdir -p /srv/mrtg
    mkdir -p /srv/mrtg/members



