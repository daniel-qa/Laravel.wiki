https://laravel.tw/docs/5.2/blade#displaying-data

# Blade 模板

[簡介](https://laravel.tw/docs/5.2/blade#introduction)
```
Blade 是 Laravel 所提供的簡單且強大的模板引擎。相較於其它知名的 PHP 模板引擎，Blade 並不會限制你必須在視圖中使用 PHP 程式碼。
所有 Blade 視圖會被編譯成一般的 PHP 程式碼並快取直到它們被更動為止，這代表著基本上 Blade 不會對你的應用程式產生負擔。
Blade 視圖檔案使用 .blade.php 做為副檔名，且通常儲存於 resources/views 資料夾。
```
[模板繼承](https://laravel.tw/docs/5.2/blade#template-inheritance)

使用 Blade 模板的兩個主要優點為模板繼承與區塊

## 定義頁面佈局
```
<!-- 檔案儲存於 resources/views/layouts/master.blade.php -->

<html>
    <head>
        <title>應用程式名稱 - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            這是主要的側邊欄。
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>
```
這個檔案包含了傳統的 HTML 語法。

不同的是，@section 指令定義一個內容區塊，

而 @yield 指令被用來顯示給定區塊的內容。

現在，我們已經定義了這個應用程式的佈局，

讓我們來定義一個繼承此佈局的子頁面。

## 繼承頁面佈局

你可以使用 Blade 的 @extends 指令指定子頁面應該「繼承」哪一個佈局。

當視圖 @extends Blade 的佈局之後，

即可使用 @section 指令將內容注入於佈局的區塊中。

切記，如上述範例所見，這些區塊的內容都會使用 @yield 顯示在佈局中：

```
<!-- 儲存於 resources/views/child.blade.php -->

@extends('layouts.master')

@section('title', '頁面標題')

@section('sidebar')
    @parent

    <p>這邊會附加在主要的側邊欄。</p>
@endsection

@section('content')
    <p>這是我的主要內容。</p>
@endsection

```



[顯示資料](https://laravel.tw/docs/5.2/blade#displaying-data)

你可以使用「大」括號包住變數以顯示傳遞至 Blade 視圖的資料。舉例而言，就像以下的路由設定：
```
Route::get('greeting', function () {
    return view('welcome', ['name' => 'Samantha']);
});
```
你可以像這樣顯示 name 變數的內容：
```
Hello, {{ $name }}.
```
當然，也不是一定只能顯示傳遞至視圖的變數內容。你也可以顯示 PHP 函式的結果。

實際上，你可以放置任何你需要的 PHP 程式碼到 Blade 顯示語法裡面：
```
目前的 UNIX 時間戳記為 {{ time() }}。
```
(  是放在 html 中)