## **** WIP - SEPT 2013 - NOT READY FOR USE ****

IXP Manager includes the ability to create example working member-side Quagga configurations allowing IXPs to set up near-equivalent to live environments for testing route server configurations.

There are also scripts for starting multiple Quagga instances and adding IP addresses to your local loopback interface for this purpose.

**@barryo: A base level of knowledge and experience of route servers and Linux networking commands is expected in the below. Please feel free to contribute improved documentation.**

## Generate Member/Customer-Side Configurations

You can generate configurations for a VLAN and protocol using the following:

    ${APPLICATION_PATH}/bin/ixptool.php -a router-cli.gen-server-test-confs \
        -p vlanid=X,target=quagga,proto=6,dir=/tmp-test                     \
        --config=/full/path/to/config-testing.conf

The available additional options are:

* `vlan=X` - the VLAN ID to generate the configuration for.
* `proto=[4|6]` - generate configuration for the given protocol.
* `target=quagga` - the template file for the member configs (in `router-cli/server-testing/$target.cfg).
* `dir=/path/to/test/dir` - the directory into which the configurations will be generated - must exist.

You can also generate the configuration for a single member y specifying the parameter:

* `cust=$shortname` - shortname of the customer to generate the snippet for.

Configurations can be found in the $dir/confs directory named as `$shortname-vlanX-protoY.cfg`.

Note that we assume [IRRDB prefixes are available](IRRDB-Prefixes) and the appropriate `network` statements are configured for these.


You'll also need to generate route server configuration(s) such as:

    ./bin/ixptool.php -a router-cli.gen-server-conf -p vlanid=2,target=quagga,proto=4 \
        --config=/tmp/rs1-vlan10-ipv4.conf >test/confs/rs1-vlan10-ipv4.conf

../../bin/ixptool.php -a router-cli.gen-server-test-setup -p vlanid=2,target=quagga,proto=4,dir=/home/barryo/Zend/workspaces/zf10/IXP2/test --config=/tmp/rs1-vlan10-ipv4-testing.conf
