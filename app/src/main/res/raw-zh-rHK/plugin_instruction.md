OpenCV 插件為 AutoJs6 提供圖像處理所需的 OpenCV 4.8.0 原生運行庫. AutoJs6 的找圖, 找色, 模板匹配等圖像功能都依賴它完成運算; 插件啟用後由 AutoJs6 在需要時自動載入, 腳本無需改動.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 運行下文的第一段腳本, 輸出 OpenCV 的版本號即表示插件已生效.
3. 之後像平時一樣編寫和運行用到圖像功能的腳本, 無需額外設定.

### 在腳本中使用

以下腳本載入 OpenCV 並輸出其版本, 可用於確認插件已生效:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

圖像功能的寫法與以往相同, 例如在截圖中查找按鈕的位置:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- 依賴 OpenCV 的圖像方法會自動載入 OpenCV, 不必先調用 `images.initOpenCvIfNeeded()`.
- 腳本也可以直接使用 `org.opencv` 包中的 OpenCV Java 類, 例如 `org.opencv.core.Core` 與 `org.opencv.imgproc.Imgproc`; 使用前先調用 `images.initOpenCvIfNeeded()`.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 插件沒有介面與啟動器圖示, 由 AutoJs6 在後台調用, 不需要額外權限.

### 常見問題

**更新插件後仍在使用舊版本的原因**

OpenCV 一旦載入就會隨 AutoJs6 進程保留, 更新插件不會替換正在使用的舊版本. 完全退出並重新啟動 AutoJs6 後, 新版本即可生效.

**打包包含多種架構的應用時的要求**

AutoJs6 打包應用時, OpenCV 由本插件提供. 插件中心安裝的是與本機架構對應的版本, 只能提供該架構的 OpenCV; 打包面向多種架構的應用時, 請改裝項目主頁發行版本中包含全部架構的 `universal` 安裝包.

圖像功能的用法見 [AutoJs6 文檔 > 圖像](https://supermonster003.github.io/AutoJs6-Documentation/#/image), 其他資訊見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV).
