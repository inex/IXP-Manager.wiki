The *Route Server Prefix Analysis tool* allows your members to examine what routes they are advertising to the route servers, which are being accepted and which are being rejected. 

When a member is added to IXP Manager, you set a source of IRRDB information for this member. This is typically RIPE, ARIN, a susbet of RADB databases or a mixture of these.

The [IRRDB prefix update process] maintains a list of your members' `route[6]:` objects in your local database. 

This information is then used along with information from your Bird route server instance to create three tables for your members which are described below as well as a screen shot from the AS112 member point of view:

![Screenshot of Asterisk wallboard functionality](https://github.com/inex/IXP-Manager/wiki/images/route-server-prefix-analysis-tool.png)

* **Advertised but Not Accepted:** These are routes that are advertised to the route servers but that the route servers are NOT accepting because there is no exact `route[6]` object. *(Note that at INEX, we filter these objects on prefix size so if members are deaggregating their annoucements, then they must also create route objects for these deaggregated prefixes.)*

* **Not Advertised but Acceptable:** These are prefixes for which there are valid route objects but that the member does not advertise to the route servers. Advertising these routes could increase their traffic over the IXP and thus allow your members to get greater value for money from their membership. 

* **Advertised and Accepted:** These are routes that are advertised to the route servers and that the route servers are accepting as valid. As such, these routes are distributed to the other route server users. 

## Implementation

### Limits / Caveats

* Currently a Perl script which accesses the database directly. There's nothing wrong with this but over time, we'd like to change this to PHP which posts to an IXP Manager API;
* At INEX we run two peering LANs with two route servers each - this script can only be used on one LAN and one route server. Thus, pick you most popular LAN and route server.
* Will only work with a Bird route server.
* Expects to be used within the IXP Manager route server configuration ecosystem.
* A manual setting is required in the script - this is not good and will be removed when it is migrated to PHP.

### Setting Up

* Download [this script](https://github.com/inex/IXP-Manager/blob/master/tools/runtime/route-servers/compare-route-server-prefixes.pl) to your route server;
* Ensure you [install and configure the IXP Manager Perl library](https://github.com/inex/IXP-Manager/wiki/Installation-08-Setting-Up-Your-IXP#perl-libraries) on this route server also;
* Edit the `compare-route-server-prefixes.pl` script and set the Bird configuration file and socket (you can find the position in the file by searching for `XXX-SET-ME`);
* See also [this diff](https://www.inex.ie/pipermail/ixpmanager/2015-May/000558.html) for further hints;
* Execute the `compare-route-server-prefixes.pl` script a few times a day as you think appropriate;
* In your `application.ini` file, ensure the following is not set or is set to false:

```ini
frontend.disabled.rs-prefixes = false
```

Once you make the last change above, the prefix analysis tool will be available to administrators and members on IXP Manager.

* You may also wish to review and [skin](Skinning) the [templates](https://github.com/inex/IXP-Manager/tree/master/application/views/rs-prefixes).