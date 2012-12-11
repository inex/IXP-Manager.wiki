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
