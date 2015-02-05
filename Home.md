![INEX Logo](https://github.com/inex/IXP-Manager/blob/master/public/images/inex-logo-150x73.jpg?raw=true)

[INEX](https://www.inex.ie/) are pleased to to be able to release **IXP Manager** under
an open source license (the GNU Public License V2) which we hope will
benefit the wider IXP community, and especially new and small IXPs
looking to expand. IXP Manager is a web application built entirely in 
house by the INEX operations team.

**IXP Manager** is a complete and fully-featured application which will allow IXPs to manage their infrastructure and customers. Some of its many features include:

* customer management and provisioning
* switch and port [discovery](https://github.com/inex/IXP-Manager/wiki/Updating-Switches-and-Ports-via-SNMP), assignment and [graphing](https://github.com/inex/IXP-Manager/wiki/MRTG%20-%20Traffic%20Graphs)
* [graphing](https://github.com/inex/IXP-Manager/wiki/MRTG%20-%20Traffic%20Graphs) of individual port usage, member and core LAGs, switch aggregates, infrastructure aggregates and IXP aggregates
* auto-generation of secure and proven configurations for [as112 services](https://github.com/inex/IXP-Manager/wiki/AS112), [route collectors](https://github.com/inex/IXP-Manager/wiki/Route%20Collector) and [route servers](https://github.com/inex/IXP-Manager/wiki/Route%20server) (Quagga, Bird and others)
* a customer portal which allows your members to:
  * view and monitor their own port's traffic (bps, pps, errors and discards)
  * view their individual [peer to peer traffic](https://github.com/inex/IXP-Manager/wiki/Installing%20Sflow%20Support)
  * a unique tool called *My Peering Manager* allowing them to review [who they are peered with](https://github.com/inex/IXP-Manager/wiki/Peering-Matrix) and request new peerings
* support for [IXP entities](https://github.com/inex/IXP-Manager/wiki/Installation-08-Setting-Up-Your-IXP#setting-up-your-physical-infrastructure) including data centres, racks, switches, switch ports, vlans, IP addresses, etc
* [flexible member port configuration](https://github.com/inex/IXP-Manager/wiki/Ports) made up of one or more physical interfaces and one or more vlan interfaces (i.e. .1q tags supported, lags supported)
* [reseller support](https://github.com/inex/IXP-Manager/wiki/Reseller-Functionality)
* [skinable](https://github.com/inex/IXP-Manager/wiki/Skinning)
* integration with third party apps such as [Smokeping](https://github.com/inex/IXP-Manager/wiki/Smokeping), [Mailman](https://github.com/inex/IXP-Manager/wiki/Mailing-List-Management), [Nagios](https://github.com/inex/IXP-Manager/wiki/Nagios), [IRR registries](https://github.com/inex/IXP-Manager/wiki/RIR-Objects), [RADIUS](https://github.com/inex/IXP-Manager/wiki/RADIUS), [TACACS](https://github.com/inex/IXP-Manager/wiki/TACACS), [DNS](https://github.com/inex/IXP-Manager/wiki/ARPA-DNS-Population)

IXP Manager is written in PHP using the Zend Framework, the Doctrine2 ORM
and the Smarty templating engine. The project website and source code
can be viewed at https://github.com/inex/IXP-Manager.

INEX is an Internet eXchange Point and Ireland's IP peering hub. It is a 
neutral, industry-owned Association, founded in 1996, that provides IP 
peering facilities for its members. INEX membership is open to all 
organisations that can benefit from peering their IP traffic.

See: [[https://www.inex.ie/]]

## Authors and Contact Information

 * Nick Hilliard, Junior Coding Dweeb & Chief Technical Officer, [INEX](https://www.inex.ie/)
 * Barry O'Donovan, Senior Coding Dude & INEX Network Consultant, [Open Solutions](http://www.opensolutions.ie/)

Contact us via: operations (at) inex.ie

## Documentation

 * [Changelog](https://github.com/inex/IXP-Manager/blob/master/CHANGELOG.md)
 * [Installation (and Upgrading) Instructions](https://github.com/inex/IXP-Manager/wiki/Installation)
 * [Requirements](https://github.com/inex/IXP-Manager/wiki/Installation-01-Requirements)
 * [Skinning](https://github.com/inex/IXP-Manager/wiki/Skinning)
 * [Full list of Wiki Pages](https://github.com/inex/IXP-Manager/wiki/_pages)

## Mailing List and Discussion

INEX have set up a dedicated mailing list for IXP Manager. You can join and view the archives at: [[https://www.inex.ie/mailman/listinfo/ixpmanager]]


## Commercial Support

INEX itself has limited resources but are eager for **IXP Manager** to become the de facto management system for similar IXPs and are willing to help with installations so as to build better documentation. We will consider feature requests, especially where they benefit INEX also and would certainly love feature patches!

If you want commercial support, please contact the authors directly for a quote:

 * sales (at) islandbridgenetworks.ie

Any code developed commercially or otherwise will be released under the same license as **IXP Manager**.

## Sponsors

The primary sponsors and developers are the team at [INEX](https://www.inex.ie) who have been working on IXP Manager since 2007 (or earlier in some areas).

As well as [INEX](https://www.inex.ie), the following have sponsored the IXP Manager project by using the commercial support options above to extend IXP Manager's capabilities.

* [IIX Corp.](http://www.iixpeering.net/) - International Internet Exchange
* [LONAP](http://www.lonap.net/) - London Access Point