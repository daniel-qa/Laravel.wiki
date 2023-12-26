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



