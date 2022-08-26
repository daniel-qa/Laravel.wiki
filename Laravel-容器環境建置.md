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

### php.ini
```
/usr/local/etc/php/php.ini
```

### 設定 tcp socket
要打開 tcp socket ，要先設定 [www.conf](http://www.conf/)
/usr/local/etc/php-fpm.d/[www.conf](http://www.conf/)

 listen = 127.0.0.1:9000  # 預設
# listen = /run/php/php7.4-fpm.sock

***
## Composer 安裝
> * 精簡版
```
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
```

https://www.kjnotes.com/devtools/88

* 下載與安裝Composer，及將Composer設定為全域可執行的指令
> * Step 1：從Composer官網下載Composer安裝檔至tmp目錄。
```
php -r "copy('https://getcomposer.org/installer', '/tmp/composer-setup.php');" 
```
> * Step 2：使用官方提供的SHA-384簽章來驗證剛剛下載好的Composer安裝檔。
```
php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```
> * Step 3：接著可以來安裝Composer  
>  為了可以讓Composer可以在全域環境中使用，所以要將Composer安裝至『usr/local/bin』目錄，以及需要將Composer重新命名為『composer』

```
sudo php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

***
## Nginx 容器環境安裝
* Command cli
```
sudo apt-get install nginx -y
nginx
```
### Nginx 設定

* defautl.conf 位置

[default.conf](https://github.com/daniel-qa/nginx/blob/main/php_config/defaut.conf)

```
/etc/nginx/conf.d/default.conf
或是 
/etc/nginx/sites-available/default.conf
```
* 檢查設定檔

```
nginx -t
```

***
啟動容器指令
```
docker run --name php-lara -v D:\Docker\php-laravel\www:/var/www -v D:\Docker\php-laravel\default.conf:/etc/nginx/sites-available/default -p 880:80 -d  php-lara:v1
```
