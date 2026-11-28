# Algoritmo de conteo

El algoritmo procesa cada cuadro en cuatro etapas:

1. recorte de la **región de interés** (ROI);
2. cálculo de la **señal del separador** (color o textura);
3. cálculo de la **evidencia de paso** del panel (fusión de cuatro señales);
4. interpretación de ambas señales con una **máquina de estados finitos**, que decide cuándo registrar un panel.

Usa solo visión clásica, así que **no necesita un conjunto de datos de entrenamiento**.

## 1. Región de interés

Solo se analiza un rectángulo del cuadro, justo donde pasan el separador y el panel. Esto reduce el cómputo y deja fuera lo que no es parte de la línea, como lámparas o placas metálicas. La posición y el tamaño del rectángulo se configuran por máquina.

## 2. Señal del separador

Se calculan dos señales, cada una entre 0 y 1.

**Color.** El cuadro se pasa a HSV y se mide qué proporción de los píxeles cae en el rango beige (H 15–35, S 30–130, V 120–250):

\[
P_{beige} = \frac{N_{beige}}{N_{ROI}}
\]

**Textura.** El cuadro se pasa a gris y se aplica Canny (umbrales 30 y 90). Los huecos de la malla generan muchos bordes y una tela lisa, muy pocos. La densidad se normaliza con una densidad de referencia:

\[
D = \frac{N_{bordes}}{N_{ROI}} \qquad T = \min\!\left(1,\ \frac{D}{D_{ref}}\right)
\]

El **modo de detección** decide cuál se usa:

\[
S = \begin{cases}
P_{beige} & \text{modo color} \\
T & \text{modo textura} \\
\min(P_{beige}, T) & \text{modo ambos (\texttt{and})} \\
\max(P_{beige}, T) & \text{modo cualquiera (\texttt{or})}
\end{cases}
\]

<figure markdown>
![Señales de color y textura](../img/senales-color-textura.jpg)
<figcaption>El separador tiene 45 % de píxeles beige y una densidad de bordes de 0,25; el panel, 1 % y 0,15.</figcaption>
</figure>

!!! info "Por qué el modo textura"
    El separador es una malla. A través de sus huecos se ve el panel, así que su proporción beige oscilaba entre 0,11 y 0,37 y nunca llegaba al umbral de 0,55. La máquina de estados se quedaba trabada y la primera versión contaba **más o menos la mitad** de los paneles. Por eso la línea 1 usa el **modo textura**, y con él la precisión llegó al 100 %.

## 3. Evidencia del paso del panel

Para descartar reflejos y sombras se combinan cuatro señales en un puntaje:

* **B**: densidad de bordes (Canny 50/150);
* **C**: cambio de color respecto a la referencia calibrada, \( C = 1 - \rho(H_t, H_{ref}) \), donde \( \rho \) es la correlación entre histogramas de tono (180 divisiones);
* **F**: movimiento por flujo óptico, calculado en el acelerador **VPI/OFA** del Jetson;
* \( P_{beige} \).

\[
\rho(H_1,H_2)=\frac{\sum_i (H_1(i)-\bar H_1)(H_2(i)-\bar H_2)}{\sqrt{\sum_i (H_1(i)-\bar H_1)^2 \cdot \sum_i (H_2(i)-\bar H_2)^2}}
\]

\[
F = \begin{cases} 1 & \text{si } \max(|\bar v_x|, |\bar v_y|) > \delta \\ 0 & \text{en otro caso} \end{cases}
\qquad
E = \begin{cases} 0{,}25B + 0{,}30C + 0{,}35F + 0{,}10P_{beige} & \text{si } F = 1 \\ 0 & \text{si } F = 0 \end{cases}
\]

**Sin movimiento no hay evidencia.** Un cuadro cuenta como *con evidencia* cuando \( E \geq 0{,}20 \).

## 4. Máquina de estados

La máquina recorre el ciclo *separador → panel → separador*. Usa **histéresis**: un umbral para decidir que el separador apareció y otro, más bajo, para decidir que se fue. Así no oscila cuando la señal queda cerca del límite.

