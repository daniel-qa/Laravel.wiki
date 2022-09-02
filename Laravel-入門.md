https://www.notes-hz.com/post/194

## Laravel 入門 - 架構介紹

### Laravel 目錄架構
本節介紹一下 laravel 的目錄架構
```
app 
－應用程式的核心文件，包含之後會介紹到的 Controller 以及 Middleware 等。

controllers
－controllers 在 app 目錄底下，專門存放程式的控制器。而控制器負責將資料丟給 view 前端來顯示。

bootstrap
－啟動框架自動載入的設定檔、cache 資料夾以及框架最佳化的一些檔案。

config
－應用程式的設定檔

database
－資料庫遷移及填充檔案

public
－程式的進入點以及公開資源檔案（如 JS、CSS、圖片檔案等）

resources
－ 存放 views（視圖）、資源原始檔案（ SASS、LESS 等）以及語言檔

views
－views 在 resources 資料夾底下，專門存放視圖資源，laravel 的模板稱為 blade，故檔案通常以 xxx.blade.php 命名

routes
－其中的 web.php 以及 api.php 用來設定應用程式的路由（網址）

vendor
－composer預設的相依性套件資料夾，基本上不會動到
```
## Laravel 入門 - Route應用與介紹
https://www.notes-hz.com/post/195

### Laravel 的 routes 資料夾
簡單介紹一下這 route資料夾裡面的四支檔案：
```
api.php
包含RouteServiceProvider放置在api中間件組中的路由。

channels.php
註冊應用程式支持的所有事件廣播的地方。

console.php
定義php artisan的指令。

web.php
文件包含 RouteServiceProvider 放置在 web 中間件組中的路由。大多數的應用，都是以web.php文件定義路由開始的。
```
```
web.php 與 api.php 都是宣告路由，最大的差異是 web.php 比起 api.php 多支持了 CSRF防護、session 以及 cookie 加密，
而 api.php 中的路由僅支持無狀態的路由，
所以 laravel 官方文件提到了“如果你的應用不提供無狀態的、RESTful 風格的 API，
則所有的路由都應該在 web.php 文件中定義。”

基本上本文所有的 route 都宣告在 web.php 當中。
```
### 基本路由宣告
```
Route::get('/', function () {
    return view('welcome');
});
```
路由的宣告很簡單，先宣告你要使用的 http 方法，再帶入兩個參數：一是你要的 url 名稱，二是閉包。

這裡範例中的閉包是回傳一個叫做 welcome 的 view，這個方法在後面文章當中我們會更詳細地說明。

### 帶有必要參數的路由
實務上常有需要讓 url 帶有查詢參數的情況，例如一篇文章的 url 可能會是  "/articles/文章ID" 的格式，那如何宣告呢？
```
Route::get('/articles/{id}',function($id){
    return 'articles_id:'.$id;
});
```
利用 { }  大括號包在路由名稱當中，並記得在閉包帶入參數。由於是必要參數，若參數為空會被導向 404 錯誤唷！

### 帶有選擇性參數的路由
如果你的參數不是必須的，例如文章列表的頁數，你可以這樣做：
```
Route::get('/articles/{page?}',function($page){
    return $page;
});
```
在參數名稱後加上 " ? " 問號即可！但要注意，如果 $page 變數為空，會被 laravel 報錯 define 值，記得要給予預設值。

如果你有發現，上面路由的方法都是 get ，因為 get 方法就是藉由 url 取值。