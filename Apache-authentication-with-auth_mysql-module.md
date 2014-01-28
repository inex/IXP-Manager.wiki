### Using IXP Manager User Database as Authentication Backend for Apache

Note: This is not required for IXP Manger's own web authentication, but this may be of use when integrating other web sites which require a customer login for example a wiki, private pages on another web server, etc. to use the same username and password as in the IXP Manager database.

Historically, we (LONAP) have used apache htpasswd type files to authenticate users in private areas of our web site, but with the IXP Manager portal, we can provide a unified user login and password authentication rather than having to maintain separate usernames and password files or copy these around different areas.

This procedure works on Debian and is probably similar for Ubuntu.

### Configuring for MySQL

Create a view similar to the following:

      CREATE OR REPLACE 
      ALGORITHM = UNDEFINED
      VIEW  `view_authuser` AS 
      SELECT u.username AS username, MD5( u.password ) AS pass_md5, u.disabled AS disabled, u.privs AS privs, u.custid AS custid
      FROM cust
      INNER JOIN user u ON u.custid = cust.id
      WHERE u.disabled = 0
      AND cust.status = 1;

Create a user with read only access to this view (and no other tables in the database). You can also restrict access to specific IP addresses:

      mysql> CREATE USER 'auth'@'192.168.20.100' IDENTIFIED BY 'S3cretPass';
      mysql> GRANT USAGE ON * . * TO  'auth'@'192.168.20.100';
      mysql> GRANT SELECT ON  `ixp`.`view_authuser` TO 'auth'@'192.168.20.100';

The aim is to limit access to only the ENCRYPTED password strings and not allow remote access to the plaintext passwords that may be contained in tables behind this view.

### Configuring a new Apache Server

To enable on a **new** server.
Install and enable the apache mod_auth_mysql module:

      # apt-get install libapache2-mod-auth-mysql 
      # a2enmod auth_mysql

Put the following config in ``/etc/apache2/conf.d/auth_mysql.conf``

      Auth_MySQL_DefaultHost your_ixp.server.com
      Auth_MySQL_DefaultUser auth
      Auth_MySQL_DefaultPassword S3cretPass

      # Auth_MySQL_DefaultPort
      # Auth_MySQL_DefaultSocket

      Auth_MySQL_DefaultDB ixp

Restart apache:

      # service apache2 restart


### Password protected area .htaccess file

Example of .htaccess file to password protect an area:

      AuthName                "Member Login"
      AuthType                Basic
      AuthBasicAuthoritative  off
      AuthUserFile            /dev/null
      Auth_MySQL_Authoritative  On
      Auth_MySQL_DB             ixp
      Auth_MySQL_Password_Table view_authuser
      Auth_MySQL_Username_Field username
      Auth_MySQL_Password_Field pass_md5
      Auth_MySQL_Group_Field    custid
      # Uncomment to restrict logins to actual users + staff, not the member
      # admin (ASxxxx) accounts:
      # Auth_MySQL_Password_Clause " AND (privs = 1 OR privs = 3)"
      Auth_MySQL_Encryption_Types PHP_MD5
      <Limit POST GET>
      Require valid-user
      </Limit>

It is also possible to embed these options in the relevant section of the site's Apache config file, instead of using .htaccess files.

### Misc

The Apache auth_mysql module seems to be the result of a merge of two separate efforts, so configuration options mentioned in various documentation have changed, or may not work. This will cause apache to throw an error in the log file for example:

      Invalid command 'Auth_MySQL_UserTable', perhaps misspelled or defined by a module not included in the server configuration

For definitive documentation for the particular version of the module you have under Debian, see the contents of ``/usr/share/doc/libapache2-mod-auth-mysql/`` (specifically the file ``DIRECTIVES.gz``)

      zless /usr/share/doc/libapache2-mod-auth-mysql/DIRECTIVES.gz


It is possible that other forms of encryption could be added, to support different applications.
MySQL supports other hash functions e.g. crypt, SHA1, AES and its own password encoding method.

