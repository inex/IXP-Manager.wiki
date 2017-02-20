The frontend for IXP Manager is a PHP application which requires:

* a Linux / BSD host. **The recommended and supported target OS for IXP Manager v3 is Ubuntu 14.04 LTS**. As such, this guide is skewed towards Ubuntu. For a [crash course on CentOS7, see here](Installation-Misc-CentOS7).
* MySQL version 5.5.4 or later **but <5.7**, or MariaDB version 10 or later.
* Apache.  Nginx and Lighttp may be possible, but they is untested and unsupported.
* PHP 5.4. Note that IXP Manager will not run on older versions of PHP.
* Memcached - optional but highly recommended.

To complete the installation using the included config/scripts, you will also need to have installed:

* A text editor such as joe, vi, nano, emacs, pico
* **git** - distributed revision control system (e.g.: apt-get install git)
* **subversion** - Advanced version control system (e.g.: apt-get install subversion)
* **memcache extension module for PHP5** (e.g.: apt-get install php5-memcache)
* **SNMP extension module for PHP5** (e.g.: apt-get install php5-snmp)
* **php-apc** - APC (Alternative PHP Cache) module for PHP 5 (e.g.: apt-get install php-apc)
* **php-mbstring** - may be built into the PHP core
* **php-gettext** - may be built into the PHP core
* **php-iconv** - may be built into the PHP core
* **php-ctype** - may be built into the PHP core
* **php-json** - may be built into the PHP core
* **php-simplexml** - may be built into the PHP core
* **php-PEAR** - the PHP PEAR library
* **php-pdo_mysql** - or the PHP database libraries for your chosen database

On Ubuntu 14.04 LTS, this can be bulk-installed using the following command: 

    apt-get install libapache2-mod-php5 php5 php5-cgi php5-cli php5-common php5-intl php5-json php5-mcrypt php5-memcache php5-memcached php5-mysql php5-rrd php5-snmp php-apc php-gettext git subversion

On FreeBSD, this can be bulk-installed using the following command:

    pkg install git subversion memcached php56 mod_php56 php56-ctype php56-gettext php56-simplexml php56-json php56-snmp php56-mbstring php56-iconv php56-phar php56-openssl php56-filter pear php56-pdo_mysql pear mysql56-server mysql56-client apache24 npm

### Perl Dependencies

Some parts of IXP Manager use perl. Perl version 5.10.1 or greater is required and it may be necessary to install some CPAN modules.  All the perl dependencies can be checked by running the `check-perl-dependencies.pl` command in the `tools/runtime` directory.

Note on RHEL and derivatives, Net_SNMP_util is installed with mrtg into `/usr/lib64/mrtg2/`, you can set environment variable `PERL5LIB=/usr/lib64/mrtg2/` to allow the scripts to find it.

### Third Party Packages

In addition to this, there are a number of third party libraries required. Do not install them in advance - you'll be instructed to do this during the installation process and there are some scripts to make it easier.

The libraries required for the MVC architecture are:

* Model: [Doctrine ORM 2.3](http://www.doctrine-project.org/)
* View: [Smarty](http://www.smarty.net/) (V3 or later)
* Controller: [Zend Framework](http://framework.zend.com/) (>= V1.12; ZF2 will not work)

And these are augmented with:

* [Bootbox](http://bootboxjs.com/) - extends Bootstrap's model dialog;
* [Bootstrap-Zend-Framework](https://github.com/inex/Bootstrap-Zend-Framework) - styles Zend forms using Bootstrap;
* [OSS-Framework](https://github.com/opensolutions/OSS-Framework) - a library of useful extensions to ZF by [Open Solutions](http://www.opensolutions.ie/); 
* [Minify](https://github.com/opensolutions/Minify) - a tool to make minimising and packing JS and CSS files into bundles easier (optional).


Then, we additionally use the following which are included in our Git source:

* Twitter [Bootstrap](http://twitter.github.com/bootstrap/)
* [jQuery](http://jquery.com/)
  * [jQuery UI](http://jqueryui.com/)
  * [DataTables](http://datatables.net/)
  * [ColorBox](http://www.jacklmoore.com/colorbox)
  * [Chosen](http://harvesthq.github.com/chosen/)
  * [Throbber.js](http://aino.github.com/throbber.js/)
  * and a few smaller libraries (which can be found under `public/js/`)

## Next Step

Continue the installation with [Downloading and Installing IXP Manager and Required Libraries](Installation-02-Downloading).