# Agregar una segunda cámara en el mismo Jetson (Orin Nano 8GB)

> **Resumen:** el detector ya está parametrizado. En el día a día, agregar o
> cambiar la cámara 2 es **editar una línea (la IP) en `.env` y levantar un
> perfil**. El registro de la línea en la BD es un paso **de una sola vez**.

Medido en el fierro real (Orin Nano 8GB Super): con 2 detectores corriendo el
equipo usa ~2,7 de 6 núcleos, RAM ~730 MiB entre ambos y el GPU queda idle
(el detector textil es visión clásica, no usa GPU). **2 cámaras entran holgado.**

---

## Lo que ya quedó preparado (rama `feat/segunda-camara-nano`)

1. **`main.py`** ahora lee `HEALTH_PORT` del entorno (antes estaba fijo en 8001).
   Esto permite que un 2º detector no choque con el 1º en el mismo Jetson.
2. **`docker-compose.jetson-orin.yml`** trae el servicio
   `vision-event-detector-cam2` bajo el perfil `cam2` (no arranca por defecto:
   los despliegues de 1 cámara siguen exactamente igual).
3. **`.env.cam2.example`** documenta la única perilla real: `CAM2_URL`.

---

## Alta de la cámara 2 (una sola vez)

### Paso A — poner la IP (la perilla)

En el Jetson, en el directorio del compose
(`.../mentor-edge/infrastructure/docker/`), edita el archivo `.env` y agrega:

```bash
CAM2_URL=rtsp://usuario:clave@<IP-DE-LA-CAMARA-2>:554/Streaming/Channels/101
```

(Ver `.env.cam2.example` para las otras variables opcionales.)

### Paso B — registrar la línea 2 en la BD (una vez)

El esquema `linea_2` ya existe en Postgres, pero `linea_2.line_config` está
vacío. Registra el dispositivo para que el conteo/OEE quede segregado.
La forma soportada es la vista **ProvisionLine** de la UI local (`ui-local`),
o directo por SQL:

```sql
-- Deja 'camera' en NULL a proposito: asi la IP la manda el .env (CAM2_URL),
-- y "cambiar la IP" sigue siendo editar UNA linea del .env, no la BD.
INSERT INTO linea_2.line_config (device_id, mode, oee)
VALUES (
  'jetson-dev-01-cam2',           -- debe coincidir con CAM2_DEVICE_ID del .env
  'textil',
  '{"line_name":"Linea 2","micro_stop_max_s":120,"stop_max_s":86400,"snapshot_interval_s":1800,"vel_unit":"uh","vel_nominal_us":0.008333333}'
)
ON CONFLICT (device_id) DO NOTHING;
```

### Paso C — levantar el 2º detector

```bash
docker compose --profile cam2 up -d --build vision-event-detector-cam2
```

Verifica:

```bash
docker ps --filter name=cam2
curl -s http://localhost:8011/health    # {"...","camera":true}
```

### Paso D — calibrar el separador de la cámara 2

Ajusta el ROI en la vista de esa cámara y dispara la autocalibración de la
línea 2 (mismo procedimiento que la línea 1).

---

## Cambiar la IP más adelante (el caso frecuente)

Esto **sí** es solo la IP:

```bash
# 1) editar la linea CAM2_URL en .env
# 2) recrear el contenedor de la camara 2
docker compose --profile cam2 up -d vision-event-detector-cam2
```

---

## Notas / límites conocidos

- **Cámara distinta = detector distinto.** Un detector procesa una sola cámara;
  no hay loop interno de cámaras (es intencional: cada stream pesa).
- **Puertos health:** cámara 1 → 8001, cámara 2 → 8011 (`CAM2_HEALTH_PORT`).
- **Gateway `DETECTOR_URL`** apunta al detector 1 (`:8001`). El conteo funciona
  igual porque el detector *empuja* eventos al gateway/resiliencia por
  `linea_id`; si en el futuro el gateway necesita *sondear* al detector 2, hay
  que exponerle también `:8011`.
- **Tope del Nano:** 2 cámaras holgado, una 3ª sería el límite (~4/6 núcleos).
  Si algún día aprieta la CPU, `FRAME_BACKEND=gstreamer` mueve el decode a
  NVDEC (hardware) y libera CPU.
- **Máquinas separadas:** si en vez de 2 cámaras en un Jetson vas a un 2º
  Jetson, no tocas nada de esto — cada caja trae su propio 8001 y su stack.
