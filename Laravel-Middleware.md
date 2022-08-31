https://ithelp.ithome.com.tw/articles/10208371

* 開始使用 Middleware:
Artisan command:
```
php artisan make:middleware filename
```

Laravel 預設和新創建的 middleware 都存放在 app/Http/Middleware 裡.

p.s 簡單說，就是先處理，還是後處理

## Before & After Middleware

* Before Middleware

故名思議，Before Middleware 我翻譯成「前行中介層」，就是先執行中介層內容，再丟給下一個接收的人處理。
```
<?php

namespace App\Http\Middleware;

use Closure;

class BeforeMiddleware
{
    public function handle($request, Closure $next)
    {
        // Perform action       //先執行任務  
        echo 'before'.'<br/>';
        return $next($request); //這裡才處理 request
    }
}
```
* After Middleware
顧名思義，就是與 Before Middleware 相反，我稱之為「後行中介層」，就是先請下一個接收 request 的人先執行，執行完在回頭執行中介層內容。
```
<?php

namespace App\Http\Middleware;

use Closure;

class AfterMiddleware
{
    public function handle($request, Closure $next)
    {
        $response = $next($request); //先處理 request （next 本身是閉包，會先處理 request)
        // Perform action			 //這裡才執行任務
        echo '</br>'.'after';
        return $response;
    }
}
```