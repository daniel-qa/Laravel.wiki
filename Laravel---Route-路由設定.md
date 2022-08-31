https://ithelp.ithome.com.tw/articles/10284133

## 路由定義
Laravel 的路由定義檔案位於 routes/web.php 中，以下是一組基本的路由定義：
```
Route::get('/', function () {
    return view('welcome');
});
```

## 路由重新導向

如果你要重新導向至另一路由，可搭配 Route::redirect() 使用：
```
/* 可使用第三個參數自定義狀態碼(預設為302) */
Route::redirect('/here', '/there', 301);
```

## 路由處理
除了回傳 view 之外，也可以使用字串傳遞 controller 名稱與方法：
```
/* 需使用 controller 的 namespace */
use App\Http\Controllers\UserController;

Route::get('/user', [UserController::class, 'index']);
```
```
/* controller 名稱空間與 method 名稱使用 @ 隔開 */
Route::get('/user', 'App\Http\Controllers\UserController@index');
```
上面兩種語法結果相同，只差在是否使用名稱空間，注意第二種語法需將 controller 的名稱空間輸入完整，否則 Laravel 會找不到目標。