# Validación en planta

## Precisión del conteo

Se comparó, **día por día**, el conteo del sistema con el registro manual de la planta durante **más de dos meses** de operación continua (45 días con producción). La planta cuenta cada panel al cortarlo, lo anota en papel y después lo pasa a su tablero de Power BI. La precisión se calcula con el error de cada día, así el exceso de un día no compensa la falta de otro:

\[
\text{Precisión} = \left(1 - \frac{\sum_d |\text{sistema}_d - \text{planta}_d|}{\sum_d \text{planta}_d}\right) \times 100
\]

| Métrica | Valor |
|---|---|
| Periodo de validación | Más de dos meses, con 45 días de producción |
| Paneles: sistema / planta | **762 / 762** |
| Días con coincidencia exacta | 45 de 45 |
| Error absoluto medio por día | 0 paneles |
| Paneles registrados en días sin producción | 0 (en 10 días con el detector encendido) |
| **Precisión** | **100 %** |
| Objetivo | ≥ 80 % |

La coincidencia se dio tanto en días de mucha producción (36 paneles) como de poca (1 panel).

<figure markdown>
![Sistema frente a planta por día](../img/sistema-vs-planta-dia.png)
<figcaption>Paneles por día, sistema frente al registro manual (45 días con producción).</figcaption>
</figure>

<div class="grid" markdown>

<figure markdown>
![Total de paneles](../img/total-paneles.png)
<figcaption>Total del periodo.</figcaption>
</figure>

<figure markdown>
![Dispersión sistema vs planta](../img/dispersion.png)
<figcaption>Cada punto es un día; todos caen sobre la línea de coincidencia exacta.</figcaption>
</figure>

</div>

### Resumen por tramo

El periodo se dividió en tres tramos consecutivos. El conteo coincidió en todos.

| Tramo | Días con producción | Sistema | Registro manual | Diferencia |
|---|---|---|---|---|
| Primero | 14 | 227 | 227 | 0 |
| Segundo | 21 | 347 | 347 | 0 |
| Tercero | 10 | 188 | 188 | 0 |
| **Total** | **45** | **762** | **762** | **0** |

## Cómo se llegó al 100 %

La primera versión detectaba el separador **solo por color**. El separador es una malla y a través de sus huecos se ve el panel, así que su proporción beige quedaba entre 0,11 y 0,37, por debajo del umbral de 0,55. La máquina de estados se trababa y el sistema contaba **más o menos la mitad** de los paneles.

Luego se agregó la **señal de textura** y se ajustaron la ROI y el filtro anti-rebote.

| Periodo | Jornadas con conteo | Paneles contados |
|---|---|---|
| Antes del ajuste (solo color) | 9 | 114 |
| Después del ajuste (con textura) | 28 | 454 |
| **Total** | **37** | **568** |

<figure markdown>
![Evolución de la precisión](../img/evolucion-precision.png){ width="460" }
<figcaption>De ≈ 50 % (observado en campo) a 100 % (medido).</figcaption>
</figure>

## Ritmo de la línea

Desde el ajuste de textura, sin contar los intervalos que incluían una parada registrada, el **tiempo entre paneles tuvo una mediana de 17 min**, y la mitad de los intervalos estuvo entre 10 y 26 min (n = 302). La mediana semanal se mantuvo entre 12 y 20 min durante seis semanas seguidas.

<figure markdown>
![Tiempo entre paneles](../img/tiempo-entre-paneles.png)
<figcaption>Tiempo entre paneles consecutivos y mediana móvil de 15 paneles. Los puntos cercanos a 5 min son el intervalo mínimo que impone la máquina de estados.</figcaption>
</figure>

## Aplicabilidad a otra máquina

El mismo software se instaló en una **segunda máquina** (línea 2), en el mismo Jetson y con otra cámara, **sin cambiar el código**: solo cambiaron la ROI, el modo de detección y los umbrales. El panel de esa máquina es azul y también es malla, así que se usó el modo **color**. En una validación de 3 horas registró **7 de 7** paneles sin registros extra; el modo combinado (color y textura) registró 10, o sea 3 dobles. Con las dos cámaras a la vez, el Jetson usó unos 2,7 de 6 núcleos.

## Limitaciones

* **Referencia:** 762 paneles en 45 días, por encima de los 500 previstos, pero la referencia fue el registro manual diario de la planta y no un conteo hecho por dos personas por separado.
* **Totales diarios:** comparar por día no descarta que un registro falso y uno omitido se compensen dentro del mismo día. Que coincidieran los 45 días hace poco probable un error sistemático.
* **Modo textura:** supone que el panel tiene menos textura que el separador. Con tejidos calados, ambos dan mucha densidad de bordes.
* **Intervalos cortos:** el 15 % de los intervalos fue menor a 8 min. Como el total diario coincidió, no son dobles sistemáticos; pueden ser paneles de distinto tamaño, y conviene confirmarlo con la planta.
* **Pérdida de cámara:** con la cámara desconectada no hay conteo. En el periodo evaluado, las desconexiones cayeron en días sin producción.
* **Alcance:** la precisión se validó en una máquina y con un producto. En la segunda máquina hubo una prueba de 3 horas.

## En resumen

* Lleva **unos cinco meses funcionando en planta**, en todos los turnos (también de noche) y sin intervención del operario.
* La señal de textura llevó la precisión de ≈ 50 % a **100 %**: 762 de 762 paneles en 45 días, con un objetivo de ≥ 80 %. Las reglas de la máquina de estados evitan registros durante las paradas.
* La autocalibración alcanzó una calidad de 0,986 a 0,999, con historial completo.
* Corre en tiempo real con 15,5 % de CPU y 8 % de memoria; latencia P95 de 38 ms.
* La segunda línea entró cambiando solo la configuración.

## Próximos pasos

1. **Cámaras por cable** y una alerta temprana de pérdida de cámara: las desconexiones fueron la principal causa de paneles no registrados.
2. **Validar con un conteo por duplicado**, hecho por dos personas por separado, y extender la evaluación a otros productos y a la línea 2 por un periodo comparable.
3. Para tejidos calados, evaluar el modo combinado (color y textura) validándolo antes con el producto, y estudiar un ajuste automático del umbral de textura.
4. Usar los datos de paradas que ya se registran para calcular **OEE**, centralizar la supervisión de todas las líneas e integrar el conteo con el **ERP** para la trazabilidad por lote.
