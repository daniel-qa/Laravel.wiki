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

## 路由參數
如果你定義的路由有參數，也能用以下的語法將參數傳入匿名函式：
```
Route::get('/user/{id}/profile', function ($id) {
    /* 參數 id 將被傳入 */
})
/* 在參數的後面加上 ? 可使參數變成選用，這種情況下也需定義預設值給路由 */
Route::get('/user/{id?}/profile', function ($id = 1) {
})
```

## 路由名稱
在專案其他地方要引用路由時，可先替路由命名，就可以使用 route() 引用路由：
```
/* 在路由後方使用 name 替路由命名 */
Route::get('/user/profile', function () {
})->name('profile');
/* 使用 route() 引用路由 */
route('profile')
/* 傳遞參數給 route() */
route('profile', ['id' => 1])
```
## 路由前綴
若有路由共用一組路徑名稱，可使用 prefix() 進行設定：
```
/* 範例中代表請求路徑需符合 admin/users 才會匹配路由 */
Route::prefix('admin')->group(function () {
    Route::get('/users', function () {
    });
});
```

## 路由群組
若有複數路由共用 middleware、prefix 等等設定可將路由群組化：
```
/* 使用 group 將複數路由群組化，範例中兩組 Route::get() 路由將同時套用相同的 middleware 設定 */
Route::middleware(['first', 'second'])->group(function () {
    Route::get('/');
    Route::get('/user/profile');
});
```