El plugin OpenCV proporciona el runtime nativo de OpenCV 4.8.0 que AutoJs6 necesita para procesar imágenes. Las funciones de imagen de AutoJs6, como buscar imágenes, buscar colores y la coincidencia de plantillas, dependen de él; una vez activado el plugin, AutoJs6 lo carga automáticamente cuando hace falta y los scripts no necesitan cambios.

### Primeros pasos

1. Compruebe que este plugin está activado en el Centro de plugins de AutoJs6.
2. Ejecute el primer script de abajo. Si muestra la versión de OpenCV, el plugin está funcionando.
3. A partir de ahí, escriba y ejecute como siempre los scripts que usan funciones de imagen, sin configuración adicional.

### Uso en scripts

El siguiente script carga OpenCV y muestra su versión, lo que confirma que el plugin funciona:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

Las funciones de imagen se escriben igual que antes, por ejemplo para encontrar la posición de un botón en una captura de pantalla:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- Los métodos de imagen que dependen de OpenCV lo cargan automáticamente, así que no hace falta llamar antes a `images.initOpenCvIfNeeded()`.
- Los scripts también pueden usar directamente las clases Java de OpenCV del paquete `org.opencv`, como `org.opencv.core.Core` y `org.opencv.imgproc.Imgproc`; llame a `images.initOpenCvIfNeeded()` antes de usarlas.

### Requisitos

- Android 7.0 o posterior, AutoJs6 6.8.0 o posterior.
- El plugin no tiene interfaz ni icono en el lanzador. AutoJs6 lo llama en segundo plano y no requiere permisos adicionales.

### Preguntas frecuentes

**Motivos por los que se sigue usando la versión anterior tras actualizar el plugin**

Una vez cargado, OpenCV permanece en el proceso de AutoJs6, así que actualizar el plugin no sustituye la versión en uso. Salga por completo de AutoJs6 y vuelva a iniciarlo para que la nueva versión surta efecto.

**Requisitos para crear aplicaciones para varias arquitecturas**

Cuando AutoJs6 crea una aplicación, OpenCV procede de este plugin. El Centro de plugins instala la versión de la arquitectura de este dispositivo, que solo proporciona OpenCV para ella; para crear aplicaciones para varias arquitecturas, instale en su lugar el paquete `universal` con todas las arquitecturas, disponible en las versiones publicadas de la página del proyecto.

Consulte [Documentación de AutoJs6 > Imágenes](https://supermonster003.github.io/AutoJs6-Documentation/#/image) para las funciones de imagen, y la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV) para más información.
