IXP Manager sends / can send emails triggered by various events or cron jobs.

### Changes to Billing Details

If you wish to notify an _accounts department / person_ when either an administrator or a customer updates (their) billing details, then set the following `application.ini`:

    ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
    ;; Billing updates notifications
    ;;
    ;; Send email with updated billing details to the following address when billing details
    ;; are updated by and admin or a user.
    ;;
    
    billing_updates.notify = "accounts@example.com"
