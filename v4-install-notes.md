# V4 Install Notes - Draft/Development

Draft / development notes for getting v4 up and running:

```sh
git clone git@github.com:inex/IXP-Manager.git ixp4
cd ixp4
git checkout v4
```

Create a `.env` file with database details:

```
DB_HOST=mysql.ixp.com
DB_DATABASE=ixp
DB_USERNAME=ixp
DB_PASSWORD=foobar
```

Then:

```sh
composer install
bower install
```

Copy and then edit distribution config files:

```sh
cp config/identity.php.dist config/identity.php && joe config/identity.php
```

Environment completion:

```sh
./artisan key:generate
```

## Composer Notes

Install via:

```sh
curl -sS https://getcomposer.org/installer | php
```

On FreeBSD 10 you need to:

```sh
ln -s /usr/local/share/certs/ca-root-nss.crt /etc/ssl/cert.pem
```

See https://github.com/composer/composer/issues/3346 for details.

## Bower Notes

Install via:

```sh
npm -g install bower
```