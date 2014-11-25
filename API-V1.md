From version 3.6 (2013-10-18), we introduced a basic semi-RESTful API which I'll (@barryo) refer to as APIv1 (or *poor man's API*). 

### API Calls for Administrators / SUPERUSERS

* [Mailing List Management](https://github.com/inex/IXP-Manager/wiki/Mailing-List-Management#api-v1-interface)
* [RIR Object Generation](RIR-Objects)
* [Route Collector Configuration Generator](Route-Collector)

### API Calls for Customer / Member Users

* [Euro-IX Member Data Export](https://github.com/inex/IXP-Manager/wiki/Euro-IX-Member-Data-Export)

### Public / Test API Calls

* Hello World: `index/hello`

## Getting Your API Key(s)

All API interactions are secured via per-user API keys that are only sent over HTTPS. 

You can create / delete your key(s) by using the menu option *My Account -> API Keys*.

## Background

This API is *semi-RESTful* in that it supports GET/POST requests and responds via HTTP status codes but it does not implement a full RESTful interface for all data objects. 

The current primary motivators for this API are:

* reduce reliance on the CLI based `ixptool.php` command as it often affects services on other machines requiring the use of ssh / RANCID / etc;
* provide additional features for customers / members such as access to traffic graphs and statistics via a simple URL.



## Technical Implementation

The API logic is implemented via a Zend Framework module called `apiv1` (in retrospect, this is also how the CLI controller should have been implemented). 

Shared functionality between the API, CLI and web frontend controllers are implemented as traits.

### Example

You can see the additional of the API functionality as well as a proof of concept conversion of mailing list management from just CLI to both CLI and API by diffing between the tags `v3.5.4` and `v3.6.0`.

If you want to reference files for the mailing list API, then look at:

* [application/modules/apiv1/controllers/MailingListController.php](https://github.com/inex/IXP-Manager/blob/master/application/modules/apiv1/controllers/MailingListController.php) - the API controller;
* [library/IXP/Controller/Trait/MailingList.php](https://github.com/inex/IXP-Manager/blob/master/library/IXP/Controller/Trait/MailingList.php) - shared functionality between CLI and API actions;
* [application/controllers/MailingListCliController.php](https://github.com/inex/IXP-Manager/blob/master/application/controllers/MailingListCliController.php) - the resultant CLI controller that is sharing the above trait with the API.
