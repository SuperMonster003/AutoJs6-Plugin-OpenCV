The OpenCV plugin provides the OpenCV 4.8.0 native runtime that AutoJs6 needs for image processing. Image features of AutoJs6 such as finding images, finding colors and template matching all rely on it; once the plugin is enabled, AutoJs6 loads it automatically when needed and scripts need no changes.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Run the first script below. An output of the OpenCV version means the plugin is working.
3. From then on, write and run scripts that use image features as usual, without extra setup.

### Using it in scripts

The following script loads OpenCV and prints its version, which confirms that the plugin is working:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

Image features are written as before, for example finding the position of a button in a screenshot:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- Image methods that rely on OpenCV load it automatically, so there is no need to call `images.initOpenCvIfNeeded()` first.
- Scripts can also use the OpenCV Java classes in the `org.opencv` package directly, such as `org.opencv.core.Core` and `org.opencv.imgproc.Imgproc`; call `images.initOpenCvIfNeeded()` before using them.

### Requirements

- Android 7.0 or later, AutoJs6 6.8.0 or later.
- The plugin has no interface or launcher icon. AutoJs6 calls it in the background, and it needs no extra permissions.

### FAQ

**Why the old version is still in use after updating the plugin**

Once loaded, OpenCV stays in the AutoJs6 process, so updating the plugin does not replace the version in use. Exit AutoJs6 completely and start it again, and the new version takes effect.

**Requirements for building apps for several architectures**

When AutoJs6 builds an app, OpenCV comes from this plugin. The Plugin Center installs the version for the architecture of this device, which can only provide OpenCV for that architecture; to build apps for several architectures, install the `universal` package with all architectures from the releases on the project homepage instead.

See [AutoJs6 documentation > Images](https://supermonster003.github.io/AutoJs6-Documentation/#/image) for image features, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV) for other information.
