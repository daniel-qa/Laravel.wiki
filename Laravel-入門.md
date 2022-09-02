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