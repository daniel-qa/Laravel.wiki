https://ithelp.ithome.com.tw/articles/10208779

# 前言
Laravel 是一個非常遵守 MVC 設計模式的開發框架，所以為了符合這種設計模式，
我們應該使用一個 **Controller 的 class 來掌控網路請求的行為**，
而不是在將所有網路請求的處理邏輯放在 route 檔案中的閉包處理。

我們利用下列指令創建 controller 

```
$ php artisan make:controller YourControllerName
```
Controllers 都存放在 **app/Http/Controllers** 的資料夾中

# 開始使用 Controller

1. 我們可以利用 
```
$ php artisan make:controller TestController 
```
創建一個乾淨的控制器。

2 .接著我們在這個控制器裡面新增一個方法，名為：greet

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class TestController extends Controller
{
    //
    public function greet()
    {
        echo 'Hello world';
    }
}
```
3. 定義 route 執行內容到指定的 controller action
```
Route::get('greet', 'TestController@greet');
```