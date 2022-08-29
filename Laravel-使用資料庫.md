https://ithelp.ithome.com.tw/questions/10198677?sc=pt

https://laravel.tw/docs/4.2/database
# 資料庫基本用法
如何利用Laravel讀取資料庫，並呈現在網頁上

## [設定](https://laravel.tw/docs/4.2/database#configuration)

Laravel 讓資料庫連線與執行查詢語句變得相當簡單。資料庫設定檔位在 **app/config/database.php**。您可以在此定義所需的資料庫連線，也可以指定哪一個連線是預設的。所有支援的資料庫類型與範例皆在檔案內說明。

目前為止 Laravel 支援 4 種資料庫系統：MySQL、Postgres、SQLite 和 SQL Server。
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
## [讀取 / 寫入 連線](https://laravel.tw/docs/4.2/database#read-write-connections)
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
注意到有兩個鍵值 read 和 write 已經被加到設定陣列中。這兩個鍵值都包含一個關鍵數值組 host。而資料庫 read 和 write 的其他選項將會併入 mysql 的主要陣列值內。所以，我們只需要取代 read 和 write 陣列，如果我們想要複寫主要陣列的值。因此，以這個範例來看 192.168.1.1 將會被當作 讀取 連線，192.168.1.2 將會被當作 寫入 連線。該資料庫的憑證、前綴詞、字元集和所有其他在 mysql 陣列內的選項將會被兩個連線內共享。

## [資料庫操作](https://laravel.tw/docs/4.2/database#running-queries)
一但完成資料庫連線設定後，即可使用 DB 類別進行資料庫操作。
### 查詢操作
```
$results = DB::select('select * from users where id = ?', array(1));
```
方法 select 總是回傳陣列值。

# 查詢並印出回傳值
```
$results = DB::select('select * from users where id = ?', array(1));
$json_pretty = json_encode($results, JSON_PRETTY_PRINT);
echo "<pre>".$json_pretty."<pre/>";
```
輸出:
```
[
    {
        "id": 1,
        "habook": "15xxxxxx",
        "client_id": null,
        "client_user": null,
        "email": "rice@xxx.com.tw",
        "name": "Rice",
        "thumbnail": "rice.jpg",
        "remember_token": "xxxxxxxxxxxxxx",
        "group_channel_id": 130,
        "created_at": "2018-06-01 19:53:56",
        "updated_at": "2022-05-11 14:57:19",
        "notification_count": 41
    }
]
```
### 修改操作
```
$result = DB::update('update scores set comment = "Best" where id = ?', array(5));

```
回傳: 0 ，代表成功