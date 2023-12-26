## 開發測試效能調校

* [webpack --watch 效能調校](https://github.com/daniel-qa/Laravel/wiki/webpack-%E2%80%90%E2%80%90watch-%E6%95%88%E8%83%BD%E8%AA%BF%E6%A0%A1)


***

* composer 安裝套件
```
composer require intervention/image
composer update
```
* [安裝 重點](https://github.com/daniel-qa/Laravel/wiki/%E5%AE%89%E8%A3%9D-%E9%87%8D%E9%BB%9E)
* [Deployment](https://github.com/daniel-qa/Laravel/wiki/Deployment)
* [路由](https://github.com/daniel-qa/Laravel/wiki/%E8%B7%AF%E7%94%B1)
* 增進效能的方式
   - [路由緩存](https://github.com/daniel-qa/Laravel/wiki/Routing#route-caching)
   - [優化 Laravel 性能的 17 種方法](https://github.com/daniel-qa/Laravel/wiki/%E5%84%AA%E5%8C%96-Laravel-%E6%80%A7%E8%83%BD%E7%9A%84-17-%E7%A8%AE%E6%96%B9%E6%B3%95)
   - [Laravel 项目加速](https://github.com/daniel-qa/Laravel/wiki/Laravel-%E9%A1%B9%E7%9B%AE%E5%8A%A0%E9%80%9F)
* Enable Debug
 config/app.php 
```
'debug' => env('APP_DEBUG', true),
```

* [Laravel 使用 Redis](https://github.com/daniel-qa/Laravel/wiki/Laravel-%E4%BD%BF%E7%94%A8-Redis) 
>  * [安裝 pecl](https://github.com/daniel-qa/Laravel/wiki/%E5%AE%89%E8%A3%9D-pecl)
>  * [安裝 phpredis](https://github.com/daniel-qa/Laravel/wiki/%E5%AE%89%E8%A3%9D-phpredis)

* [Laravel 使用資料庫](https://github.com/daniel-qa/Laravel/wiki/Laravel-%E4%BD%BF%E7%94%A8%E8%B3%87%E6%96%99%E5%BA%AB)
* [顯示資料](https://laravel.tw/docs/5.2/blade#displaying-data)
* [Blade 語法](https://github.com/daniel-qa/Laravel/wiki/Blade-%E8%AA%9E%E6%B3%95)



* 列出所有artisan命令：
```
$ docker-compose exec myapp php artisan list
```
* laravel 加到環境變數設定
```
$HOME/.composer/vendor/bin
```

* 開新 laravel 專案
```
/root/.composer/vendor/bin/laravel new blob
```
* 在專案目錄，可查詢 artisan 指令
```
 php artisan list
```
* 啟動一個 local server
```
php artisan serve
```
This command will start a development server at http://localhost:8000

* 設定 Public 目錄

將您的網站伺服器根目錄指向 public 目錄。該目錄下的 index.php 將作為前端控制器，所有的 HTTP 請求將會透過它進入你的應用程式。

* 設定檔

 >所有 Laravel 框架的設定檔都放置在 config 目錄下

* 目錄權限

 >storage 和 bootstrap/cache 目錄中的目錄必須讓你的伺服器有寫入權限，否則 Laravel 就無法執行

* Nginx

若你使用的是 Nginx，在網站設定檔中使用以下的指令，會重導所有的請求給 index.php 前端控制器：
```
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```


***
## 參考
* [Laravel packaged by Bitnami](https://hub.docker.com/r/bitnami/laravel)
```
$ mkdir ~/myapp && cd ~/myapp
$ curl -LO https://raw.githubusercontent.com/bitnami/containers/main/bitnami/laravel/docker-compose.yml
$ docker-compose up
```

### 寫入權限

```
file_put_contents(/usr/share/nginx/html/blog/storage/framework/sessions/8EsRlZfggts8KOiPPGx9RSfP85QRjZIJv0myqaqT): failed to open stream: Permission denied

/usr/share/nginx/html/blog/storage/logs
/usr/share/nginx/html/blog/storage/framework/sessions
/usr/share/nginx/html/blog/storage/framework/sessions/

file_put_contents(/usr/share/nginx/html/blog/storage/framework/sessions/8EsRlZfggts8KOiPPGx9RSfP85QRjZIJv0myqaqT): failed to open stream: Permission denied

chmod 777 下面的目錄

/usr/share/nginx/html/blog/storage/logs
/usr/share/nginx/html/blog/storage/framework/views/
/usr/share/nginx/html/blog/storage/framework/sessions/
```
