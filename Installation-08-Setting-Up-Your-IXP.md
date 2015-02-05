At this point, you should be able to log into your **IXP Manager** using the administrative user you defined in the `fixtures.php` file from the previous step.

You now need to start adding the nuts and bolts of your IXP into **IXP Manager**.

## Schema Diagrams

Schema diagrams are available [here](https://github.com/inex/IXP-Manager/tree/master/data/schemas). These may help with understanding the below.

## Setting Up Your Physical Infrastructure

You can start by adding the following objects under the **IXP ADMIN ACTIONS** menu on the left.

* Locations - data centres / points of presence of your IXP.
* Cabinets - racks in these data centres.
* Switches and switch ports - your peering switches. See [this page for details](Switch and Switch Port Management) and ensure you set your port types.

When adding switches, you'll have to enter an *infrastructure*. At INEX, [we have two physically diverse](https://www.inex.ie/technical/netdiagram) infrastructures. If you only have one, enter `1`. For more, just use increasing integers. You can also use these if your IXP has separate peering LANs in multiple cities for example.

* Switch ports - the ports on your switches; ensure you set your switch port types correctly as data entered here is used by various backend systems such as MRTG.
* VLANs - on our infrastructures, we have multiple peering LANs. For example, we have the *primary peering LANs* and then some specialised ones such as *jumbo frame peering LAN* and *VoIP peering LAN*. You will need to create at least one peering LAN here.
* IP Addresses - add your ranges of IPv4 and v6 addresses to your peering LANs here.

You now need to describe your peering LANs - for now this this a manual step:

## Network Info

There is a table in the database called ''networkinfo'' which describes the peering LAN. It is best to explain this by showing the true IPv4 and IPv6 entries for INEX's primary VoIP peering LAN:

    mysql> select * from networkinfo where vlanid = 6\G
    *************************** 1. row ***************************
            id: 5
        vlanid: 6
      protocol: 4
       network: 194.88.241.0
       masklen: 26
    rs1address: 194.88.241.8
    rs2address: 194.88.241.9
       dnsfile: /opt/bind/zones/reverse-vlan-70-ipv4.include
    *************************** 2. row ***************************
            id: 6
        vlanid: 6
      protocol: 6
       network: 2001:07F8:0018:70::
       masklen: 64
    rs1address: 2001:7f8:18:70::8
    rs2address: 2001:7f8:18:70::9
       dnsfile: /opt/bind/zones/reverse-vlan-70-ipv6.include
    2 rows in set (0.00 sec)

We're transitioning away from the above but for now you'll need to add these manually as we have no frontend on this table. Most of the above should be self-explanatory:

* ''vlanid'' is the primary key from the ''vlan'' table;
* protocol is either IPv**4** or IPv**6**;
* ''network'' is the network address;
* ''masklen'' is the CIDR mask length;
* ''rs[12]address'' is the address of the primary and secondary route servers;
* ''dnsfile'' is used by a script to populate the inverse / rDNS entries for peering addresses.

See [this page](Network Information) for details on the new more flexible version of this table that we are transitioning to. Many backend scripts still rely on the old table.

## Perl Libraries

While most standalone IXP Manager Perl scripts have been migrated to PHP, there are still a few left.  Many of these depend on the IXP Manager perl library.

To install this library, it is first necesssary to install the perl libraries listed in the [Installation Instructions](https://github.com/inex/IXP-Manager/wiki/Installation).  Once this has been completed, the IXP Manager perl library can be installed using the following commands:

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

## Adding Customers, Contacts, Users and Ports

* [Customers / Members](Customers)
* [Contacts and Users](Contacts-and-Users)
* [Ports](Ports)


## Backend Provisioning and Tasks

These are just some of the backend automatic provisioning / configuration tasks that the IXP Manager database provides:

* [MRTG Integration](MRTG - Traffic Graphs)
* [sflow Support including Peer to Peer Graphs](Installing Sflow Support)
* [L2 / MAC Address Database](MAC Address Database) 
* [Update Switches and Ports via SNMP](Updating-Switches-and-Ports-via-SNMP)
* [Customise Content](Customise-Content)
* [Enable reseller functionality if so required](Reseller-Functionality)
* [Enable various email notifications](Email-Notifications)
* [Route Collector configuration](Route Collector)
* Maintain your own database of registered member [IRRDB prefixes](IRRDB-Prefixes)
* [Route Server configuration](Route server)
* [AS112 configuration](AS112)
* [Auto-generation of RIR AS / AS-SET objects](RIR-Objects)
* [RADIUS authentication provisioning](RADIUS)
* [TACACS authentication provisioning](TACACS)
* Console server provisioning
* [Smokeping configuration](Smokeping)
* [Nagios configuration](Nagios)
* IXP Staff email
* [ARPA DNS zone creation and population](ARPA-DNS-Population)
* [Export Member Details](Exporting-Member-Details)
* [Populate and keep updated the OUI database](OUI Data)
* [[Mailing List Management]]


## Next Step

Please continue to [Upgrading IXP Manager](Installation-09-Upgrading-IXP-Manager).