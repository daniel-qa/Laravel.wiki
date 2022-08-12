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