# OpenCV native build provenance

The plugin's `libopencv_java4.so` files are rebuilt from the unmodified
OpenCV 4.8.0 source tree. They are not copied from the OpenCV 4.8.0 Android SDK
binary release.

## Pinned inputs

- Repository: <https://github.com/opencv/opencv.git>
- Tag: `4.8.0`
- Tag object: `53296de62872b5e7d042ddffb49679fbdcca99f6`
- Source commit: `f9a59f2592993d3dcc080e495f4f5e02dd8ec7ef`
- Android NDK: `28.2.13676358` (`r28c`, Clang 19.0.1)
- Android native API level: `24`
- Android SDK platform used by OpenCV's generated library project: `32`
- Android SDK CMake: `3.22.1`
- JDK used for OpenCV Java binding discovery: `17`
- Python used by OpenCV's Java binding generator: `3.10` or newer
- ABIs: `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`
- ELF `PT_LOAD` minimum alignment: `16384` bytes (`0x4000`), supplied explicitly
  to the NDK r28c linker (the r28 default) so the host-compatible runtime loads on
  16 KB page size devices; the r28c lld layout also keeps writable data off the
  pages protected as RELRO

The build uses OpenCV's official CMake project with every pinned option in
[`scripts/opencv/build-native-aar.ps1`](scripts/opencv/build-native-aar.ps1).
Each ABI is configured independently and only the `opencv_java` target is
built. This preserves Java/JNI wrapper generation while avoiding the unrelated
auxiliary Android AAR build. OpenCV links against
`c++_shared`, but the packaging step omits `libc++_shared.so`; the compatible
AutoJs6 host owns and preloads that single process-wide runtime.

## Rebuild

Install the pinned NDK and CMake versions in an Android SDK, then run on
PowerShell 7 (`pwsh`; Windows PowerShell 5 treats the JDK version banner on stderr as an error):

```powershell
.\scripts\opencv\build-native-aar.ps1 `
    -AndroidSdk E:\.android\sdk `
    -JavaHome E:\.java\jdk-17.0.12 `
    -PythonExecutable C:\Python313\python.exe
```

The script verifies the OpenCV commit and tool versions, builds all four ABIs,
and deterministically packages only `libopencv_java4.so` into
`libs/opencv-native-4.8.0.aar`. It writes the AAR and per-ABI SHA-256 hashes,
GNU Build IDs, Android API level, NDK release ident, and compiler ident to
[`libs/opencv-native-4.8.0.provenance.json`](libs/opencv-native-4.8.0.provenance.json).
The manifest also records every ELF `PT_LOAD` alignment; packaging fails if any
segment is aligned below 16 KB.

Run the normal release gate after rebuilding:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:verifyOpenCvApks
```

The gate rejects unexpected ABIs or native libraries, an Android NDK ident
other than `r28c`, a native API level other than 24, provenance/hash drift,
ELF `PT_LOAD` alignment below 16 KB, and missing contract v2 NDK metadata in
either the application or service.

## 原生构建来源

插件中的 4 个 `libopencv_java4.so` 均从未经修改的 OpenCV 4.8.0 官方源码
提交 `f9a59f2592993d3dcc080e495f4f5e02dd8ec7ef` 重新构建, 使用 Android NDK
`28.2.13676358` (r28c, Clang 19.0.1), API 24, CMake 3.22.1 和 JDK 17. 上述 PowerShell 脚本会校验
输入版本, 通过 OpenCV 官方 CMake 工程仅构建 `opencv_java` 目标, 生成仅包含
OpenCV JNI 的 AAR,
并通过 `-Wl,-z,max-page-size=16384` 生成兼容 16 KB 内存页的 ELF, 将每个 ABI
的哈希, Build ID, Android ident, `PT_LOAD` 对齐值和编译器标识写入 provenance JSON.
插件不会携带 `libc++_shared.so`, 该进程级运行时由兼容的 AutoJs6 宿主统一提供.
