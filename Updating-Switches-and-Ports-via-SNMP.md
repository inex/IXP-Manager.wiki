
**WORK IN PROGRESS**

# Switch Details

Switch details such as operating system and version can be updated automatically via SNMP using a cronjob such as:

    10 * * * * /path/to/ixp-manager/bin/ixptool.sh -a switch-cli.snmp-poll

This will echo any changes to stdout. If there are no changes and no errors then no information is printed. Possible options include:

* `-v` - verbose output
* `-p switch=$name` where `$name` is the switch name as defined in the switch table. Without this parameter, all active switches are polled.


The information gathered by this is visible on the _Switch_ page (select _Switches_ on the left menu) and then click the _OS View_ button on the top right.

