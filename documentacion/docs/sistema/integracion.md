# Integración: Node-RED y Modbus

Node-RED es el **conector de integración**. Lee el contador del borde, lo deja en registros Modbus, arma los paquetes de cada máquina y los entrega a **Mentor Monitor** con confirmación de recepción. Cada dato sale identificado con el identificador único del nodo (`mentor_id`).

## Cadena del conteo

```mermaid
sequenceDiagram
    autonumber
    participant D as Detector
    participant G as Gateway / resiliencia
    participant N as Node-RED
    participant M as Modbus/TCP local
    participant S as Sender (cola local)
    participant R as Mentor Monitor
    D->>G: evento CORTE (panel confirmado)
    loop cada pocos segundos
        N->>G: GET contador CORTE
        G-->>N: {count, run_id, event_type}
        N->>N: valida la base del contador y convierte a UINT32
        N->>M: escribe registros (L1: 8-9 · L2: 18-19)
    end
    M-->>N: lectura del paquete de producción
    N->>S: guarda el registro (pendiente)
    S->>R: envía por MQTT
    R-->>S: ACK (registro actualizado)
    S->>S: marca entregado
```

* El flujo **no fija el contador** en un valor: valida la base viva que entrega el gateway. Así, un reinicio del gateway no rompe el acumulado.
* El **servidor Modbus/TCP es local**: lo levanta el mismo Node-RED dentro de su contenedor (puerto 10502) y funciona como buzón del conteo. Un PLC o SCADA de la planta podría leerlo, pero en el piloto no hay un PLC físico confirmado.

## Mapa de registros Modbus

Lectura con función 3, valores `long` de 32 bits en orden de bytes ABCD.

=== "Línea 1"

    | Registro | Variable | Contenido |
    |---|---|---|
    | 2-3 | `L1_T_DISPONIBLE` | tiempo disponible |
    | 4-5 | `L1_T_MICROPARADA` | tiempo en microparadas |
    | 6-7 | `L1_T_PARADA_NO_ASIGNADA` | tiempo en paradas sin justificar (incluye cámara caída) |
    | **8-9** | **`L1_CONTEO_1`** | **conteo de paneles** |
    | 101 | `L1_ALARMA_1` | cámara desconectada |
    | 107 | `L1_ALARMA_2` | línea sin movimiento |
    | 113 | `L1_ALARMA_3` | detector caído |

=== "Línea 2"

    | Registro | Variable | Contenido |
    |---|---|---|
    | 12-13 | `L2_T_DISPONIBLE` | tiempo disponible |
    | 14-15 | `L2_T_MICROPARADA` | tiempo en microparadas |
    | 16-17 | `L2_T_PARADA_NO_ASIGNADA` | tiempo en paradas sin justificar |
    | **18-19** | **`L2_CONTEO_1`** | **conteo de paneles** |
    | 201 | `L2_ALARMA_1` | cámara desconectada |
    | 207 | `L2_ALARMA_2` | sin movimiento durante 3 min o más |
    | 213 | `L2_ALARMA_3` | detector caído |

Los registros 10-11 están libres.

## Paquetes

| Paquete | Base | Contenido |
|---|---|---|
| Producción máquina 1 | 2 | 4 variables de la línea 1 (tiempos y conteo) |
| Producción máquina 2 | 12 | 4 variables de la línea 2 |
| Alarmas línea 1 | 100 | 3 alarmas |
| Alarmas línea 2 | 200 | 3 alarmas |

Las alarmas se guardan solo cuando cambian y se publican también en el *broker* MQTT local (`mentor/cam1/alarma`, `mentor/cam2/alarma`).

## Entrega con confirmación (Sender)

* El nodo **Sender** guarda primero cada registro en una **cola MySQL local** y después lo envía por MQTT.
* Solo marca un registro como entregado cuando Mentor Monitor responde con un ACK. Si se corta internet, los registros esperan en la cola y salen después **en orden y con su hora original**.
* `batchSize` está en **100**. Con el valor por defecto, 1, una cola acumulada en un fin de semana tardaba días en vaciarse. Con 100 se vacía en minutos.

## Cómo se despliega un cambio en Node-RED

1. Guarda una copia de `flows.json` (y de `flows_cred.json`) con fecha en el nombre.
2. Despliega con la API de administración y la cabecera `Node-RED-Deployment-Type: nodes`. Así solo se reinician los nodos que cambiaron, y el servidor Modbus y la conexión MQTT siguen funcionando.
3. Comprueba que el número de nodos que cambiaron es el que esperabas. Por ejemplo, al agregar la línea 2 no cambió ninguno de los 137 nodos existentes.
4. El contexto de los acumuladores se guarda en disco (`localfilesystem`), así que sobrevive a un reinicio.

Los nodos de la línea 2 y su generador están en `mentor-edge/infrastructure/nodered/linea2/`.
