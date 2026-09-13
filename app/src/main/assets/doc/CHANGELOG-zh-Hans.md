******

### 发行历史

******

# v1.1.2

###### 2026/09/13

* `修复` 版本日期保持统一的英文格式
* `优化` 以 NDK r28c (28.2.13676358, Clang 19.0.1) 重新构建 4 个 ABI 的 `libopencv_java4.so`, 保持 16 KB `PT_LOAD` 对齐, 且 RELRO 段末尾之后不再与可写数据共用内存页; provenance 清单, 构建门禁与 README 同步更新为 r28c
* `优化` 最低宿主版本提升至 build 5280, 该版本起宿主同时接受 r26b 与 r28c 构建的 OpenCV 原生库
* `优化` 发布下载文件生成前校验 APK 版本, 签名与完整变体集合

# v1.1.1

###### 2026/09/11

* `优化` 构建阶段校验 64 位原生库的 16 KB 页大小对齐, 检查 manifest 契约并输出 JSON 报告

# v1.1.0

###### 2026/08/31

* `新增` 发布下载现统一包含 5 个架构安装包, `SHA256SUMS.txt` 与原生构建 provenance 清单, 便于按设备选包并独立核验文件
* `修复` 以 16 KB `PT_LOAD` 对齐重新构建 4 个 ABI 的原生库并加入发布门禁, 使 OpenCV 可在 16 KB page-size Android 设备上加载, 同时保持对 4 KB 设备的兼容
* `优化` 扩充插件中心说明与 10 语言 README: 加入真实启用状态截图和可直接运行的自检脚本, 输出 OpenCV 版本与当前进程 ABI
* `优化` 增强支持 ABI 的识别逻辑: 覆盖 universal, 单架构与 split 安装, 并能在 APK 路径缺失或损坏时继续扫描或使用已提取原生库回退

# v1.0.0

###### 2026/07/22

* `新增` 首个正式版本: 为 AutoJs6 的图像 API 提供 OpenCV 4.8.0 原生运行时, 宿主保留脚本调用的 OpenCV Java API, 插件携带与之精确匹配的 `libopencv_java4.so`
* `新增` 支持被 AutoJs6 自动发现与兼容性协商: 通过 `org.autojs.plugin.INFO` 与 `org.autojs.plugin.OPENCV` action (`opencv-runtime` category) 向宿主提供版本, 契约与指纹等元数据
* `新增` 提供 `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` 四种单架构安装包与包含全部架构的 `universal` 包, 并按安装包实际内容动态上报支持的架构
* `新增` 插件信息, 使用说明, README 与更新日志覆盖 10 种语言: 简体中文, 香港繁体, 台湾繁体, 英语, 法语, 西班牙语, 日语, 韩语, 俄语与阿拉伯语
* `新增` 内置构建门禁: 校验原生库清单, ELF 架构, payload 哈希, Java API 指纹, 重复 OpenCV Java 类与许可资源, 发布构建还要求配置受信任的签名身份
* `新增` 每个安装包内置 OpenCV 4.8.0 及其静态第三方组件的完整许可原文; `libc++_shared.so` 由兼容的 AutoJs6 宿主统一提供并预加载, 插件不重复打包
* `修复` 改用 Android NDK 26 (API 24) 从官方源码重建 OpenCV 4.8.0 原生库, 使插件与宿主共用同源 C++ 运行时, 修复异常跨越不兼容运行时边界导致 AutoJs6 崩溃的问题
