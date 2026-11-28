# Mapa del sistema

Esta página sigue un panel desde que pasa frente a la cámara hasta que aparece en **Mentor Monitor**. Cada caja enlaza con la página que la explica en detalle.

## El recorrido del dato

```mermaid
flowchart TB
    subgraph planta["Planta (una cámara por máquina)"]
        C1["Cámara IP<br/>línea 1"]
        C2["Cámara IP<br/>línea 2"]
    end

    subgraph jetson["Jetson Orin Nano (nodo de borde)"]
        D1["Detector cam1<br/>:8001"]
        D2["Detector cam2<br/>:8011"]
        GW["edge-gateway<br/>contador CORTE"]
        RS["resiliencia<br/>cola + reintentos"]
        PG[("PostgreSQL<br/>linea_1 · linea_2")]
        NR["Node-RED"]
        MB[["Servidor Modbus/TCP<br/>local"]]
        Q[("Cola local<br/>del Sender")]
    end

    REC["Mentor Monitor"]

    C1 -- "RTSP / H.264" --> D1
    C2 -- "RTSP / H.264" --> D2
    D1 -- "evento CORTE" --> GW
    D2 -- "evento CORTE" --> RS
    D1 --> PG
    D2 --> PG
    GW -- "HTTP GET" --> NR
    RS -- "HTTP GET" --> NR
    NR -- "escribe registros" --> MB
    MB -- "paquete de producción" --> Q
    Q -- "MQTT + ACK" --> REC
```

1. **Cámara → detector.** Cada cámara transmite video por RTSP/H.264. Cada cámara tiene su propio contenedor `vision-event-detector`: la línea 1 responde en el puerto 8001 y la línea 2 en el 8011.
2. **Detector → evento CORTE.** El detector procesa uno de cada dos cuadros y combina las señales visuales. La máquina de estados confirma el ciclo *separador → panel → separador*, y al cerrarlo emite un evento `CORTE` (un panel). → [Algoritmo de conteo](algoritmo-de-conteo.md)
3. **Persistencia local.** Cada evento se guarda en PostgreSQL, en el esquema de su línea, y en una cola durable. Si se cae la red, no se pierde nada. → [Modelo de datos](modelo-de-datos.md)
4. **Contador consolidado.** El `edge-gateway` y el servicio de resiliencia llevan el contador acumulado de `CORTE` y lo exponen por HTTP/JSON.
5. **Node-RED → Modbus.** Un flujo de Node-RED lee ese contador, lo valida y lo escribe en un servidor Modbus/TCP local. El conteo de la línea 1 va en los registros 8-9 y el de la línea 2 en los 18-19. → [Integración](integracion.md)
6. **Modbus → Mentor Monitor.** Node-RED arma el paquete de producción de cada máquina con el conteo y los tiempos de disponibilidad y paradas. El nodo *Sender* lo guarda primero en una cola local y lo envía por MQTT. Cada registro se marca como entregado solo cuando Mentor Monitor confirma la recepción (ACK).

!!! info "Qué está validado"
    La precisión del conteo se validó en la parte que corre en el Jetson: detección y conteo, la mitad superior del diagrama. La entrega a Mentor Monitor funciona en producción, pero lo que Mentor Monitor hace después con el dato (OEE, tableros, tablet) queda fuera de este proyecto.

## Alarmas

Las alarmas van por un camino aparte. Node-RED consulta el `/health` de cada detector. Si la cámara deja de responder o el detector se cae, activa la alarma en Modbus (registros 101-113 para la línea 1 y 201-213 para la línea 2). También la publica en el *broker* MQTT local y, además, **acumula ese tiempo como parada no asignada**. Así, una cámara caída no se confunde con una línea que produce cero. → [Incidencias frecuentes](../operacion/incidencias.md)

## Puertos dentro del Jetson

| Servicio | Puerto | Qué expone |
|---|---|---|
| `vision-event-detector` (línea 1) | 8001 | `/health`, `/status`: estado de la cámara, de la máquina de estados y de las señales |
| `vision-event-detector-cam2` (línea 2) | 8011 | lo mismo para la segunda cámara (`HEALTH_PORT`) |
| `resiliencia` | 8002 | `/vision/counter`: contador por línea |
| `edge-gateway` | 8005 | `/edge/vision/count`: contador `CORTE` consolidado |
| Node-RED | 1880 | editor y flujos de integración |
| Servidor Modbus/TCP | 10502 | solo dentro del contenedor de Node-RED |
| PostgreSQL | 5432 | base `mentor_edge`, un esquema por línea |

## Vista general

<figure markdown>
![Flujo general de la infraestructura tecnológica](../img/flujo-general.png)
<figcaption>Flujo general: de la cámara a Mentor Monitor.</figcaption>
</figure>
