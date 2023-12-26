# webpack --watch 效能調校


對於 Laravel 使用的 Webpack，通常是通過 Laravel Mix 進行管理。Laravel Mix 是一個封裝了 Webpack 的 API，讓你可以更容易地定義基於 Webpack 的構建流程。

在 Laravel 中，Webpack 的配置通常是由 Laravel Mix 提供的，而不是直接修改 Webpack 的原生配置文件。你可以在 Laravel 專案的 webpack.mix.js 文件中設定類似的選項。

關於輪詢間隔的設定在 Laravel Mix 中的示例可能如下：

javascript
```
mix.options({
    watchOptions: {
        poll: 1000, // 設置輪詢間隔為 1 秒
    },
});
```

這段代碼會將輪詢間隔設置為 1 秒，你可以將這個片段加入到你的 webpack.mix.js 文件中，進行相應的設定。



## 如果你**使用 Laradock 作為開發環境，你仍然可以調整 Laravel Mix 的設定，但是配置文件的位置可能會有所不同**。


在 Laradock 中，Laravel 專案應該是掛載到容器中的一個目錄，通常是 **/var/www** 或者類似的目錄。

在這個 Laravel 專案目錄中，你應該能夠找到 **webpack.mix.js** 文件，**這是 Laravel Mix 的配置文件**。

你可以在這個 webpack.mix.js 文件中找到 Mix 的相關設定，並根據之前提到的方式，添加或調整相應的選項，比如調整輪詢間隔。

在 Laradock 中運行 Laravel 專案時，修改 webpack.mix.js 中的選項後，你可能需要重新啟動 Mix 或者重新構建前端資源，具體操作取決於你的項目設定和工作流程。

如果你在 Laradock 中無法找到 webpack.mix.js 文件，請確認你的 Laravel 專案是否正確地映射到了 Laradock 容器中，有時配置可能會根據個人需求或團隊慣例進行更改。

***
你可以將設置輪詢間隔的部分整合到你提供的設定檔中，具體來說，可以這樣做：

```
const mix = require('laravel-mix');

mix.webpackConfig({
    // ...其他設定...

    module: {
        rules: [
            {
                test: /\.vue$/,
                loader: 'vue-loader',
                exclude: /bower_components/,
                options: {
                    loaders: Config.extractVueStyles ? {
                        // ...其他 loader 配置...
                    } : {
                        // ...其他 loader 配置...
                    },
                    postcss: Config.postCss,
                    preLoaders: Config.vue.preLoaders,
                    postLoaders: Config.vue.postLoaders,
                    esModule: Config.vue.esModule
                }
            },
            // ...其他規則...
        ]
    },
    // ...其他設定...
});

// 在設定檔的最後加入這段代碼來設置輪詢間隔
mix.options({
    watchOptions: {
        poll: 1000, // 設置輪詢間隔為 1 秒
    },
});
```