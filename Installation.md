## NOTICE: THIS IS A DRAFT

## Create vhosts

TBD

## PHP Version
PHP 5.6
Update to php 5.6 if dont have it yet.

PHP 5.6 on Plesk:
`/opt/plesk/php/5.6/bin/php`

## Install composer

`curl -sS https://getcomposer.org/installer | /opt/plesk/php/5.6/bin/php`

### Install composer plugin

`/opt/plesk/php/5.6/bin/php composer.phar global require "fxp/composer-asset-plugin:^1.2.0"`

### Install vendors

`/opt/plesk/php/5.6/bin/php composer.phar install`

## Init app

`chmod +x init`
`./init`

## Adjust config files

TBD

## Database

Create empty db and set params in `common/config/main-local.php`

### Run database migrations

TBD

## Configure urls for front and back

In file `common/config/params-local.php`

## Create admin user

Go to “/signup” and register admin user