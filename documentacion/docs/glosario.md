# Glosario

Términos usados en esta documentación.

**ACK (acuse de recibo)**
:   Mensaje de confirmación que envía el receptor para indicar que un dato llegó correctamente.

**Adaptador**
:   En la arquitectura hexagonal, componente que conecta la lógica del sistema con una tecnología concreta, como una cámara, una base de datos o la red.

**Anti-rebote (debouncing)**
:   Mecanismo que exige que una condición se mantenga un tiempo mínimo antes de aceptarla, para evitar registros falsos por parpadeos o ruido.

**API (interfaz de programación de aplicaciones)**
:   Conjunto de reglas que permite a un programa solicitar datos o servicios a otro.

**Arquitectura hexagonal**
:   Estilo de diseño de *software* que aísla la lógica principal (dominio) de la tecnología externa mediante puertos y adaptadores.

**Autocalibración**
:   Proceso por el cual el sistema aprende por sí mismo una referencia (en este caso, de color) a partir de muestras reales, sin intervención manual.

**Broker**
:   Servidor intermediario que recibe los mensajes de un emisor y los distribuye a los receptores suscritos, como en MQTT.

**Canny (detector de bordes)**
:   Algoritmo de visión por computador que identifica los bordes de una imagen, es decir, los cambios bruscos de intensidad.

**Cobertura de pruebas**
:   Porcentaje del código de un programa que se ejecuta durante sus pruebas automatizadas.

**Complejidad ciclomática**
:   Medida del número de caminos de ejecución independientes de una función; valores bajos indican código más simple de mantener.

**Contenedor (Docker)**
:   Unidad de *software* que empaqueta una aplicación con todas sus dependencias, para ejecutarla de forma aislada y reproducible.

**Cuadro (frame)**
:   Cada una de las imágenes individuales que forman un video.

**Cuadros por segundo (FPS)**
:   Número de imágenes que se capturan o procesan en un segundo.

**Densidad de bordes**
:   Proporción de píxeles de una imagen que corresponden a bordes; se usa para medir qué tan texturizada es una superficie.

**Dominio**
:   En la arquitectura hexagonal, capa que contiene la lógica principal del sistema, independiente de la tecnología.

**Edge computing (cómputo en el borde)**
:   Procesamiento de datos en un equipo ubicado junto a la fuente que los genera, en lugar de enviarlos a la nube.

**Flujo óptico**
:   Técnica que estima el movimiento de los objetos entre dos cuadros consecutivos de un video.

**Frame skipping**
:   Técnica que procesa solo una parte de los cuadros de un video (por ejemplo, uno de cada dos) para reducir el costo de cómputo.

**Gateway**
:   Servicio que actúa como punto de acceso único a otros servicios y expone sus datos a los consumidores externos.

**Histograma**
:   Representación de la cantidad de píxeles que tiene cada valor de color o intensidad en una imagen.

**HSV**
:   Espacio de color que describe un color por su tono (H), saturación (S) y brillo (V); es menos sensible a los cambios de iluminación que el modelo RGB.

**Jetson Orin Nano**
:   Computadora compacta de NVIDIA, de bajo consumo, diseñada para ejecutar visión artificial en el borde.

**Latencia**
:   Tiempo que transcurre entre que ocurre un evento y el sistema lo registra.

**Máquina de estados finitos (FSM)**
:   Modelo que en todo momento se encuentra en uno de un número limitado de estados y cambia entre ellos según reglas; aporta memoria a la lógica de conteo.

**Mediana**
:   Valor central de un conjunto de datos ordenados; es menos sensible a valores extremos que el promedio.

**Microservicio**
:   Servicio pequeño e independiente, con una sola responsabilidad, que se comunica con otros mediante interfaces definidas.

**Modbus**
:   Protocolo de comunicación industrial que intercambia datos mediante registros numerados; se usa para comunicarse con equipos de planta.

**MQTT**
:   Protocolo de mensajería ligero, basado en publicación y suscripción, muy usado en dispositivos IoT.

**Node-RED**
:   Herramienta de programación visual por flujos, que conecta servicios y dispositivos mediante nodos.

**Panel**
:   Pieza de tela tejida que avanza por la línea de producción y cuyo paso registra el sistema.

**Percentil 95**
:   Valor por debajo del cual se encuentra el 95 % de las mediciones.

**PostgreSQL**
:   Sistema gestor de bases de datos relacional, de código abierto.

**Precisión de conteo**
:   En este trabajo, grado de coincidencia entre el conteo del sistema y el conteo de referencia, expresado en porcentaje.

**Puerto**
:   En la arquitectura hexagonal, interfaz que define cómo la lógica del sistema se comunica con el exterior, sin depender de una tecnología concreta.

**Región de interés (ROI)**
:   Zona de la imagen sobre la que se concentra el procesamiento, descartando el resto.

**RTSP / H.264**
:   Protocolo de transmisión de video en red (RTSP) y estándar de compresión de video (H.264), usados por las cámaras IP.

**Separador (dralón)**
:   Franja de malla tejida de color beige que se intercala entre panel y panel; su detección permite contar los paneles.

**Textura**
:   Patrón repetitivo de la superficie de un material, como los huecos de una malla, que se aprecia en la imagen como bordes finos.

**VPI / OFA**
:   Biblioteca de visión de NVIDIA (VPI) y acelerador de *hardware* del Jetson dedicado al cálculo del flujo óptico (OFA), que libera a la CPU de esa tarea.
