# Hardware de planta

## Por máquina

| Equipo | Para qué |
|---|---|
| Cámara IP fija (RTSP/H.264) | Mira la franja por donde pasan el separador y el panel. Una por máquina. |

## Por planta

| Equipo | Para qué |
|---|---|
| **NVIDIA Jetson Orin Nano 8 GB** (6 núcleos, 7,6 GB de RAM utilizables) | Nodo de borde: corre todos los contenedores |
| Router con enlace LTE | Salida a internet para entregar los datos a Mentor Monitor |
| Red local | Une las cámaras y el Jetson |

## Capacidad medida

| Escenario | CPU | RAM | GPU |
|---|---|---|---|
| Sistema completo, 1 cámara | ≈ 15,5 % del equipo | ≈ 606 MiB (8 %) | — |
| 2 cámaras (2 detectores) | ≈ 2,7 de 6 núcleos (≈ 45 %) | ≈ 730 MiB entre los dos detectores | ≈ 0 % |

* El detector es visión clásica y usa la **CPU**. El flujo óptico va al acelerador **OFA**, que no ocupa CPU. La GPU queda libre.
* **2 cámaras caben con margen; una 3ª sería el límite** (≈ 4 de 6 núcleos).
* Si la CPU llega a apretar, `FRAME_BACKEND=gstreamer` pasa la decodificación de video al hardware (NVDEC).
* Una cámara aguanta dos transmisiones RTSP a la vez. Eso sirve para grabar mientras el detector cuenta.

## Recomendaciones de instalación

* **Cámaras por cable de red**, no por WiFi. Las desconexiones fueron la principal causa de paneles no registrados.
* **Desactiva el modo privacidad y el modo nocturno automático** de la cámara, o valida el conteo también con esa imagen.
* **Fija la cámara** para que no se mueva. Un encuadre distinto obliga a recalibrar la ROI.
* **UPS o una alimentación estable** para el Jetson. Los contenedores vuelven solos después de un corte, pero el reloj arranca en 1970 hasta que sincroniza la hora.
* Deja la ROI lejos de lámparas y placas metálicas claras.
