https://github.com/phpredis/phpredis/blob/develop/INSTALL.markdown


To pull latest stable released version, from [pecl](https://pecl.php.net/package/redis) / [pickle](https://wiki.php.net/rfc/deprecate-pear-include-composer):
```
pecl install redis
// If using PHP >= 7.3
pickle install redis
```
安裝完成後， add "extension=redis.so" to php.ini

* 重啟 php 7.4
```
/etc/init.d/php7.4-fpm restart
```
* 用 phpinfo 檢查是否有 redis 的版本



***
* ps PHP 使用 igbinary 取代 serializer

https://blog.longwin.com.tw/2017/10/php-igbinary-replace-serializer-2017/
```
PHP Serializer 從最早期的資料格式，一直用到現在，有時候會出一些問題(encode / decode 失敗等等的)，所以現在很常使用 json_encode / json_decode 來處理。
現在有出 igbinary 來解決這個問題，而且速度比 serailizer 和 json 快很多。
```

// If using PHP >= 7.3
pickle install redis