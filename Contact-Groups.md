**INTRODUCED:** 20130410 - V3.0.9 (sponsored by [LONAP](http://www.lonap.net/))

**DOCUMENTATION RELATES TO IXP MANAGER >=V4.7**

Contacts can now be assigned to multiple arbitrary groups.

## Creating / Editing / Deleting Groups

A group is defined by:

* a name (e.g. _beer_);
* a type (e.g. _Likes_); and
* a description (e.g. _Contacts in this group like to drink beer_).

You define the group types in `application.ini` such as:

    contact.group.types.ROLE  = "Role"
    contact.group.types.LIKES = "Likes"

In these examples, `ROLE` will be entered in the database column and _Role_ will be displayed in the interface.

Groups can then be added / edited / deleted via `ixp/contact-group`. This can be reached by clicking _Contacts_ and then _Contact Groups_ in the left menu.

## Assigning Contacts to Groups

Assigning contacts to groups is done in the contact add / edit page.


## Exporting Contact Groups

Contact groups can be exported using the `artisan` command, for example:

    ./artisan contact:export-group --type=ROLE --cid=1 --format=csv

where the possible options are (from `./artisan contact:export-group --help`:

```
$ ./artisan contact:export-group --help
Usage:
  contact:export-group [options]

Options:
      --type[=TYPE]      Contact group type (e.g. ROLE)
      --name[=NAME]      Contact group name (e.g. beer)
      --format[=FORMAT]  Output format - one of json (default) or csv [default: "json"]
      --cid[=CID]        Optionally limit results to given customer id

Help:
  Export contacts based on group information
```

## Special Group: Roles

The default `application.ini` and the `fixtures.php` script creates a `ROLE` group type populated with groups _Admin, Billing, Technical_ and _Marketing_. There is a dedicated form element when editing contacts for any groups defined in the Role type. 

If the role type is removed from `application.ini`, the form element for the contact's roles will not be shown.

