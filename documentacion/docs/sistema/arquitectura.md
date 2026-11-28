# Arquitectura

El sistema se organiza en **microservicios en contenedores Docker** que corren en el Jetson. El núcleo es el detector de visión, que sigue una **arquitectura hexagonal** (puertos y adaptadores).

## Microservicios del borde

| Servicio | Lenguaje | Responsabilidad |
|---|---|---|
| `vision-event-detector` | Python (OpenCV, NumPy, VPI) | Recibe el video, combina las señales, ejecuta la máquina de estados y emite los eventos `CORTE`. Hay un contenedor por cámara. |
| `edge-config-service` | Go | Le da al detector la configuración de su línea: ROI, umbrales y parámetros de la máquina de estados. |
| `edge-gateway` | Go | Expone el contador consolidado por una API HTTP/JSON. |
| `resiliencia` | Go | Guarda y reintenta los eventos para que no se pierdan ante cortes. También expone el contador por línea. |
| PostgreSQL | — | Persistencia local de detecciones, configuración y calibraciones. |
| Node-RED | JavaScript | Integración: lee el contador, escribe los registros Modbus, arma los paquetes y los entrega con confirmación. |
| Mosquitto | — | *Broker* MQTT local para alarmas y orquestación. |

Todos se levantan con Docker Compose (`mentor-edge/infrastructure/docker/docker-compose.jetson-orin.yml`) y tienen `restart: unless-stopped`. Después de un corte de energía vuelven solos.

<figure markdown>
![Pila de software](../img/pila-software.png){ width="420" }
<figcaption>Pila de software del sistema de visión en el borde.</figcaption>
</figure>

## Arquitectura hexagonal del detector

La lógica de conteo (el **dominio**) no conoce la cámara, la base de datos ni la red. Se comunica con ellas por **puertos** (interfaces), y cada tecnología concreta es un **adaptador** intercambiable. Por eso la segunda línea entró sin tocar el código: solo cambió la configuración.

```mermaid
flowchart TB
    CAM["Cámara IP"]

    subgraph det["vision-event-detector (Python)"]
        direction TB
        APP["Aplicación<br/>detector_service"]
        subgraph dom["Dominio (lógica pura)"]
            FUS["Fusión de señales"]
            FSM["Máquina de estados"]
            CAL["Calibración"]
        end
        subgraph ports["Puertos"]
            P["frame_input · image_processor<br/>config_port · event_output"]
        end
        subgraph adp["Adaptadores"]
            A["RTSP / GStreamer · OpenCV · VPI/OFA<br/>cliente HTTP · PostgreSQL"]
        end
        APP -- orquesta --> dom
        APP -- usa --> ports
        adp -. implementa .-> ports
    end

    subgraph go["Servicios del borde (Go)"]
        GW["edge-gateway<br/>API HTTP/JSON"]
        CFG["edge-config-service"]
        RES["resiliencia"]
    end

    PG[("PostgreSQL<br/>mentor_edge")]
    NR["Node-RED<br/>integración"]
    MM["Mentor Monitor"]

    CAM -- "1: cuadros RTSP/H.264" --> det
    det -- "2: conteo + configuración" --> go
    det -- "3: persiste" --> PG
    NR -- "4: consulta el conteo" --> GW
    NR -- "5: entrega (MQTT + ACK)" --> MM
```

### Dónde está cada cosa

Ruta base: `mentor-edge/services/vision-event-detector/app/`

=== "Dominio"

    | Módulo | Qué hace |
    |---|---|
    | `domain/signals/signal_extractors.py` | Señales de bordes, histograma, flujo óptico, beige y textura de malla |
    | `domain/fusion/fusion_engine.py` | Combina las señales con pesos y la compuerta de movimiento |
    | `domain/fsm/textile_separator_fsm.py` | Máquina de estados `IDLE → BEIGE_IN → EN_PRENDA → COOLDOWN` (la que está en uso) |
    | `domain/calibration/` | Autocalibración de la referencia de color y su huella de configuración |
    | `domain/roi/roi_manager.py` | Recorte de la región de interés |
    | `domain/stop_tracker/`, `domain/presence/` | Clasificación de paradas por ausencia de movimiento (soporte operativo) |
    | `domain/progress/` | Avance estimado del panel por tiempo activo |
    | `domain/watchdog/` | Vigilancia de la cámara y del procesamiento |

=== "Puertos"

    | Puerto | Contrato |
    |---|---|
    | `ports/frame_input.py` | Entrega cuadros de video |
    | `ports/image_processor.py` | Operaciones de imagen |
    | `ports/config_port.py` | Lee la configuración de la línea |
    | `ports/event_output.py` | Publica los eventos de conteo |
    | `ports/calibration_repository.py` | Guarda y recarga la calibración |

=== "Adaptadores"

    | Adaptador | Tecnología |
    |---|---|
    | `adapters/opencv_adapter.py`, `adapters/gstreamer_adapter.py` | Captura RTSP (OpenCV o GStreamer, según `FRAME_BACKEND`) |
    | `adapters/cv_image_processor.py` | OpenCV |
    | `adapters/config_client.py` | Cliente HTTP del `edge-config-service` |
    | `adapters/durable_event_output.py`, `adapters/sqlite_event_spool.py` | Salida durable de eventos con cola en disco |
    | `adapters/http_event_adapter.py`, `adapters/gateway_stop_client.py` | Envío al gateway y a resiliencia |
    | `adapters/postgres_calibration_repository.py` | PostgreSQL |

=== "Aplicación"

    `application/detector_service.py` orquesta el ciclo por cuadro: captura → ROI → señales → fusión → máquina de estados → evento. `main.py` arma las piezas y lee las variables de entorno (`HEALTH_PORT`, `FRAME_BACKEND`, `SEPARATOR_MODE`, `SEPARATOR_HIGH`, `SEPARATOR_LOW`, `MESH_EDGE_REF`).

!!! warning "Excepción conocida"
    La señal de flujo óptico usa directamente la biblioteca VPI de NVIDIA desde el dominio. Tiene un respaldo por CPU cuando VPI no está disponible. Es la única dependencia tecnológica dentro del dominio y por eso el RNF-08 se cumple solo en parte.

!!! note "Código sin uso"
    `domain/fsm/event_fsm.py` y `domain/fsm/textile_event_fsm.py` son máquinas de estados de versiones anteriores. No se usan y se excluyen de la cobertura del dominio.

## Flujo por cuadro

```mermaid
flowchart TB
    A(["Cámara: captura el cuadro (RTSP / H.264)"]) --> B["Recibe el cuadro<br/>(adaptador → frame_input)"]
    B --> C["Recorta la región de interés (ROI)"]
    C --> D["Extrae señales<br/>color HSV · bordes · flujo VPI/OFA · textura"]
    D --> E["Fusiona señales → puntaje"]
    E --> F["Máquina de estados<br/>IDLE → BEIGE_IN → EN_PRENDA → COOLDOWN"]
    F --> G{"¿Ciclo separador → panel →<br/>separador completo y válido?"}
    G -- no --> H(["Espera el siguiente cuadro"])
    G -- sí --> I["Genera evento CORTE (+1)"]
    I --> J["Servicios del borde: persiste en PostgreSQL<br/>y expone el contador (HTTP/JSON)"]
    J --> K["Node-RED: consulta el contador<br/>y lo escribe en Modbus"]
    K --> L["Node-RED: entrega el paquete<br/>(MQTT + ACK, identificador del nodo)"]
    L --> M(["Mentor Monitor recibe el conteo"])
```
