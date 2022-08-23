https://ithelp.ithome.com.tw/articles/10213865

## 新增一個頁面
* ..routes/web.php 中，加入下列設定
```
Route::get('/hello-world', function () {
    return view('hello_world');
});
```
指向 **resources/views/hello_world.blade.php**

***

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
確實有畫面，但是好像跟我們預期的不太一樣耶！

我們現在就來做事情：回傳「Hello world!」字串！

Laravel 的 routes 裡面，是可以接受純文字回傳的！所以我們用匿名函式的方式來回傳字串
```
Route::get('/hello-world', function () {
    return 'Hello world!';
});
```
## 設計畫面

雖然看到文字很棒，但是只有純文字的畫面，怎麼能讓我們滿意呢？

所以！我們要設計畫面了！

首先我們建立 **resources/views/hello_world.blade.php**

```
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>Hello world!!!</title>
    </head>
    <body>
      Hello World!!!
    </body>
</html>
```

這結構非常簡單，只是單純的 HTML 檔案而已。為了容易區分這裡多加了幾個驚嘆號！

然後，我們把剛剛回傳字串的部分，稍做修改：
```
Route::get('/hello-world', function () {
    return view('hello_world');
});
```
現在連線 http://127.0.0.1/hello-world ，看到的就是有三個驚嘆號的 Hello world 了！！！

今天有關路徑，回傳和畫面的教學就到這裡囉！各位明天見！