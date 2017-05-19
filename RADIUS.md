> **DEPRECATED IN IXP MANAGER V4**: This is because we no longer support plaintext password storage. In time, with demand, we may create a TACACS+ export template again using a Bcrypt hash prefix supported by UNIX crypt.

RADIUS AAA is used by some IXPs to manage access to, for example, smart PDUs for co-located member equipment.

IXP Manager can configure your RADIUS user list for you via the [TACACS mechanism](TACACS).

Let's assume `myskin` is your [skinned folder](Skinning), then proceed as follows:

    cd APPLICATION_PATH/views
    mkdir -p ./_skins/router-cli/tacacs/radius
    cp ./router-cli/tacacs/tacplus/* ./_skins/router-cli/tacacs/radius

Then edit these files for a working RADIUS users configuration and generate the configuration by using the `target` parameter:

    APPLICATION_PATH/bin/ixptool.php -a router-cli.gen-radius-conf -p target=radius

*Note that `gen-radius-conf` is just an alias for `gen-tacacs-conf` but it helps avoid confusion!*

See the [TACACS documentation](TACACS) for full details.