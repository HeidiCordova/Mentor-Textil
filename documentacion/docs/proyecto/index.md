# Acerca del proyecto

**Mentor Textil** registra automáticamente el paso de los paneles tejidos detectando el separador de malla (dralón) que va entre panel y panel. Funciona con una cámara IP por máquina y un NVIDIA Jetson Orin Nano junto a la línea.

## El problema

En la planta, los operarios cuentan los paneles al cortarlos y los anotan en papel. Con un flujo continuo y turnos largos, ese conteo acumula errores. Además, los datos se consolidan recién al cierre del turno, cuando ya es tarde para reaccionar ante una parada o una caída de ritmo, y no queda un histórico confiable de cada máquina.

Cada máquina produce paneles separados por una franja de malla beige. Los paneles avanzan **despacio**: en producción pasa uno cada 17 min (mediana). Ese ritmo lento es justamente el que complica el conteo automático con los métodos habituales.

## Qué hace el sistema

* Mira la línea con una **cámara fija por máquina**, sin tocar el proceso.
* Detecta el separador combinando **señales de visión clásica** (color HSV, bordes, flujo óptico y textura) y confirma cada panel con una **máquina de estados con filtro anti-rebote**. No usa modelos entrenados.
* **Se calibra solo:** aprende la referencia de color de la tela real, sin intervención del operario.
* Funciona en **tiempo real en el Jetson**: el flujo óptico va al acelerador de hardware OFA y se procesa uno de cada dos cuadros.
* **Guarda cada conteo en el equipo**, en PostgreSQL con un esquema por línea y en un registro Modbus. Después **lo entrega** a **Mentor Monitor** mediante Node-RED, con confirmación de recepción y un identificador único por nodo.

## Objetivo de precisión

El objetivo era registrar los paneles con una **precisión de al menos 80 %** frente al conteo de referencia de la planta. En operación se alcanzó **100 %**: 762 de 762 paneles en 45 días con producción. Ver [Validación en planta](resultados.md).

## Alcance

* Planta textil mediana de Arequipa, Perú. **Dos líneas** en operación sobre el mismo Jetson; la precisión se validó en la línea 1.
* La validación mide dos cosas: la **calidad del software** (pruebas, recursos, latencia) y la **precisión del conteo** frente al registro de la planta.
* **Fuera del alcance por ahora:** el uso posterior del dato en Mentor Monitor, el cálculo de OEE, la gestión de alarmas, la supervisión en la nube, otras familias de productos y la integración con el ERP.

## Cómo se construyó

<figure markdown>
![Fases del desarrollo](../img/fases.png)
<figcaption>Análisis del proceso → caracterización visual del separador → diseño del algoritmo → implementación y optimización → integración y despliegue → evaluación en operación real.</figcaption>
</figure>

1. **Análisis del proceso:** observación de la línea y entrevistas con el jefe de producción y un operario.
2. **Caracterización del separador:** grabaciones con distinta luz y distintos lotes. El color solo no alcanzaba, porque la malla deja ver el panel a través de los huecos. De ahí salió la fusión de señales.
3. **Diseño del algoritmo:** fusión de señales y máquina de estados. → [Algoritmo de conteo](../sistema/algoritmo-de-conteo.md)
4. **Implementación y optimización** en el Jetson: Python con OpenCV y VPI/OFA, contenedores Docker y arquitectura hexagonal con pruebas automatizadas.
5. **Integración y despliegue:** PostgreSQL, Modbus y Node-RED, con Docker Compose y reinicio automático.
6. **Evaluación en operación real:** comparación día por día con el registro de la planta.

## Tecnologías

| Tecnología | Uso |
|---|---|
| Python, OpenCV, NumPy | Núcleo de visión: detección y conteo |
| NVIDIA VPI / OFA | Flujo óptico acelerado por hardware |
| Go | Servicios del borde: gateway, configuración y resiliencia |
| PostgreSQL | Detecciones, configuración y calibraciones |
| Docker y Docker Compose | Despliegue reproducible con reinicio automático |
| Node-RED | Integración: lectura del contador, Modbus y entrega con confirmación |
| Modbus/TCP | Registro local que funciona como buzón del conteo |
| Mosquitto (MQTT) | Alarmas locales y envío a Mentor Monitor |
| GStreamer / RTSP / H.264 | Recepción del video de las cámaras IP |
