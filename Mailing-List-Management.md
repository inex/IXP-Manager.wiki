IXP Manager has the ability to allow its users to subscribe / unsubscribe from Mailman mailing lists (it should be relatively easy to expand this to other mailing list managers).

The following sections explain the steps in how this is set up.

**NB:** This facility does not perform a 100% syncronisation. Any mailing list members that are added separately without a matching user in IXP Manager are not interfered with.

## Configuring Available Mailman Lists

In `application.ini`, add an appropriate configuration such as:

    ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;    
    ;; Mailing List Subscription Management Facility
    
    ; enable mailing list management
    mailinglist.enabled = 1
    
    ; define the first available mailing list
    mailinglists.listname1.name    = "A Mailing List"
    mailinglists.listname1.desc    = "Description for the list."
    mailinglists.listname1.email   = "listname1@example.com"
    mailinglists.listname1.archive = "https://www.example.com/mailman/private/listname1/"
    
    ; define another mailing list (and as many as you like)
    mailinglists.listname2.name    = "Another Mailing List"
    mailinglists.listname2.desc    = "Description for the second list."
    mailinglists.listname2.email   = "listname2@example.com"
    mailinglists.listname2.archive = "https://www.example.com/mailman/private/listname2/"
    
    ; The follow three commands are used to syncronise the mailing list with IXP Manager
    mailinglist.cmd.list_members   = "/usr/local/mailman/bin/list_members"
    mailinglist.cmd.add_members    = "/usr/local/mailman/bin/add_members -r - -w y -a y"
    mailinglist.cmd.remove_members = "/usr/local/mailman/bin/remove_members -f -"


