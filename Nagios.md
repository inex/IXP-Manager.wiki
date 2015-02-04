IXP Manager can integrate with an existing Nagios installation to:

* monitoring your switching infrastructure;
* monitor your members' v4 and v6 reachability;
* monitor your members' route collector sessions.

**NB: IXP Manager will not install and configure Nagios from scratch. You need a working Nagios installation first and then IXP Manager will automate the above areas of the configuration.**

The configuration is template based and [skinable](Skinning). Sample and actual configs can be viewed as follows:

* sample: [application/views/nagios-cli/conf](https://github.com/inex/IXP-Manager/tree/master/application/views/nagios-cli/conf)
* INEX: [application/views/_skins/inex/nagios-cli/conf](https://github.com/inex/IXP-Manager/tree/master/application/views/_skins/inex/nagios-cli/conf)

As a starting point, you should create your own skins directory and copy over the sample configurations.

## Sample Script to Configure Nagios

At INEX, we use a script such as the following to reconfigure Nagios on a regular basis:

```sh
#! /usr/local/bin/bash

IXPTOOL=/path/to/IXP-Manager.git/bin/ixptool.php

$IXPTOOL -a nagios-cli.gen-switch-config >/usr/local/etc/nagios/inex/switches.cfg.$$
if [[ $? ]]; then
    mv /usr/local/etc/nagios/inex/switches.cfg.$$ /usr/local/etc/nagios/inex/switches.cfg
fi

$IXPTOOL -a nagios-cli.gen-member-config >/usr/local/etc/nagios/inex/members.cfg.$$
if [[ $? ]]; then
    mv /usr/local/etc/nagios/inex/members.cfg.$$ /usr/local/etc/nagios/inex/members.cfg
fi

/usr/local/etc/rc.d/nagios configtest >/dev/null
if [[ $? ]]; then
    /usr/local/etc/rc.d/nagios reload > /dev/null
fi
```

## Monitoring Infrastructure Switches

The command `$IXPTOOL -a nagios-cli.gen-switch-config` above will generate a Nagios switch configuration with:

* a `ixp-production-switch` host template and a `ixp-production-switch-service` service template (from [this template](https://github.com/inex/IXP-Manager/blob/master/application/views/nagios-cli/conf/switch-definitions.phtml));
* a host entry for each active switch based on the details in the switch database (from [this template](https://github.com/inex/IXP-Manager/blob/master/application/views/nagios-cli/conf/switch-hosts.phtml));
* each switch is placed in three hostgroups ([based on this template](https://github.com/inex/IXP-Manager/blob/master/application/views/_skins/inex/nagios-cli/conf/switch-templates.phtml)):
  * a per location / data centre group: `IXP-Switches-{$locationname}`
  * a all production switches hostgroup: `IXP-Production-Switches`
  * a per-switch vendor hostgroup: `IXP-Switches-{$vendor_shortname}`

The different hostgroups allow you to configure service changes based on location and vendor. E.g. each vendor would typically have a custom chassis check.

