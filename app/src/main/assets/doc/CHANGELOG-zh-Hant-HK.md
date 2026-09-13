******

### 發行歷史

******

# v1.1.2

###### 2026/09/13

* `優化` 以 NDK r28c (28.2.13676358, Clang 19.0.1) 重新構建 4 個 ABI 的 `libopencv_java4.so`, 保持 16 KB `PT_LOAD` 對齊, 且 RELRO 段末尾之後不再與可寫資料共用記憶體頁; provenance 清單, 構建門禁與 README 同步更新為 r28c
* `優化` 最低宿主版本提升至 build 5280, 該版本起宿主同時接受 r26b 與 r28c 構建的 OpenCV 原生庫
* `優化` 發佈下載檔案產生前校驗 APK 版本, 簽署與完整變體集合

# v1.1.1

###### 2026/09/11

* `優化` 建置階段校驗 64 位原生程式庫的 16 KB 頁面大小對齊, 檢查 manifest 契約並輸出 JSON 報告

# v1.1.0

###### 2026/08/31

* `新增` 發佈下載現統一包含 5 個架構安裝包, `SHA256SUMS.txt` 與原生構建 provenance 清單, 方便按裝置選包並獨立核驗檔案
* `修復` 以 16 KB `PT_LOAD` 對齊重新構建 4 個 ABI 的原生庫並加入發佈門禁, 使 OpenCV 可在 16 KB page-size Android 裝置上載入, 同時保持對 4 KB 裝置的兼容
* `優化` 擴充插件中心說明與 10 語言 README: 加入真實啟用狀態截圖和可直接運行的自檢腳本, 輸出 OpenCV 版本與目前進程 ABI
* `優化` 增強支援 ABI 的識別邏輯: 覆蓋 universal, 單架構與 split 安裝, 並能在 APK 路徑缺失或損壞時繼續掃描或使用已提取原生庫回退

# v1.0.0

###### 2026/07/22

* `新增` 首個正式版本: 為 AutoJs6 的圖像 API 提供 OpenCV 4.8.0 原生運行時, 宿主保留腳本調用的 OpenCV Java API, 插件攜帶與之精確匹配的 `libopencv_java4.so`
* `新增` 支援被 AutoJs6 自動發現與兼容性協商: 通過 `org.autojs.plugin.INFO` 與 `org.autojs.plugin.OPENCV` action (`opencv-runtime` category) 向宿主提供版本, 契約與指紋等元數據
* `新增` 提供 `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` 四種單架構安裝包與包含全部架構的 `universal` 包, 並按安裝包實際內容動態上報支援的架構
* `新增` 插件資訊, 使用說明, README 與更新日誌覆蓋 10 種語言: 簡體中文, 香港繁體, 台灣繁體, 英語, 法語, 西班牙語, 日語, 韓語, 俄語與阿拉伯語
* `新增` 內置構建門禁: 校驗原生庫清單, ELF 架構, payload 雜湊, Java API 指紋, 重複 OpenCV Java 類與許可資源, 發佈構建還要求配置受信任的簽名身份
* `新增` 每個安裝包內置 OpenCV 4.8.0 及其靜態第三方組件的完整許可原文; `libc++_shared.so` 由兼容的 AutoJs6 宿主統一提供並預先載入, 插件不重複打包
* `修復` 改用 Android NDK 26 (API 24) 從官方源代碼重建 OpenCV 4.8.0 原生庫, 使插件與宿主共用同源 C++ 運行時, 修復異常跨越不兼容運行時邊界導致 AutoJs6 崩潰的問題
