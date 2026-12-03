******

### Historial de versiones

******

# v1.1.6

###### 2026/12/04

* `Mejora` Se reescribieron las instrucciones del Centro de plugins en cuatro partes: primeros pasos, uso en scripts, requisitos y preguntas frecuentes
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

# v1.1.5

###### 2026/10/05

* `Mejora` Los iconos del centro de plugins usan los tamaños, posiciones, imágenes claras y oscuras y fondos circulares ajustados en Icon Studio, conservando fuentes y parámetros reproducibles
* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador

# v1.1.4

###### 2026/09/19

* `Corrección` Advertencias de lectura de SDK XML v4 con AGP 9.1 y comprobaciones de alineación nativa de APK activadas por error al ensamblar pruebas unitarias JVM, mediante los plugins de compilación compartidos 1.8.3
* `Mejora` compileSdk y targetSdk suben a 37 (Android 17); el comportamiento del plugin no depende del nuevo objetivo

# v1.1.3

###### 2026/09/13

* `Corrección` Las fechas de versión mantienen un formato uniforme en inglés
* `Corrección` Alinear la versión mínima del host en ejecución con el requisito del manifiesto r28c (5280)
* `Mejora` Validación de las versiones, firmas y variantes completas de los APK antes de crear los archivos de descarga

# v1.1.2

###### 2026/09/13

* `Mejora` Se reconstruyeron los 4 binarios `libopencv_java4.so` (uno por ABI) con NDK r28c (28.2.13676358, Clang 19.0.1), manteniendo la alineación `PT_LOAD` de 16 KB y un diseño RELRO que ya no comparte páginas con datos escribibles; el manifiesto de provenance, la verificación de compilación y el README fijan ahora r28c
* `Mejora` La versión mínima del host sube al build 5280, el primero que acepta bibliotecas nativas de OpenCV compiladas tanto con r26b como con r28c

# v1.1.1

###### 2026/09/11

* `Mejora` Verificación de compilación de la alineación de páginas de 16 KB en bibliotecas nativas de 64 bits, con controles del contrato manifest e informes JSON

# v1.1.0

###### 2026/08/31

* `Función` Las descargas de la versión ahora reúnen los 5 APK de arquitectura, `SHA256SUMS.txt` y el manifiesto de procedencia de la compilación nativa para elegir el paquete correcto y verificar los archivos de forma independiente
* `Corrección` Se reconstruyeron las bibliotecas nativas de los 4 ABI con alineación `PT_LOAD` de 16 KB y se añadieron controles de publicación para que OpenCV cargue en dispositivos Android con páginas de 16 KB sin perder compatibilidad con dispositivos de 4 KB
* `Mejora` Las instrucciones del centro de complementos y el README en 10 idiomas ahora incluyen una captura real del estado habilitado y un script de autocomprobación que muestra la versión de OpenCV y el ABI del proceso
* `Mejora` La detección de ABI compatibles ahora cubre instalaciones universal, de un solo ABI y split, continúa ante rutas APK ausentes o dañadas y recurre a la biblioteca nativa extraída

# v1.0.0

###### 2026/07/22

* `Función` Primera versión oficial: proporciona el entorno de ejecución nativo de OpenCV 4.8.0 que respalda las API de imágenes de AutoJs6; el host conserva la API Java de OpenCV que llaman los scripts, mientras que el plugin incorpora `libopencv_java4.so`, que coincide exactamente con ella
* `Función` Descubrimiento automático y negociación de compatibilidad con AutoJs6 mediante las acciones `org.autojs.plugin.INFO` y `org.autojs.plugin.OPENCV` (categoría `opencv-runtime`), exponiendo al host los metadatos de versión, contrato y huella
* `Función` Cinco variantes de APK: `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`, más un paquete `universal` todo en uno, con las arquitecturas compatibles informadas dinámicamente según el contenido real del APK
* `Función` Metadatos del plugin, instrucciones, README y changelog disponibles en 10 idiomas: chino simplificado, chino tradicional (Hong Kong y Taiwán), inglés, francés, español, japonés, coreano, ruso y árabe
* `Función` Controles de compilación integrados que verifican el inventario de bibliotecas nativas, las arquitecturas ELF, los hashes de las cargas útiles, la huella de la API Java, las clases Java de OpenCV duplicadas y los recursos de licencia; las compilaciones publicables exigen además una identidad de firma de confianza
* `Función` Textos completos de las licencias de OpenCV 4.8.0 y de sus componentes de terceros enlazados estáticamente incluidos en cada APK; `libc++_shared.so` lo proporciona y precarga un host AutoJs6 compatible en lugar de duplicarse en el plugin
* `Corrección` Se reconstruyeron las bibliotecas nativas de OpenCV 4.8.0 desde las fuentes oficiales con Android NDK 26 (API 24) para que el plugin y el host compartan la misma familia de entornos de ejecución de C++, corrigiendo los cierres inesperados de AutoJs6 causados por excepciones que cruzan fronteras de entornos de ejecución incompatibles
