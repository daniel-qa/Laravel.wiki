https://ithelp.ithome.com.tw/articles/10284133

## 路由重新導向

如果你要重新導向至另一路由，可搭配 Route::redirect() 使用：
```
/* 可使用第三個參數自定義狀態碼(預設為302) */
Route::redirect('/here', '/there', 301);
```