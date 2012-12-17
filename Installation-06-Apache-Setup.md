Create a new virtual host or directory and alias for **IXP Manager** in Apache. Here's a working example:


    Alias /ixp /usr/local/ixp/public
    <Directory /usr/local/ixp/public>
        Options FollowSymLinks
        AllowOverride None
        Order deny,allow
        Allow from all
        
        SetEnv APPLICATION_ENV production
        
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} -s [OR]
        RewriteCond %{REQUEST_FILENAME} -l [OR]
        RewriteCond %{REQUEST_FILENAME} -d
        RewriteRule ^.*$ - [NC,L]
        RewriteRule ^.*$ /ixp/index.php [NC,L]

    </Directory>

Restart apache.

NB: This requires the **rewrite** module to be enabled in apache.

Example (debian): ``ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/``

***

## Permissions

You may need to tweak the **permissions** on the files in the installed directory, so apache can read/execute the files.

    chgrp -R www-data application
    chgrp -R www-data var ; chmod -R g+w var
    chgrp -R www-data library
    chgrp -R www-data public

***

Browsing to `http://hostname/ixp/` should now reveal the IXP Manager login page.

**Congratulations!**


## Next Steps

Continue you installation with [Creating Initial Database Objects](Installation-07-Creating-Initial-Database-Objects).
