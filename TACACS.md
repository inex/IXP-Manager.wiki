TACACS is used in most IXPs to manage access to switching and routing devices:

* to allow staff access to these devices with administrative privileges;
* to allow limited / full access to vendor support / TAC personnel;
* to allow member user access to services such as the route collector.

IXP Manager can configure you TACACS service for you.


## TACACS Configuration

See the default [template files here](https://github.com/inex/IXP-Manager/tree/master/application/views/router-cli/tacacs/tacplus) which are not meant to be used as is but rather copied and [skinned](Skinning). 

You can generate the configuration via:

    APPLICATION_PATH/bin/ixptool.php -a router-cli.gen-tacacs-conf >/path/to/tac_plus.conf

A number of parameters ca be specified on the command line via comma separated pairs such as `-p param1=value1,param2=vlaue2`. These parameters are:

* `target` - the configuration is taken from `.../router-cli/tacacs/tacplus/index.cfg` by default. Setting target will instead read from `.../router-cli/tacacs/{$target}/index.cfg`;
* `dstfile` - if specified, instead of printing to stdout, the script will save the config in the given file;

Two other parameters can be set - `secret` and `accountingfile` - which will be used in the `header.cfg` template file. These are defaulted to `soopersecret` and `/var/log/tac_plus/tac_plus.log` if not skinned or set as a parameter.

*Needless to say, you will need to reload TACACS after generated the config file.*

