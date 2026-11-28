# Modelo de datos

El almacenamiento local está en **PostgreSQL** (base `mentor_edge`) dentro del Jetson. Hay **un esquema por línea** (`linea_1`, `linea_2`), así los conteos de cada máquina quedan separados (RF-05). La configuración de todas las líneas vive en un esquema compartido, `config`.

<figure markdown>
![Modelo lógico relacional](../img/modelo-datos.png)
<figcaption>Modelo lógico del almacenamiento local.</figcaption>
</figure>

## Tablas principales

| Tabla | Para qué sirve | Campos clave |
|---|---|---|
| `config.line_config` | Configuración de cada línea. Es la que lee el `edge-config-service`. | `linea_id` (único), `device_id`, `roi`, `roi_presencia`, `thresholds`, `fsm`, `camera`, `oee`, `config_version` (sube sola en cada cambio) |
| `detector_calibration` | Referencia de color aprendida del separador y su trazabilidad | `histogram_data`, número de muestras, calidad, caducidad, vigente o no |
| `vision_detections` | Una fila por panel confirmado | confianza y el valor de las cuatro señales (borde, color, flujo, beige) |
| `events_buffer` | Cola de eventos con estado de sincronización | estado, reintentos, marca de tiempo |

!!! warning "La configuración está en `config.line_config`"
    El `edge-config-service` lee y escribe **`config.line_config`**, una fila por `linea_id`. La tabla `linea_N.line_config` de cada esquema **no es la que se usa**. Para cambiar la ROI o el modo de una línea, edita la fila de `config.line_config`. Cada `UPDATE` sube `config_version` y el detector toma el cambio.

!!! note "Valores que el servicio de configuración descarta"
    El servicio de configuración (Go) usa estructuras tipadas y descarta algunos campos del JSON: `fsm.beige_high`, `fsm.beige_low`, `thresholds.separator_mode` y `thresholds.mesh_edge_ref`. Por eso el modo de detección y sus umbrales se fijan con **variables de entorno** del contenedor: `SEPARATOR_MODE`, `SEPARATOR_HIGH`, `SEPARATOR_LOW` y `MESH_EDGE_REF`. Ver [Calibrar una cámara](../operacion/calibrar-camara.md).

## Calibraciones registradas (línea 1)

| Calibración | Muestras | Calidad | Estado |
|---|---|---|---|
| 1 | 30 | 0,986 | Reemplazada |
| 2 | 30 | 0,999 | Reemplazada |
| 3 | 30 | 0,998 | Reemplazada |
| 4 | 30 | 0,993 | Vigente |

Todas superan el mínimo de 0,90. Como quedan guardadas con sus metadatos, el historial de calibración se puede reconstruir (RNF-06).

## Otras bases del Jetson

Node-RED usa MySQL local para la **cola del Sender** (registros pendientes de confirmar) y para el registro de producción. Esa cola es la que permite que, después de un corte de internet, todo llegue en orden y con la hora original. → [Integración](integracion.md)
