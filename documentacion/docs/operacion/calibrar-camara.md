# Calibrar una cámara

La calibración tiene dos partes:

* **Automática:** la referencia de color se aprende sola al arrancar (30 muestras, calidad ≥ 0,90). El operario no ajusta nada.
* **Manual, al instalar o cuando cambia algo:** la **zona de conteo (ROI)**, el **modo de detección** y sus **umbrales**.

## ¿Cuándo hay que recalibrar?

| Señal | Causa probable |
|---|---|
| El conteo se detiene con la línea produciendo y la FSM se queda horas en `beige_in` | Entró algo claro y fijo en la ROI (una placa, una lámpara) o se movió la cámara |
| Cuenta de más (dobles) | Umbrales demasiado ajustados, o modo `and` con un producto que deja huecos |
| Cuenta de menos | El separador no llega al umbral (malla, poca luz) o el producto se parece al separador |
| Cambió el producto o su color | El modo elegido puede dejar de distinguir separador y panel |
| La imagen cambió de color por la noche | La cámara pasó a modo nocturno o infrarrojo |

## Elegir el modo de detección

| Modo | Usa | Cuándo conviene |
|---|---|---|
| `texture` | Densidad de bordes de la malla | El separador es malla y el panel es más liso (**línea 1**) |
| `color` | Proporción de píxeles en un rango HSV | El separador y el panel tienen colores claramente distintos (**línea 2**: separador claro, panel azul) |
| `and` | El menor de los dos | Solo después de validarlo con el producto. En la línea 2 contó dobles. |
| `or` | El mayor de los dos | Casos en que cualquiera de las dos señales basta |

## Procedimiento

1. **Mira un cuadro real** de la cámara en el horario de trabajo. Si puedes, mira también uno de noche. Comprueba que el encuadre sea el esperado y que la imagen no esté negra (modo privacidad).
2. **Graba antes de tocar.** Deja un registrador de las señales del detector a 1 Hz durante al menos unas horas de producción. Mientras tanto, cuenta a la vista cuántos paneles pasan: esa es la verdad de campo.
3. **Ajusta la ROI** para que cubra solo la franja por donde pasan separador y panel, sin lámparas, placas metálicas ni bordes de la máquina:

    ```sql
    UPDATE config.line_config
       SET roi = '{"x":<X>,"y":<Y>,"width":<ANCHO>,"height":<ALTO>}'
     WHERE linea_id = <N>;
    ```

4. **Fija el modo y los umbrales** por variables de entorno. El servicio de configuración descarta esos campos si van en la base:

    ```bash
    # .env (ejemplo de la línea 2)
    CAM2_SEPARATOR_MODE=color
    CAM2_SEPARATOR_HIGH=0.30
    CAM2_SEPARATOR_LOW=0.15
    ```

    y recrea solo ese contenedor con `--no-deps --no-build`.

5. **Repite la grabación con la configuración nueva** y compara el número de eventos `CORTE` con la verdad de campo. Considera estable la configuración solo si funciona en un rango de umbrales vecinos y no solo en un valor exacto.
6. **Valida de día y de noche.** La luz cambia el tono del separador (crema de noche, blanco de día) y el brillo de las placas.

!!! example "Caso real: línea 2"
    El panel azul también es malla, así que en modo textura se tomaba como separador y había subconteo. Se sacó la lámpara de la ROI y se compararon los modos contra 7 paneles contados a la vista: `and` con rango claro contó 10 (3 dobles), `color` con rango claro contó **7/7** y se mantuvo estable en toda la grilla de umbrales (alto 0,25–0,40, bajo 0,10–0,20). Quedó en modo `color`, 0,30/0,15.

## Volver atrás

Antes de calibrar, guarda en una carpeta con fecha el compose, el `.env`, un volcado de `config.line_config` y `detector_calibration`, y la etiqueta de la imagen actual. Para volver atrás, restaura esos archivos y recrea el contenedor.