\[
\text{separador}(t) = \begin{cases}
\text{presente} & \text{si } S_t \geq 0{,}55 \\
\text{ausente} & \text{si } S_t < 0{,}30 \\
\text{separador}(t-1) & \text{en otro caso}
\end{cases}
\]

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> BEIGE_IN: S ≥ 0,55 durante 20 cuadros
    BEIGE_IN --> EN_PRENDA: S < 0,30 durante 8 cuadros
    EN_PRENDA --> COOLDOWN: el separador reaparece estable (10 cuadros y 2 s) → se evalúa el ciclo
    COOLDOWN --> BEIGE_IN: separador estable (25 cuadros y 2 s)
```

| Estado | Significado |
|---|---|
| `IDLE` | Inicio, sin ciclo en curso |
| `BEIGE_IN` | El separador está a la vista |
| `EN_PRENDA` | El panel está pasando |
| `COOLDOWN` | Pausa después de evaluar un ciclo |

Al cerrar un ciclo, **el panel se registra solo si cumple las tres reglas**:

1. duró al menos **30 s**;
2. tuvo actividad agrupada: al menos **3 cuadros con evidencia en una ventana de 5 s**;
3. pasaron al menos **300 s** desde el último panel registrado.

Si falla alguna, el ciclo se descarta y se guarda el motivo (por ejemplo, `candidate_too_short`). Estas reglas son el filtro anti-rebote: evitan contar dos veces el mismo panel y **no cuentan nada durante las paradas**.

## 5. Autocalibración

Al arrancar, o si no hay una referencia vigente, el sistema toma **30 muestras** de la ROI y calcula el histograma de tono de cada una. La referencia es la mediana normalizada. Se usa la mediana porque resiste mejor las muestras borrosas o con sombra:

\[
H_{ref} = \frac{m}{\lVert m \rVert}, \quad m = \operatorname{mediana}(H_1, \dots, H_{30})
\qquad
Q = \frac{1}{30}\sum_{i=1}^{30} \max\big(0,\ \rho(H_i, H_{ref})\big)
\]

La referencia solo se acepta si \( Q \geq 0{,}90 \). Se guarda con su fecha, número de muestras, calidad y una **huella de la configuración**. Si cambian la ROI o la exposición de la cámara, la referencia se invalida y se vuelve a calibrar.

## Parámetros

| Parámetro | Valor (línea 1) |
|---|---|
| Rango beige (HSV) | H 15–35, S 30–130, V 120–250 |
| Canny para la textura (bajo / alto) | 30 / 90 |
| Canny para la evidencia (bajo / alto) | 50 / 150 |
| Umbral alto / bajo del separador | 0,55 / 0,30 |
| Pesos de fusión (bordes, color, flujo, beige) | 0,25 / 0,30 / 0,35 / 0,10 |
| Umbral mínimo de flujo óptico (compuerta) | 0,5 |
| Puntaje mínimo de un cuadro con evidencia | 0,20 |
| Actividad agrupada | 3 cuadros en 5 s |
| Duración mínima del panel | 30 s |
| Intervalo mínimo entre registros | 300 s |
| Muestras de calibración / calidad mínima | 30 / 0,90 |
| Cuadros procesados | 1 de cada 2 (≈ 12,5 cuadros/s) |

### Configuración por línea

| | Línea 1 | Línea 2 |
|---|---|---|
| Producto | Panel tejido, separador beige de malla | Panel azul, también de malla |
| Modo | `texture` | `color`, con rango "claro" (H 0–179, S 0–140, V ≥ 150) |
| Umbrales | 0,55 / 0,30 | 0,30 / 0,15 (por variables de entorno) |
| Por qué | El separador de malla se distingue por textura | El panel azul también es malla, así que la textura lo confundía con el separador. En la práctica el modo color mide "ausencia de azul". |

!!! warning "Cada producto nuevo puede necesitar recalibrar"
    En la línea 2, el modo `and` (color y textura) contó **10 paneles donde había 7**: la placa metálica vacía bajaba la señal entre dos tramos claros del hueco. El modo color "claro" contó **7 de 7**. La regla es que el separador tiene que distinguirse del panel por color o por textura. Si cambia el producto, revisa la [calibración](../operacion/calibrar-camara.md).
