Customer ports are known as _Virtual Interfaces_ in IXP Manager and a virtual interface is made up of a _VLAN Interface_ and a _Physical Interface_. When a physical interface is added, it must be linked with a physical _SwitchPort_ belonging to a _Switch_.

## Adding Switches and Switch Ports

Switches are added by polling a switch via SNMP (v2c) to discover its make, model, OS details and ports. This is done using the [OSS_SNMP library](https://github.com/opensolutions/OSS_SNMP/wiki). It is required that this library can discover your platform - you can see [the platforms that are supported here](https://github.com/opensolutions/OSS_SNMP/tree/master/OSS_SNMP/Platforms) and [how to add new ones here](https://github.com/opensolutions/OSS_SNMP/wiki/Device-Discovery) (please ensure to contribute back to OSS_SNMP!). It is possible to add switches without SNMP polling but this is strongly discouraged as SNMP is built heavily into the switch and switch port management.

As part of the process of adding switches, its ports are discovered and added automatically.

If you have issues with adding switches by SNMP, you are advised to post to the mailing list first as adding and managing switches and ports without SNMP is not well documented.

## Keeping Switch and Switch Ports Updated

See [this page](Updating-Switches-and-Ports-via-SNMP) for details of how to set up a cron job to regularly poll your switches to keep switch details up to date. If nothing changes, there us no output but it will output information such as:

* new switch OS version found
* new ports found
* ports existing only in the database and not on the switch found
* port state changes (operational and admin status, duplex, speed, etc)

This can be useful for monitoring your infrastructure.

## Browsing / Viewing Your Switches in IXP Manager

