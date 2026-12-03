OpenCV 外掛為 AutoJs6 提供影像處理所需的 OpenCV 4.8.0 原生執行庫. AutoJs6 的找圖, 找色, 範本比對等影像功能都依賴它完成運算; 外掛啟用後由 AutoJs6 在需要時自動載入, 指令碼無需改動.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 執行下文的第一段指令碼, 輸出 OpenCV 的版本號即表示外掛已生效.
3. 之後像平時一樣編寫和執行用到影像功能的指令碼, 無需額外設定.

### 在指令碼中使用

以下指令碼載入 OpenCV 並輸出其版本, 可用於確認外掛已生效:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

影像功能的寫法與以往相同, 例如在截圖中尋找按鈕的位置:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- 依賴 OpenCV 的影像方法會自動載入 OpenCV, 不必先呼叫 `images.initOpenCvIfNeeded()`.
- 指令碼也可以直接使用 `org.opencv` 套件中的 OpenCV Java 類別, 例如 `org.opencv.core.Core` 與 `org.opencv.imgproc.Imgproc`; 使用前先呼叫 `images.initOpenCvIfNeeded()`.

### 執行需求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 外掛沒有介面與啟動器圖示, 由 AutoJs6 在背景呼叫, 不需要額外權限.

### 常見問題

**更新外掛後仍在使用舊版本的原因**

OpenCV 一旦載入就會隨 AutoJs6 程序保留, 更新外掛不會替換正在使用的舊版本. 完全結束並重新啟動 AutoJs6 後, 新版本即可生效.

**封裝包含多種架構的應用程式時的要求**

AutoJs6 封裝應用程式時, OpenCV 由本外掛提供. 外掛中心安裝的是與本機架構對應的版本, 只能提供該架構的 OpenCV; 封裝支援多種架構的應用程式時, 請改裝專案主頁發行版本中包含全部架構的 `universal` 安裝檔.

影像功能的用法見 [AutoJs6 文件 > 影像](https://supermonster003.github.io/AutoJs6-Documentation/#/image), 其他資訊見 [專案主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV).
