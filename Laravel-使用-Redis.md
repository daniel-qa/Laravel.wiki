https://vocus.cc/article/625ba2bdfd89780001a72207

* 验证 laradock redis 服务是否正常：
```
docker-compose exec redis redis-cli ping
```
*.env 文件中设置 REDIS_HOST 变量。将其设置为 redis 容器的名称：
```
REDIS_HOST=redis
```

# Laravel 使用 Redis

在laravel中有 phpredis與 predis兩種可以選擇，
phpredis 是用 C寫的PHP擴充套件，
predis 是用PHP寫的

以效能 phpredis 比較好，但速度上相差不大

對於使用Laravel來講，可以直接用 composer來安裝 predis，可以說是相當方便:
```
$ composer require predis/predis
```
* config/database.php:
> 裡面的參數，在 .env 中設置

redis預設有16個資料庫，這邊是各個資料庫的連接設定。

**要使用 predis**，要記得把**env file中的 REDIS_CLIENT 改成 predis**。

在程式中 
```
use Illuminate\Support\Facades\Redis;
```
會使用預設(default)的資料庫0。

* Laravel預設使用檔案(file)儲存快取(cache)，
要改用 redis，請把 env file中的 **CACHE_DRIVER** 從原本的 **file 改為 redis**，
session也是同理(SESSION_DRIVER=file)。
```
...
CACHE_DRIVER=redis
SESSION_DRIVER=redis
SESSION_LIFETIME=120
QUEUE_DRIVER=redis
```
* 可以看到redis connection 是設定 cache，也就是使用 config/database.php 中 redis 的cache設定，database 1，
  
  也就是說Cache::get('xxx')，其實是從redis db 1拿資料。



## 使用方法:
```
use Illuminate\Support\Facades\Redis;
Redis::set('name', 'Vic');
Redis::get('name');
```
假設程式中已經有先Redis::set('name', 'Vic');
為了debug想從redis-cli取出name的value:
```
$ redis-cli
$ select 0   //選擇資料庫0
$ keys *     //列出所有keys
$ get laravel_database_name  //取得key value
```

laravel_database_後面的string才是在laravel中set的key name，也就是說透過redis-cli要取得key的值，要使用這個格式:
```
$ get laravel_database_${your_key}。
```

若是從laravel程式中要取出value直接這樣寫就可以了: 
```
Redis::get('name');
```
顯示就直接 echo
```
$name = Redis::get('name');
echo $name;
```