# Despliegue en el Jetson

## Antes de empezar

!!! warning "Dos cosas que no son obvias en este equipo"
    * **El Jetson no tiene reloj con batería.** Después de un apagón arranca en 1970, y el detector se niega a arrancar si el reloj marca un año anterior a 2024. NTP está activo (`timedatectl set-ntp true`): en cuanto el reloj sincroniza, el detector arranca solo en su siguiente reintento. Comprueba siempre la hora con `date` **en el Jetson**. El panel de depuración de Node-RED muestra la hora del navegador, no la del equipo.
    * **El checkout de git que hay en el Jetson es una versión vieja del detector.** El contenedor que corre en producción se construye desde el **paquete offline**. **No ejecutes `docker compose build vision-event-detector`** desde ese checkout, porque dejarías un detector peor.

## Actualizar el detector (paquete offline)

El paquete superpone el código de `vision-event-detector` sobre la imagen ARM64 que ya está en el Jetson. No usa `apt`, `pip` ni internet. Tiene dos pasos separados a propósito:

1. **`build`** congela la imagen anterior, construye la nueva y corre las pruebas. **No toca el contenedor** que está en marcha.
2. **`deploy`** solo funciona con el detector detenido. Pone la imagen nueva, recrea el servicio y espera a que responda sano. Si algo falla, **vuelve sola a la imagen anterior**.

### 1. Crear y copiar el paquete (Windows, PowerShell)

```powershell
.\mentor-edge\infrastructure\nodered\offline-detector\New-OfflineDetectorBundle.ps1 -OutputArchive .\detector-offline-vX.tgz
```

```powershell
scp .\detector-offline-vX.tgz .\detector-offline-vX.tgz.sha256 "<USUARIO>@<IP-JETSON>:<CARPETA-STAGE>/"
```

### 2. Verificar y construir (Jetson)

```bash
cd <CARPETA-STAGE>
sha256sum -c detector-offline-vX.tgz.sha256
unpack="unpack-$(date -u +%Y%m%dT%H%M%SZ)"; mkdir -p "$unpack"
tar -xzf detector-offline-vX.tgz -C "$unpack"
"$unpack"/detector-offline-*/detector-image.sh build
```

Un build correcto termina en `BUILD_OK`. **Guarda el `STATE_FILE`** que aparece al final.

### 3. Copia de seguridad

```bash
stamp="$(date -u +%Y%m%dT%H%M%SZ)"; backup="<CARPETA-BACKUPS>/$stamp"; mkdir -p "$backup"
cp docker-compose.jetson-orin.yml .env "$backup/"
docker exec docker-postgres-1 pg_dump -U <USUARIO-BD> -d mentor_edge -Fc > "$backup/mentor_edge.dump"
test -s "$backup/mentor_edge.dump"
```

### 4. Desplegar

```bash
docker stop docker-vision-event-detector-1
<bundle>/detector-image.sh status "$STATE_FILE"
<bundle>/detector-image.sh deploy "$STATE_FILE"
```

El resultado bueno es `DEPLOY_OK` con `HEALTH=healthy`. Para volver atrás a mano:

```bash
<bundle>/detector-image.sh rollback "$STATE_FILE"
```

El script no borra imágenes, volúmenes, eventos ni el paquete. Todo queda disponible para revisar qué pasó.

## Recrear solo un contenedor

Para aplicar un cambio de `.env` (por ejemplo, umbrales de la línea 2) sin tocar lo demás:

```bash
docker compose -f docker-compose.jetson-orin.yml --profile cam2 \
  up -d --no-deps --no-build vision-event-detector-cam2
```

`--no-build` es importante: el servicio tiene un `build:` que apunta al checkout viejo.

## Actualizar Node-RED

Ver [Integración → Cómo se despliega un cambio en Node-RED](../sistema/integracion.md#como-se-despliega-un-cambio-en-node-red). En resumen: guarda una copia de `flows.json`, despliega en modo `nodes` y comprueba cuántos nodos cambiaron.
