# 安裝 pecl

* apt install php7.4-dev  ( 要指明 php 版本)
```
sudo apt-get install php7.4-dev php-pear autoconf automake libtool  -y 

```

安裝有問題，要檢查下面三個連結，設定

```
sudo update-alternatives --set php /usr/bin/php7.4
sudo update-alternatives --set phpize /usr/bin/phpize7.4
sudo update-alternatives --set php-config /usr/bin/php-config7.4
```

### docker-php-ext-install
https://github.com/docker-library/php/blob/master/docker-php-ext-install