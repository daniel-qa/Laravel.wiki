https://blog.learn-or-die.com/zh-tw/laravel-deploayment/


# PHP
* 安裝
```
sudo yum install php 
```
* PHP Extensions
```
sudo yum install php-fpm php-mysqlnd php-devel php-gd php-mbstring php-xml php-pear php-bcmath php-opcache
sudo pecl channel-update pecl.php.net
sudo pecl install imagick
```

* 啟動 PHP-FPM
```
sudo systemctl start php-fpm
```

* 若要變更 Listen port 9000 到 socket

sudo vim /etc/php-fpm.d/www.conf
```
; listen = 127.0.0.1:9000
listen = /var/run/php/php7.4-fpm.sock
```
* 變更 php-fpm child process user
```
sudo vim /etc/php-fpm.d/www.conf
```

* 設置 log 權限
```
chmod -R 777 ../專案目錄/storage/
```

* 設置專案 .env  (為隱藏檔，在專案目錄直接 nano )
```
nano ../專案目錄/.env
```
