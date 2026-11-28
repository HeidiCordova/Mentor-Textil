# Requisitos

Los requisitos salieron de observar el proceso y de entrevistar al jefe de producción y a un operario de máquina. Cubren dos escenarios:

* **E1:** línea de corte y confección, con operación automática en el borde;
* **E2:** integración del conteo con Mentor Monitor.

## Requisitos funcionales

| Código | Requisito |
|---|---|
| RF-01 | Registrar automáticamente el paso de paneles por la línea productiva |
| RF-02 | Calibrar automáticamente la referencia de color del separador de la tela |
| RF-03 | Persistir y recargar la referencia de calibración vigente |
| RF-04 | Descartar las detecciones espurias producidas por perturbaciones lumínicas |
| RF-05 | Registrar el conteo de forma segregada por cada máquina |
| RF-06 | Almacenar localmente y reintentar la entrega de los eventos ante pérdida de conectividad |
| RF-07 | Entregar el conteo consolidado a Mentor Monitor mediante un flujo de Node-RED |

## Requisitos no funcionales

| Código | Requisito |
|---|---|
| RNF-01 | Operación en tiempo real |
| RNF-02 | Precisión de conteo mínima aceptable |
| RNF-03 | Recuperación automática ante cortes de energía |
| RNF-04 | Bajo consumo de recursos en el hardware de borde |
| RNF-05 | Cero configuración técnica por parte del operario |
| RNF-06 | Trazabilidad de la calibración |
| RNF-07 | Portabilidad y reproducibilidad del despliegue |
| RNF-08 | Aislamiento de responsabilidades entre componentes |
| RNF-09 | Robustez frente a variaciones de iluminación de planta |

## Cumplimiento

| Requisito | Evidencia | Estado |
|---|---|---|
| RF-01 Registrar el paso de paneles | 762 paneles registrados en 45 días sin intervención, iguales al registro manual | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RF-02 Calibrar automáticamente | 4 calibraciones automáticas con calidad entre 0,986 y 0,999 | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RF-03 Persistir y recargar la calibración | La referencia se guarda con sus metadatos y se recarga tras cada reinicio | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RF-04 Descartar detecciones espurias | Pruebas de destellos y picos aisladas aprobadas; 0 paneles en días sin producción | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RF-05 Conteo por máquina | Esquema de base de datos y registros Modbus separados por línea; dos líneas en operación | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RF-06 Almacenar y reintentar | Tras dos días sin conexión no se perdieron eventos y el envío se completó | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RF-07 Entregar el conteo vía Node-RED | Flujo Node-RED con envío MQTT y confirmación de recepción hacia Mentor Monitor | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-01 Tiempo real | Latencia de registro P95 de 38 ms (límite 500 ms) | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-02 Precisión mínima | 100 % (objetivo ≥ 80 %) sobre 762 paneles, pero contra un registro manual simple, no por duplicado | :material-alert-circle:{ style="color:#ef6c00" } Parcial |
| RNF-03 Recuperación ante cortes | Reinicio automático de los contenedores y reconexión de la cámara | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-04 Bajo consumo | 15,5 % de CPU y 8 % de memoria (límites 50 % y 30 %) | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-05 Cero configuración del operario | Calibración automática; el operario no ajusta parámetros | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-06 Trazabilidad de la calibración | Historial con fecha, muestras y calidad | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-07 Portabilidad | Contenedores Docker; segunda máquina con la misma imagen | :material-check-circle:{ style="color:#2e7d32" } Cumple |
| RNF-08 Aislamiento de responsabilidades | Dominio aislado de los adaptadores, salvo el uso directo de VPI en el flujo óptico | :material-alert-circle:{ style="color:#ef6c00" } Parcial |
| RNF-09 Robustez ante la iluminación | Conteo diario exacto con producción de día y de noche | :material-check-circle:{ style="color:#2e7d32" } Cumple |

**7 de 7 funcionales y 7 de 9 no funcionales se cumplen; los otros 2 se cumplen en parte.**
