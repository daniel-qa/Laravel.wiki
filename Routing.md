https://github.com/laravel-taiwan/docs/blob/9.x/routing.md



## Route Caching

路由緩存

在將應用程序部署到生產環境時，您應該利用 Laravel 的路由緩存。使用路由緩存將大大減少註冊所有應用程序路由所需的時間。要生成路由緩存，請執行route:cacheArtisan 命令：
```
php artisan route:cache
```
運行此命令後，您的緩存路由文件將在每個請求上加載。請記住，如果您添加任何新路線，您將需要生成新的路線緩存。因此，您應該只route:cache在項目部署期間運行該命令。

您可以使用以下route:clear命令清除路由緩存：
```
php artisan route:clear
```