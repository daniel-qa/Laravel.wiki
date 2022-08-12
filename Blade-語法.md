https://laravel.tw/docs/5.2/blade#displaying-data

# Blade 模板

[簡介](https://laravel.tw/docs/5.2/blade#introduction)
```
Blade 是 Laravel 所提供的簡單且強大的模板引擎。相較於其它知名的 PHP 模板引擎，Blade 並不會限制你必須在視圖中使用 PHP 程式碼。
所有 Blade 視圖會被編譯成一般的 PHP 程式碼並快取直到它們被更動為止，這代表著基本上 Blade 不會對你的應用程式產生負擔。
Blade 視圖檔案使用 .blade.php 做為副檔名，且通常儲存於 resources/views 資料夾。
```

[顯示資料](https://laravel.tw/docs/5.2/blade#displaying-data)
```
目前的 UNIX 時間戳記為 {{ time() }}。
```
