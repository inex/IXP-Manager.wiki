> **DEPRECATED IN V4**: please use the new framework for this - [see here](http://docs.ixpmanager.org/features/ixf-export/)


# Euro-IX Data Export

IXP Manager can export member data in a Euro-IX BCP standardised json format.  This data is exported using an (oprionally) authenticated REST API.

## Configuring Euro-IX Data Export

The `application.ini` (or `config/identity.php` in v4) file needs to be configured with the following parameters, suitably modified for your IXP:

    identity.orgname  = "INEX"
    identity.legalname  = "Internet Neutral Exchange Association Ltd"
    identity.location.city  = "Dublin"
    identity.location.country  = "IE"
    identity.ixfid  = "your-ixf-id-code"

The IXF ID code is the Internet Exchange Federation ID code, described at https://github.com/euro-ix/.  If you do not have a key, you can temporarily use some random text.

The API is protected and requires and API key by default. If you wish to make it publicly accessible, set the following in your `.env` file (available in v4 only):

```
IXP_API_JSONEXPORTSCHEMA_PUBLIC=true
```

## Setting up an API Key

API keys can be set up within the IXP Manager web interface by selecting `My Account`, then "API Keys", then clicking on the `add one...` link.  There is more information how to set this up at the [API-V1](API-V1) documentation page.

Note that this data can only be downloaded using an account with Customer User privileges.  If an attempt is made to pull the data using a key associated with a Superuser account or a Customer Admin account, then the http request will fail.

## Retrieving the Data

Assuming that IXP Manager is set up on the `https://www.example.com/ixp/` URL and that `YOURAPIKEY` is the API key previously set up, the export data can be downloaded at the following URL:

    https://www.example.com/ixp/apiv1/member-list/list/key/YOURAPIKEY

