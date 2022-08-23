https://laravel.tw/docs/5.2/requests

# 取得請求
要透過依賴注入的方式取得 HTTP 請求的實例，你必須在控制器的建構函子或方法中，使用 Illuminate\Http\Request 型別提示。當前的請求實例就會自動由[服務容器](https://laravel.tw/docs/5.2/container)注入：