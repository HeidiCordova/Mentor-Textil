# Calidad del software

Medido sobre el detector (`vision-event-detector`) en operación.

## Pruebas automatizadas

**79 pruebas (`pytest`), todas aprobadas, en 3,6 s.** Se dejó fuera una prueba que necesita una cámara física conectada.

| Grupo de pruebas | Qué verifica | Requisito |
|---|---|---|
| Máquina de estados | Un panel válido genera exactamente un evento. Se rechazan destellos breves, picos aislados y caídas de señal sin evidencia. | RF-01, RF-04 |
| Señal de textura | El separador de malla se distingue de la tela lisa, sea del color que sea | RF-01, RNF-09 |
| Calibración | La referencia se guarda, se recarga y se invalida si cambia la ROI o la exposición | RF-02, RF-03, RNF-06 |
| Salida durable de eventos | Los eventos se guardan, se reintentan y se reenvían al reiniciar, sin duplicarse | RF-06, RNF-03 |
| Detector de paradas | Separa microparadas de paradas según el tiempo sin movimiento | Soporte operativo |
| Progreso del ciclo | Seguimiento del avance de cada panel | Soporte del conteo |
| Procesamiento de imagen | Los cuadros temporales no corrompen los cálculos de color | RF-01 |
| Contrato de estado | El estado reportado separa la lógica de conteo del movimiento físico | Interfaz del detector |

```bash
cd mentor-edge/services/vision-event-detector
python -m pytest -q
```

## Cobertura

La lógica de conteo (dominio) tiene **77 %** de cobertura y la máquina de estados que está en uso, **98 %**. Las capas de adaptadores y de aplicación tienen menos cobertura porque dependen de la cámara, la base de datos y la red; su funcionamiento se validó en operación real.

<figure markdown>
![Cobertura por capa](../img/cobertura.png){ width="560" }
<figcaption>El dominio excluye dos máquinas de estados de versiones anteriores que ya no se usan.</figcaption>
</figure>

## Arquitectura hexagonal

El dominio **no depende** de los adaptadores, de la capa de aplicación, de la base de datos ni de bibliotecas de red o de cámara. La única excepción es la señal de flujo óptico, que llama a VPI directamente (con respaldo por CPU).

## Complejidad

`radon` analizó **353 funciones y clases**. La complejidad ciclomática promedio es **3,15 (categoría A)**. Las funciones más complejas están en la capa de aplicación (orquestación y aplicación de la configuración) y son candidatas a refactorización.

## Recursos

Medido con `docker stats` en el Jetson Orin Nano (6 núcleos, 7,6 GB de RAM) con todos los servicios en marcha:

| Componente | CPU (% de un núcleo) | RAM (MiB) |
|---|---|---|
| Detector de visión (una cámara) | ≈ 80 | 149 |
| Node-RED | ≈ 6 | 140 |
| Gateway de conteo | ≈ 5 | 94 |
| PostgreSQL | < 1 | 80 |
| Demás servicios | < 2 | 57 |
| **Total del sistema** | **≈ 15,5 % del equipo** | **≈ 606 (8 % del equipo)** |

El RNF-04 pone el límite en 50 % de CPU y 30 % de memoria. Con **dos cámaras** a la vez se midieron unos 2,7 de 6 núcleos (≈ 45 %), todavía dentro del límite.

<figure markdown>
![Uso de recursos](../img/recursos.png){ width="520" }
<figcaption>Uso de recursos frente al límite del RNF-04.</figcaption>
</figure>

## Latencia de registro

Sobre **556 eventos** se midió el tiempo entre que la máquina de estados confirma un panel y el panel queda guardado en la base local: **mediana de 12 ms y percentil 95 de 38 ms**. El límite del RNF-01 es 500 ms.
