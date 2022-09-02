https://behmaster.com/zh-TW/17-methods-to-optimize-laravel-performance/

# 優化作曲家

Laravel 使用一個名為 Composer 的單獨工具來管理不同的依賴項。 當您最初安裝 Composer 時，默認情況下它會將開發依賴項加載到您的系統中。

這些依賴項對於開發網站很有用。 但是，一旦您的網站完全投入運營，就不再需要它們，事實上，它們只會減慢速度。

當使用 Composer 安裝包時，使用 --no-dev 及 -o 刪除dev依賴的參數如下：
```
composer install --prefer-dist --no-dev -o
```
此命令允許 Composer 創建用於優化自動加載器和提高性能的目錄。 它只是請求獲取和打包官方發行版，沒有開發依賴項。

注意不要消除任何運行時依賴項。 這可能會危及您網站的性能，甚至導致其崩潰。

***
## 類別緩存
將常用加載的類別合併到一個文件，提高運作效率 會生成 bootstrap/cache/compiled.php 和 bootstrap/cache/services.json 兩個檔案
```
php artisan optimize --force
```
可透過下方指令清除緩存
```
php artisan clear-compiled
```
## Composer 自動載入緩存
將 composer PSR-0, PSR-4 緩存成為類別對應表，提高加載效率
```
composer dumpautoload -o
```
(留意! 在 php artisan optimize –force 就已有包含 composer dumpautoload -o 這個行為)
