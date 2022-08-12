
* [安裝 Laravel](https://laravel.tw/docs/5.3)
* [安裝 重點]()
* [Laravel packaged by Bitnami](https://hub.docker.com/r/bitnami/laravel)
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
This command will start a development server at http://localhost:8000:
```
php artisan serve
```
