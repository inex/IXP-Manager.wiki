> **DEPRECATED IN V4**: please use the new framework for this - [see here](http://docs.ixpmanager.org/features/layer2-addresses/)


At an IXP, it can be extremely useful to have a quick look up table to see what member owns what MAC address - especially when they start injecting illegal packets into the exchange fabric.

We have a script, [update-l2database.pl](https://github.com/inex/IXP-Manager/blob/master/tools/runtime/l2database/update-l2database.pl), for this. To set it up (using Ubuntu as an example and following on from [periodic update scripts installed with MRTG](https://github.com/inex/IXP-Manager/wiki/MRTG---Traffic-Graphs)), proceed as follows:

    apt-get install libnet-snmp-perl
    cp $APPLICATION_PATH/tools/runtime/l2database/update-l2database.pl /usr/local/bin

and then add it to your periodic update script with:

    ${dir}/update-l2database.pl --vlan <num>


