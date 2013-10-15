Password hashing is a configuration option. In `application.ini` with two options currently available:

    resources.auth.oss.pwhash  = "bcrypt"
    resources.auth.oss.hash_cost  = 9

or

    resources.auth.oss.pwhash  = "plaintext"

When plaintext is selected, there is a message displayed to the user on the password reset page and on the profile page to alert them to this.

## Why Would We Want Plaintext Passwords?

There are situations where hashing the password is problematic (or impossible). 

These are where many other systems are configured from the IXP Manager database / have configurations auto-generated from the database such as:

* mailing list subscriptions (password to access archives and settings);
* TACACS+ access to route collectors / console servers;
* RADIUS authentication for PDUs for co-located kit;
* staff services such as email, HTTP auth;
* helpdesk software;
* etc.

It is difficult (even impossible) to find a hash function suitable to all that is significantly better than plaintext / unsalted MD5. 



## History

Some discussion of this can be found in tickets [#35](https://github.com/inex/IXP-Manager/issues/35), [#56](https://github.com/inex/IXP-Manager/issues/56) and [#76](https://github.com/inex/IXP-Manager/issues/76).