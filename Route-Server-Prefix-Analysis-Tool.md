The *Route Server Prefix Analysis tool* allows your members to examine what routes they are advertising to the route servers, which are being accepted and which are being rejected. 

**NB:** currently only works with a Bird route server instance.

When a member is added to IXP Manager, you set a source of IRRDB information for this member. This is typically RIPE, ARIN, a susbet of RADB databases or a mixture of these.

The [IRRDB prefix update process] maintains a list of your members' `route[6]:` objects in your local database. 

This information is then used along with information from your Bird route server instance to create three tables for your members which are described below as well as a screen shot from the AS112 member point of view:

![Screenshot of Asterisk wallboard functionality](https://github.com/inex/IXP-Manager/wiki/images/route-server-prefix-analysis-tool.png)

* **Advertised but Not Accepted:** These are routes that are advertised to the route servers but that the route servers are NOT accepting because there is no exact `route[6]` object. *(Note that at INEX, we filter these objects on prefix size so if members are deaggregating their annoucements, then they must also create route objects for these deaggregated prefixes.)*

* **Not Advertised but Acceptable:** These are prefixes for which there are valid route objects but that the member does not advertise to the route servers. Advertising these routes could increase their traffic over the IXP and thus allow your members to get greater value for money from their membership. 

* **Advertised and Accepted:** These are routes that are advertised to the route servers and that the route servers are accepting as valid. As such, these routes are distributed to the other route server users. 


