https://ithelp.ithome.com.tw/articles/10213865

* 設置路徑

那我們就用 /hello-world 這個路徑好了！

http://127.0.0.1/hello-world

在 Laravel 裡面，設置路徑的方式是在 **routes/** 資料夾裡面

進入 routes 資料夾

網頁相關的路徑預設放在 **web.php**

```
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});
```
我們在檔案後面，加上
```
Route::get('/hello-world');
```