IXP Manager can generate (and email) your RIR objects - for example your AS-SETs, AS object, etc.

The general form of the API call is:

    https://portal.ixp.com/apiv1/rir/update-object/key/{$key}/tmpl/{$tmpl}/email/{$email}/force/[01]

The minimum form is:

    https://portal.ixp.com/apiv1/rir/update-object/key/{$key}/tmpl/{$tmpl}

which will generate the object identified by `$tmpl` and return it as text.

Passing the `email` parameter will cause the object to be emailed instead (e.g. `$email = 'auto-dbm@ripe.net`).

The system caches the generated object as `var/cache/rir-{$tmpl}.txt` and, when an email is given, will only email the content if the cache object does not exist or does not match the generated content. The email can be forced by setting `force/1`.


