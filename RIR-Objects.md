IXP Manager can generate (and email) your RIR objects - for example your AS-SETs, AS object, etc.

The general form of the API call is:

    https://portal.ixp.com/apiv1/rir/update-object/key/{$key}/tmpl/{$tmpl}/email/{$email}/force/[01]

The minimum form is:

    https://portal.ixp.com/apiv1/rir/update-object/key/{$key}/tmpl/{$tmpl}

which will generate the object identified by `$tmpl` and return it as text.

Passing the `email` parameter will cause the object to be emailed instead (e.g. `$email = 'auto-dbm@ripe.net`).

The system caches the generated object as `var/cache/rir-{$tmpl}.txt` and, when an email is given, will only email the content if the cache object does not exist or does not match the generated content. The email can be forced by setting `force/1`.

There are a number of predefined objects available under `application/modules/apiv1/views/rir/tmpl` and skinning is the recommended way to add / edit objects. You can copy an existing template or create a new one. For example, if you wanted a template called `my-as-set`, you would create it under `application/modules/apiv1/views/_skins/myskin/rir/tmpl/my-as-set.tpl` and then specify it to the API as `tmpl/my-as-set`.

Any variables defined in `application.ini` will be available to you in your templates. For example, we use `rir.ripe_password` (which can be found in `application.ini.dist`) to configure our RIPE object password. This is then available in the templates as `$options.rir.ripe_password`.

## Available Template Variables

* `$customers` - complete Doctrine2 objects of all current external trafficing customers / members. You should be able to derive everything from this. Indexed by customer ID.
* `$asns` - an associate array for the generation of an IXP AS object indexed by ASN containing elements:
  * `['asmacro']` - the member's AS macro (or the ASN if no macro);
  * `['name']` - the member's name
* `$rsclients` - an associative array for the generation of an IXP's route server AS object. See the function definition for `generateRouteServerClientDetails()` in [this class definition](https://github.com/inex/IXP-Manager/blob/master/application/modules/apiv1/controllers/RirController.php) for details on the array structure.

# Predefined Objects

## autnum:

You'll find a standard template for an `autnum:` object at `application/modules/apiv1/views/rir/tmpl/autnum.tpl`; as well as INEX's own versions under `_skins/inex/rir/tmpl/autnum-as2128.tpl` and `autnum-as43760.tpl` for the IXP route collector and and route servers respectively).

Just copy one of these to your own skin directory and edit as appropriate.

## as-set: - Connected ASNs

You can create an AS-SET of connected ASNs / AS macros (see INEX's [AS-SET-INEX-CONNECTED](https://apps.db.ripe.net/search/lookup.html?source=ripe&key=AS-SET-INEX-CONNECTED&type=AS_SET) as an example) via the example template `as-set-ixp-connected`.

## as-set: - Route Server ASNs

You can create an AS-SET of ASNs / AS macros connected to the route servers (see [INEX's AS-SET-INEX-RS](https://apps.db.ripe.net/search/lookup.html?source=ripe&key=AS-SET-INEX-RS&type=AS_SET) as an example) via the example template `as-set-ixp-rs`.

There's also templates for v4 and v6 only versions: `as-set-ixp-rs-v4` and `as-set-ixp-rs-v6`.
