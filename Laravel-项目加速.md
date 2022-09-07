https://www.muouseo.com/article/rpnv3l0vwm.html

很多人都说用 Laravel 做开发很好但是性能太差，事实上 Laravel 并不慢，只不过还是我们没有用好它罢了。

# PHP 项目慢的几个重要原因
首先想到的导致 PHP 项目慢的一个首要原因就是 IO 问题， 

因为php是解释型语言，所以每次请求都要读取源代码并进行语法解析，
解决这个问题要从两方面下手：

## 1、将解析过的文件的结果都缓存起来，下次直接读取，

这方面目前已经有了非常成熟的方案，比如 Xcache, Opcache 等，选择官方的 Opcache就好， 

**你会发现只要开了 Opcache 并且配置得当， 程序性能马上提升 10 倍是不成问题的**

## 2、减少文件不必要的文件引入，

现在大家都用 composer 组织项目，往往会引入很多不必要的类库，导致项目变的臃肿。

基本上解决了 IO 问题， PHP 项目性能就会有极大的提升， 

因为大多数 PHP 项目都不是计算密集型项目，CPU并不会成为它的性能瓶颈。

# 针对 Laravel 项目的加速方法
> 开启 Opcache

性能提高十倍

> composer 加速

没感觉出效果

事实上这条对所有使用 composer 项目都适用，就是执行 composer dump-autoload -o, 

它的主要作用是将通过 PSR0/PSR4 加载的文件转化为 classmap 方式的加载，从而减少IO次数

> 执行 Laravel 自带的cache 命令

性能翻倍

> Laravel 提供了两个预缓存命令：
```
php artisan config:cache
php artisan route:cache
```
# 或直接
```
php artisan optimize # 相当于执行上面两个命令
```
执行这两个命令可以将配置以及路由的解析结果缓存起来