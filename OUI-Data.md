> **DEPRECATED IN V4**: please use the new framework for this - [see here](http://docs.ixpmanager.org/features/layer2-addresses/#oui-database)

IXP Manager can store the IEEE OUI database and reference it to show the manufacturer behind a MAC address. 

This facility actually existed pre-v3.0.0 but it was dropped during the migration to Doctrine2. It was bumped back up the list by [#87](https://github.com/inex/IXP-Manager/issues/87).

## Populating and Updating the OUI Database

You would typically set a weekly cron job to call:

```sh
/path/to/ixpmanager/bin/ixptool.php -a oui-cli.update-database
```

which will populate / update the OUI database directly from the latest IEEE file from their website.

A specific file can be passed via the `fromfile` parameter. You can also force a
database reset (drop all OUI entries and re-populate) via the `refresh` parameter.

Neither of these options are typically necessary:

```sh
/path/to/ixpmanager/bin/ixptool.php -a oui-cli.update-database -p fromfile=/path/to/oui.txt,refresh=1
```
Note that we bundle a recent OUI file in [the data/oui directory](https://github.com/inex/IXP-Manager/tree/master/data/oui) also.
