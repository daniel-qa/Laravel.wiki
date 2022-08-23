* 先找到 composer 位置
```
$ which composer

/usr/bin/composer

/usr/local/bin/composer
```

* 找到 laravel command 
```
/.composer/vendor/bin:
```

* 設為全域變數

在网上查看资料发现了有以下解决方案：
```
export PATH="~/.composer/vendor/bin:$PATH"
```
尽管可行，但是当终端关闭之后，就不行了。也就是每次创建项目的时候都必须要输入一次。那种只是临时的解决方案。

还有就是
```
nano ~/.bashrc
```
输入：
```
alias laravel='~/.composer/vendor/bin/laravel'
```
保存然后在终端输入：
```
source ~/.bashrc
```
关闭终端输入laravel new blog

可行。

# 完整安裝

https://getcomposer.org/doc/00-intro.md