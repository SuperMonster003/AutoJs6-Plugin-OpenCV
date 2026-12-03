OpenCV 플러그인은 AutoJs6 의 이미지 처리에 필요한 OpenCV 4.8.0 네이티브 런타임을 제공합니다. AutoJs6 의 이미지 찾기, 색상 찾기, 템플릿 매칭 등 이미지 기능은 모두 이 런타임에 의존합니다. 플러그인을 활성화하면 AutoJs6 가 필요할 때 자동으로 불러오므로 스크립트를 바꿀 필요가 없습니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 활성화되어 있는지 확인합니다.
2. 아래의 첫 번째 스크립트를 실행합니다. OpenCV 버전이 출력되면 플러그인이 동작하는 것입니다.
3. 이후에는 이미지 기능을 쓰는 스크립트를 평소처럼 작성하고 실행하면 되며, 추가 설정은 필요하지 않습니다.

### 스크립트에서 사용하기

다음 스크립트는 OpenCV 를 불러와 버전을 출력하므로 플러그인이 동작하는지 확인할 수 있습니다:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

이미지 기능의 작성법은 이전과 같습니다. 예를 들어 스크린샷에서 버튼의 위치를 찾습니다:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- OpenCV 에 의존하는 이미지 메서드는 OpenCV 를 자동으로 불러오므로 먼저 `images.initOpenCvIfNeeded()` 를 호출할 필요가 없습니다.
- 스크립트에서 `org.opencv` 패키지의 OpenCV Java 클래스 (예: `org.opencv.core.Core`, `org.opencv.imgproc.Imgproc`) 를 직접 사용할 수도 있습니다. 사용하기 전에 `images.initOpenCvIfNeeded()` 를 호출하세요.

### 요구 사항

- Android 7.0 이상, AutoJs6 6.8.0 이상.
- 플러그인에는 화면과 런처 아이콘이 없으며 AutoJs6 가 백그라운드에서 호출합니다. 추가 권한은 필요하지 않습니다.

### 자주 묻는 질문

**플러그인을 업데이트해도 이전 버전이 계속 사용되는 이유**

OpenCV 는 한 번 불러오면 AutoJs6 프로세스에 남아 있으므로 플러그인을 업데이트해도 사용 중인 버전이 바뀌지 않습니다. AutoJs6 를 완전히 종료한 뒤 다시 시작하면 새 버전이 적용됩니다.

**여러 아키텍처용 앱을 패키징할 때의 요구 사항**

AutoJs6 가 앱을 패키징할 때 OpenCV 는 이 플러그인에서 제공됩니다. 플러그인 센터는 이 기기의 아키텍처에 맞는 버전을 설치하며, 이 버전은 해당 아키텍처의 OpenCV 만 제공합니다. 여러 아키텍처용 앱을 패키징하려면 프로젝트 홈페이지의 릴리스에서 모든 아키텍처가 들어 있는 `universal` 패키지를 대신 설치하세요.

이미지 기능의 사용법은 [AutoJs6 문서 > 이미지](https://supermonster003.github.io/AutoJs6-Documentation/#/image) 를, 기타 정보는 [프로젝트 홈페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV) 를 참고하세요.
