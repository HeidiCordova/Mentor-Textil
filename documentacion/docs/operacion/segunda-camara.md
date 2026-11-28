# Agregar una segunda cámara

Un Jetson Orin Nano de 8 GB aguanta **dos cámaras con margen**. Con dos detectores corriendo se midieron unos 2,7 de 6 núcleos y la GPU sin uso: el detector es visión clásica y trabaja en la CPU. Una tercera cámara sería el límite.

**Cada cámara tiene su propio detector.** Un detector procesa una sola cámara, porque cada transmisión pesa.

## Lo que ya está preparado

* `main.py` lee el puerto de salud de `HEALTH_PORT` (antes estaba fijo en 8001). Así el segundo detector no choca con el primero.
* `docker-compose.jetson-orin.yml` trae el servicio `vision-event-detector-cam2` bajo el **perfil `cam2`**. No arranca por defecto, así que los equipos de una sola cámara siguen igual.
* `.env.cam2.example` documenta las variables. La principal es `CAM2_URL`.

## Alta (una sola vez)

### A. La URL de la cámara

En el `.env` que está junto al compose:

```bash
CAM2_URL=rtsp://<USUARIO>:<CLAVE>@<IP-CAMARA-2>:554/<RUTA-DEL-STREAM>
CAM2_HEALTH_PORT=8011
```

!!! tip "Backend de video"
    Si la transmisión se corta mucho, prueba `FRAME_BACKEND=opencv` y transporte TCP. La línea 2 funciona con OpenCV. `FRAME_BACKEND=gstreamer` pasa la decodificación al hardware (NVDEC) y libera CPU.

### B. Registrar la línea en la configuración

El servicio de configuración lee **`config.line_config`**, con una fila por `linea_id`:

```sql
INSERT INTO config.line_config (device_id, linea_id, mode, oee)
VALUES (
  '<DEVICE-ID-CAM2>',   -- igual que CAM2_DEVICE_ID del .env
  2,
  'textil',
  '{"line_name":"Linea 2","micro_stop_max_s":120,"stop_max_s":86400,"snapshot_interval_s":1800,"vel_unit":"uh","vel_nominal_us":0.008333333}'
);
```

`camera` se deja en `NULL` a propósito: la URL la pone el `.env`, así que cambiar la IP sigue siendo editar una sola línea.

!!! warning "La guía original decía otra tabla"
    `docs/AGREGAR_SEGUNDA_CAMARA.md` del repositorio indica `linea_2.line_config`, pero el `edge-config-service` lee `config.line_config` (`internal/adapters/postgres_repo.go`). La ROI de la línea 2 que está en producción se calibró en `config.line_config`.

### C. Levantar el segundo detector

```bash
docker compose -f docker-compose.jetson-orin.yml --profile cam2 \
  up -d --no-deps --no-build vision-event-detector-cam2
docker ps --filter name=cam2
curl -s http://localhost:8011/health     # "camera": true
```

### D. Calibrar

Ajusta la ROI y el modo de detección para el producto de esa máquina. Ver [Calibrar una cámara](calibrar-camara.md).

### E. Integración

Agrega en Node-RED la cadena de la línea nueva: registros, paquete de producción, alarmas y Sender. Los nodos de la línea 2 sirven de plantilla (`mentor-edge/infrastructure/nodered/linea2/`). Mentor Monitor también tiene que tener dado de alta el paquete nuevo; si no, los datos llegan pero no se muestran.

## Cambiar la IP más adelante

```bash
# 1) editar CAM2_URL en .env
# 2) recrear solo ese contenedor
docker compose -f docker-compose.jetson-orin.yml --profile cam2 \
  up -d --no-deps --no-build vision-event-detector-cam2
```

## Puertos

| Cámara | Puerto de salud |
|---|---|
| 1 | 8001 |
| 2 | 8011 (`CAM2_HEALTH_PORT`) |
