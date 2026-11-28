# Incidencias frecuentes

Casos que ya ocurrieron en planta: cómo reconocerlos y qué hacer. Si el caso no está aquí, empieza por [Cómo mirar el estado rápido](index.md#como-mirar-el-estado-rapido).

## Cámara desconectada

**Síntoma:** `/health` responde `"camera": false`, se activa la alarma de cámara (registro 101 en la línea 1, 201 en la línea 2) y el conteo no avanza.

**Qué hace el sistema solo:** el detector intenta reconectarse sin afectar a los demás servicios. Node-RED **acumula ese tiempo como parada no asignada** (registros 6-7 y 16-17), así que una cámara caída no se confunde con producción cero.

**Qué hacer:**

1. Comprueba si la cámara responde en la red, con `ping` o mirando la tabla ARP del Jetson. Si el Jetson está bien y **la cámara no aparece en la red**, el problema es físico, en planta: alimentación, cable o WiFi.
2. Si la cámara aparece en la red pero el detector no recibe video, revisa la URL RTSP del `.env` y recrea solo ese contenedor.

!!! tip "Recomendación"
    Las desconexiones fueron la principal causa de paneles no registrados. Conecta las cámaras **por cable**, no por WiFi.

## Cámara conectada pero imagen inútil

**Síntoma:** `"camera": true`, pero no hay conteos con la línea produciendo, o aparece una parada falsa de horas.

| Causa | Cómo se ve | Arreglo |
|---|---|---|
| **Modo privacidad** de la cámara | Imagen negra | Apágalo desde la aplicación de la cámara. Después revisa el encuadre: puede quedar distinto. |
| **Cámara movida** | El encuadre cambió y la ROI mira otra cosa | Vuelve a dejar la cámara en su sitio, o graba y recalibra la ROI ([Calibrar](calibrar-camara.md)) |
| **Modo nocturno** | Colores cambiados, por ejemplo el azul se ve morado | Fija la imagen en color o valida los umbrales también de noche |
| **Objeto claro dentro de la ROI** | La máquina de estados se queda horas en `beige_in` | Achica o mueve la ROI |

## Jetson sin internet

**Síntoma:** en Mentor Monitor la última hora de la planta se queda fija; en el Jetson todo funciona.

**Qué pasa:** el detector sigue contando y Node-RED sigue escribiendo. El Sender guarda todo en su **cola local** y, cuando vuelve la conexión, lo sube **en orden y con la hora original**. No se pierde nada. Ya pasó con un corte de 2,5 días por falla del enlace LTE del router.

**Qué hacer:** cuando vuelva la conexión, comprueba que la cola se vacía. Con `batchSize` 100 tarda minutos. Si avanza de a un registro, revisa ese parámetro del Sender ([Integración](../sistema/integracion.md#entrega-con-confirmacion-sender)).

## El detector no arranca después de un apagón

**Síntoma:** el contenedor del detector se reinicia una y otra vez; en Node-RED aparecen errores `ECONNREFUSED ...:8001` o "mensaje sin fsm_state".

**Causa:** el reloj del Jetson arrancó en 1970 (no tiene batería de reloj) y el detector no arranca con una fecha anterior a 2024.

**Qué hacer:** comprueba `timedatectl`. Con NTP activo, el equipo se arregla solo cuando sincroniza la hora. Si no hay internet, el reloj no sincroniza; en ese caso hay que ponerlo en hora a mano (desactivando NTP antes).

## El gateway se reinicia

**Síntoma:** el contenedor `edge-gateway` aparece reiniciado una vez al día, más o menos.

**Causa:** supera su límite de memoria (128 MiB) y Docker lo reinicia.

**Impacto:** ninguno en el conteo. El contador se reconstruye y Node-RED valida la base viva en lugar de fijarla.

## Los datos llegan a Mentor Monitor pero no se ven

**Síntoma:** el Sender recibe el ACK, pero Mentor Monitor no muestra la máquina.

**Causa:** el paquete de esa máquina no está dado de alta, o no está cargado, en Mentor Monitor. Eso se arregla en Mentor Monitor, no en el Jetson.
