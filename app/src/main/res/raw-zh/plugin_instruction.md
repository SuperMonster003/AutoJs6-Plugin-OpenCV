OpenCV 插件为 AutoJs6 提供图像处理所需的 OpenCV 4.8.0 原生运行库. AutoJs6 的找图, 找色, 模板匹配等图像功能都依赖它完成运算; 插件启用后由 AutoJs6 在需要时自动加载, 脚本无需改动.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 运行下文的第一段脚本, 输出 OpenCV 的版本号即表示插件已生效.
3. 之后像平时一样编写和运行用到图像功能的脚本, 无需额外配置.

### 在脚本中使用

以下脚本加载 OpenCV 并输出其版本, 可用于确认插件已生效:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

图像功能的写法与以往相同, 例如在截图中查找按钮的位置:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- 依赖 OpenCV 的图像方法会自动加载 OpenCV, 不必先调用 `images.initOpenCvIfNeeded()`.
- 脚本也可以直接使用 `org.opencv` 包中的 OpenCV Java 类, 例如 `org.opencv.core.Core` 与 `org.opencv.imgproc.Imgproc`; 使用前先调用 `images.initOpenCvIfNeeded()`.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 插件没有界面与启动器图标, 由 AutoJs6 在后台调用, 不需要额外权限.

### 常见问题

**更新插件后仍在使用旧版本的原因**

OpenCV 一旦加载就会随 AutoJs6 进程保留, 更新插件不会替换正在使用的旧版本. 完全退出并重新启动 AutoJs6 后, 新版本即可生效.

**打包包含多种架构的应用时的要求**

AutoJs6 打包应用时, OpenCV 由本插件提供. 插件中心安装的是与本机架构对应的版本, 只能提供该架构的 OpenCV; 打包面向多种架构的应用时, 请改装项目主页发行版本中包含全部架构的 `universal` 安装包.

图像功能的用法见 [AutoJs6 文档 > 图像](https://supermonster003.github.io/AutoJs6-Documentation/#/image), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV).
