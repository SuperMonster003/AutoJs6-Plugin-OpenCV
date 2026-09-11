******

### 發行記錄

******

# v1.1.2

###### 2026/09/12

* `改善` 以 NDK r28c (28.2.13676358, Clang 19.0.1) 重新建置 4 個 ABI 的 `libopencv_java4.so`, 保持 16 KB `PT_LOAD` 對齊, 且 RELRO 區段末尾之後不再與可寫資料共用記憶體頁; provenance 清單, 建置門禁與 README 同步更新為 r28c
* `改善` 最低宿主版本提升至 build 5280, 該版本起宿主同時接受 r26b 與 r28c 建置的 OpenCV 原生程式庫

# v1.1.1

###### 2026/09/11

* `改善` 建置階段校驗 64 位原生函式庫的 16 KB 頁面大小對齊, 檢查 manifest 契約並輸出 JSON 報告

# v1.1.0

###### 2026/08/31

* `新增` 發行下載現統一包含 5 個架構安裝套件, `SHA256SUMS.txt` 與原生建置 provenance 清單, 方便依裝置選擇套件並獨立驗證檔案
* `修正` 以 16 KB `PT_LOAD` 對齊重新建置 4 個 ABI 的原生程式庫並加入發行門檻, 使 OpenCV 可在 16 KB page-size Android 裝置上載入, 同時維持對 4 KB 裝置的相容性
* `改善` 擴充外掛中心說明與 10 種語言 README: 加入實際啟用狀態截圖和可直接執行的自我檢查腳本, 輸出 OpenCV 版本與目前行程 ABI
* `改善` 強化支援 ABI 的辨識邏輯: 涵蓋 universal, 單一架構與 split 安裝, 並能在 APK 路徑遺失或損壞時繼續掃描或使用已擷取原生程式庫備援

# v1.0.0

###### 2026/07/22

* `新增` 首個正式版本: 為 AutoJs6 的影像 API 提供 OpenCV 4.8.0 原生執行環境, 主程式保留腳本呼叫的 OpenCV Java API, 外掛攜帶與之精確相符的 `libopencv_java4.so`
* `新增` 支援被 AutoJs6 自動發現與相容性協商: 透過 `org.autojs.plugin.INFO` 與 `org.autojs.plugin.OPENCV` action (`opencv-runtime` category) 向主程式提供版本, 契約與指紋等中繼資料
* `新增` 提供 `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` 四種單一架構安裝套件與包含全部架構的 `universal` 套件, 並依安裝套件實際內容動態回報支援的架構
* `新增` 外掛資訊, 使用說明, README 與更新記錄涵蓋 10 種語言: 簡體中文, 香港繁體, 台灣繁體, 英文, 法文, 西班牙文, 日文, 韓文, 俄文與阿拉伯文
* `新增` 內建建置門禁: 驗證原生程式庫清單, ELF 架構, payload 雜湊, Java API 指紋, 重複 OpenCV Java 類別與授權資源, 發布建置還要求設定受信任的簽章身分
* `新增` 每個安裝套件內建 OpenCV 4.8.0 及其靜態第三方元件的完整授權原文; `libc++_shared.so` 由相容的 AutoJs6 主程式統一提供並預先載入, 外掛不重複打包
* `修正` 改用 Android NDK 26 (API 24) 從官方原始碼重建 OpenCV 4.8.0 原生程式庫, 使外掛與主程式共用同源 C++ 執行環境, 修正例外跨越不相容執行環境邊界導致 AutoJs6 當機的問題
