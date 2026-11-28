# Manual de operación

Guías para quien mantiene el sistema en planta. Empieza por la fila que describe lo que está pasando.

| Situación | Ir a |
|---|---|
| Hay que actualizar el detector o un flujo de Node-RED | [Despliegue en el Jetson](despliegue.md) |
| Se agrega una máquina o una cámara nueva | [Agregar una segunda cámara](segunda-camara.md) |
| Cambió el producto, se movió la cámara o el conteo no cuadra | [Calibrar una cámara](calibrar-camara.md) |
| Alarma de cámara, conteo en cero, Jetson sin internet, datos atrasados | [Incidencias frecuentes](incidencias.md) |

## Reglas de oro

!!! danger "Antes de tocar nada"
    1. **Guarda una copia** de lo que vas a cambiar: `.env`, compose, `flows.json` o un volcado de `config.line_config`. Ponle la fecha en el nombre.
    2. **No reconstruyas el detector desde el checkout del Jetson.** Ese checkout es una versión vieja. El detector se despliega desde el paquete offline (ver [Despliegue](despliegue.md)).
    3. **No toques una línea para arreglar la otra.** Recrea solo el contenedor que corresponde, con `--no-deps`.
    4. **Valida contra la realidad.** Después de cualquier cambio de calibración, compara el conteo con un conteo visual de al menos unas horas antes de darlo por bueno.

## Cómo mirar el estado rápido

```bash
# contenedores vivos
docker ps --format 'table {{.Names}}\t{{.Status}}'

# salud de cada detector (camera:true = recibe video)
curl -s http://localhost:8001/health   # línea 1
curl -s http://localhost:8011/health   # línea 2

# contador consolidado
curl -s http://localhost:8005/edge/vision/count

# reloj del equipo (debe estar en hora; ver Incidencias)
timedatectl
```

!!! tip "`camera:true` no garantiza una imagen útil"
    La cámara puede estar conectada y entregar una imagen negra (modo privacidad) o mirar otro encuadre (la movieron). Si el conteo no avanza y la línea está produciendo, mira un cuadro real de la cámara antes de tocar umbrales.
