IXP-Manager supports to generate config files for IXP route servers based on the [The BIRD Internet Routing Daemon](http://bird.network.cz/).

## Setting Up Your Server for Config File generation

[Install IRR Tool Set](http://irrtoolset.isc.org/wiki/IRRToolSetInstallation)

apt-get install libtemplate-perl

## IXP Manager Configuration

Currently there are a couple of scripts and templates to control the config file generation for the
route server configs. 

    ${APPLICATION_PATH}/tools/tt/routeserver-bird-config.tt
    ${APPLICATION_PATH}/tools/runtime/build-tt-member-configuration.pl 
    /usr/local/etc/ixpmanager.conf
    /usr/local/bin/peval-output-to-csv.sh
    ${APPLICATION_PATH}/tools/runtime/do-build-rs-configuration-bird.sh

## Bird Configuration

tbd