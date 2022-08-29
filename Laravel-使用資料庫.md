https://ithelp.ithome.com.tw/questions/10198677?sc=pt

https://laravel.tw/docs/4.2/database
# 資料庫基本用法
如何利用Laravel讀取資料庫，並呈現在網頁上

[設定](https://laravel.tw/docs/4.2/database#configuration)

.env檔
```
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=DATABASE
DB_USERNAME=root
DB_PASSWORD=123
```
config/database.php
不要去動它。只改env就好。
***
# [讀取 / 寫入 連線](https://laravel.tw/docs/4.2/database#read-write-connections)
```
有時候您會需要使用一個資料庫進行查詢操作，另一個資料庫負責新增、修改和刪除操作。Laravel 使這件事變得輕而易舉，且會自動使用適當的連線，不論您是使用原生查詢、query builder 或是 Eloquent ORM。

要了解如何設定 讀取 / 寫入 連線，請看以下範例：

```
'mysql' => array(
    'read' => array(
        'host' => '192.168.1.1',
    ),
    'write' => array(
        'host' => '196.168.1.2'
    ),
    'driver'    => 'mysql',
    'database'  => 'database',
    'username'  => 'root',
    'password'  => '',
    'charset'   => 'utf8',
    'collation' => 'utf8_unicode_ci',
    'prefix'    => '',
),
```



