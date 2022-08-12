https://vocus.cc/article/625ba2bdfd89780001a72207

# Laravel 使用 Redis

在laravel中有 phpredis與 predis兩種可以選擇，
phpredis 是用 C寫的PHP擴充套件，
predis 是用PHP寫的，

以效能來說當然是 phpredis 比較好，不過其實兩者速度上沒有差很多

對於使用Laravel來講，可以直接用 composer來安裝 predis，可以說是相當方便:
```
$ composer require predis/predis
```
* config/database.php:
```
   'redis' => [

        'client' => env('REDIS_CLIENT', 'phpredis'),

        'options' => [
            'cluster' => env('REDIS_CLUSTER', 'redis'),
            'prefix' => env('REDIS_PREFIX', Str::slug(env('APP_NAME', 'laravel'), '_').'_database_'),
        ],

        'default' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_DB', '0'),
        ],

        'cache' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            'database' => env('REDIS_CACHE_DB', '1'),
        ],

    ],
```

redis預設有16個資料庫，這邊是各個資料庫的連接設定。

要使用 predis，要記得把 env file中的 REDIS_CLIENT 改成 predis。

default/cache中的url都註解掉，這是用一行url的方式設定才需要。

在程式中use Illuminate\Support\Facades\Redis;，會使用預設(default)的資料庫0。


## 使用方法:
```
use Illuminate\Support\Facades\Redis;
Redis::set('name', 'Vic');
Redis::get('name');
```