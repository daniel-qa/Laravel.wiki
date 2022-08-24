* 安裝順序

php + composer

nginx + larvel

***

 - [安裝 Composer](https://getcomposer.org/doc/00-intro.md#downloading-the-composer-executable)
 - [Composer 安裝 laravel](https://laravel.tw/docs/4.2)



***

* 安裝 Laravel 7

* PHP >= 7.2.5 ( 使用 php 7.4)

* nginx 
 
  - 配置  ( 9000 port 或 socket )

***
## php 容器環境安裝
* 安裝插件
php -m 或 php -i。檢查

> * PHP Core Extensions
```
FROM php:7.4-fpm
RUN apt-get update && apt-get install -y \
		libfreetype6-dev \
		libjpeg62-turbo-dev \
		libpng-dev \
	&& docker-php-ext-configure gd --with-freetype --with-jpeg \
	&& docker-php-ext-install -j$(nproc) gd
```

> * PECL extensions
```
FROM php:7.4-cli
RUN pecl install redis-5.1.1 \
	&& pecl install xdebug-2.8.1 \
	&& docker-php-ext-enable redis xdebug
```
https://github.com/docker-library/docs/tree/master/php


***
## Composer 安裝
* 下載 composer.phar
```
wget https://raw.githubusercontent.com/composer/getcomposer.org/76a7060ccb93902cd7576b67264ad91c8a2700e2/web/installer -O - -q | php -- --quiet
```

https://getcomposer.org/doc/faqs/how-to-install-composer-programmatically.md
