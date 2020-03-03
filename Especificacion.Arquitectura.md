El programa consiste en un editor de presentaciones que responde a comandos de voz.

Se compone de:

* una interfaz "GUI" principal de usuario. El programa es de escritorio y portable en varios sistemas operativos.
* una interfaz "speech" para recibir comandos de voz y traducirlos en texto (instrucciones para el programa).
* una interfaz "editor" de usuario para editar texto e insertar cuadros en el espacio de la presentación.
* una interfaz "screen" para mostrar la presentación procesada y transformada en imágenes o audiovisuales.
* un sistema de plugins "compile". Cada plugin es un programa que recibe instrucciones a través de eventos, procesa el contenido (compila código en varios lenguajes, ej. latex 2e, svg, mathml, tts, vrml) y produce un cuadro (imágen o audiovisual).
* un sistema de plugins "render" para posicionar cuadros (y figuras) de contenido en el espacio (principal) de la presentación con propiedades de: coordenadas, posición relativa, empaquetado, etc.
* un sistema de plugins "FX" para crear efectos de transformación de cuadros (imágenes a audiovisuales).
* un sistema de plugins "events" para transmitir y procesar eventos entre los cuadros y el programa.
* un sistema común de abstracción de cuadros que provee a cada cuadro con habilidades para el sistema "events", y datos para el sistema "render".
* un sistema de plugins "ext" que reciben contenidos de eventos externos al programa y los incluyen en la presentación.
* un sistema "play" de reproducción de presentaciones con controles de velocidad (y aceleración).
* un sistema "net" de comunicación con otras instancias/servidores remotos para transmisión de eventos.
* un sistema "robot" para relacionar los datos/código/imágenes del programa y aprender a reconocer/clasificar/almacenar en el sistema "bd".
* un sistema "bd" para almacenar datos de búsqueda.
* un sistema de plugins "search" para búsqueda web, imágenes, búsqueda en fuentes de datos locales (archivos, textos), el sistema "net", el sistema "bd" y el sistema "ext".