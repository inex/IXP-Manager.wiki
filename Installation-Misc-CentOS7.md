# Crash Course CentOS7 Install

Due to a query on [the mailing list](https://www.inex.ie/mailman/listinfo/ixpmanager), here is a crash course on CentOS7 **solely to demonstrate it works**. 

**NB: the recommended Linux distribution in Ubuntu LTS (14.04 ships with PHP 5.5). The recent release of CentOS7 (1503) ships with 5.4. IXP Manager 4 (which is under active development) requires min PHP 5.5 (but more likely 5.6 as we start using some additional features). Additionally, PHP 5.4 is already end of live and security support ended 14 Sep 2015.**

We used the image: [CentOS-7-x86_64-Minimal-1503-01.iso](http://ftp.heanet.ie/pub/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1503-01.iso) and spun it up with VirtualBox (512MB RAM, 8GB HDD), using all the default options.

The steps to install IXP Manager were then:

```sh
yum update
yum install httpd php php-cli php-mbstring php-mysql php-pear php-snmp git-all \
  subversion mariadb mariadb-server memcached php-pecl-memcache
```

For testing, I disabled the firewall:

```sh
systemctl stop firewalld.service
```

The web server is now accessable. To ensure PHP is fully working, I create a file as follows:

```sh
echo -e "<?php\n\nphpinfo();\n" >/var/www/html/phpinfo.php
```

And then I browse to `http://your.vm.ip.address/phpinfo.php` and, it works! Right, now we proceed with IXP Manager installation.

```sh
systemctl start mariadb
systemctl enable mariadb

cd /usr/local
git clone https://github.com/inex/IXP-Manager.git ixp
cd /usr/local/ixp
git submodule init
git submodule update

pear channel-discover pear.symfony.com
pear channel-discover pear.doctrine-project.org
pear install doctrine/DoctrineORM

ln -s /usr/share/pear/Symfony /usr/share/pear/Doctrine/

perl-ExtUtils-MakeMaker.noarch
cd tools/perl-lib/IXPManager/
perl Makefile.PL
make install
cd -

mysql -u root  <<SQL
CREATE DATABASE ixp CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_unicode_ci';
GRANT ALL ON ixp.* TO ixp@127.0.0.1 IDENTIFIED BY 'password';
GRANT ALL ON ixp.* TO ixp@localhost IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
SQL
```

Now, follow the steps at [[Installation-04-Configuration]] and configure IXP Manager. Specifically, for this crash course:

```sh
cp application/configs/application.ini.dist application/configs/application.ini
```

Edit this new file and replace / set:

```
- resources.doctrine2cache.path               = "/usr/share/php/Doctrine/ORM"
+ resources.doctrine2cache.path               = "/usr/share/pear/Doctrine/ORM"
```

Then continue on the shell:

```sh
cp public/.htaccess.dist public/.htaccess

cd bin
./doctrine2-cli.php orm:schema-tool:create
cd -
mysql -u root ixp <tools/sql/views.sql
```

Now, we need to set up Apache:

```sh
cat > /etc/httpd/conf.d/ixpmanager.conf <<HTTPCONF
Alias /ixp /usr/local/ixp/public
<Directory /usr/local/ixp/public>
    Options FollowSymLinks
    AllowOverride None
    Require all granted

    SetEnv APPLICATION_ENV production

    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} -s [OR]
    RewriteCond %{REQUEST_FILENAME} -l [OR]
    RewriteCond %{REQUEST_FILENAME} -d
    RewriteRule ^.*$ - [NC,L]
    RewriteRule ^.*$ /ixp/index.php [NC,L]

</Directory>
HTTPCONF
```

And restart Apache:

```sh
systemctl restart  httpd.service
```

Now, we just need to ensure we have the right permissions:

```sh
chown -R apache: /usr/local/ixp
chmod -R u+rX /u  sr/local/ixp
chmod -R u+w /usr/local/ixp/var
```

At this point everything should work. But, SELinux. We need to add some rules to SELinux:

```sh
chcon -t httpd_sys_content_t /usr/local/ixp -R
chcon -t httpd_sys_rw_content_t /usr/local/ixp/var -R
```

And voilà! -> http://your.vm.ip.address/ixp/
