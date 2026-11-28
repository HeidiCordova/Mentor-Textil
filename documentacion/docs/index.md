# Bienvenido

Aquí está la documentación de **Mentor Textil**, el sistema que registra automáticamente el paso de los paneles tejidos en una planta textil de Arequipa. El sistema detecta el separador de malla (dralón) que se teje entre panel y panel. Tiene información técnica, de operación y los resultados de la validación en planta.

Mentor Textil usa **una cámara IP fija por máquina** y un **Jetson Orin Nano** junto a la línea. El Jetson combina señales de visión clásica (color, bordes, flujo óptico y textura) con una máquina de estados y no necesita modelos entrenados. El conteo se guarda en el propio equipo y Node-RED lo entrega a **Mentor Monitor**.

<div class="cifras" markdown>
<div><strong>762 / 762</strong><span>paneles del sistema frente al registro manual de la planta, en 45 días con producción</span></div>
<div><strong>100 %</strong><span>precisión, con 45 de 45 días coincidentes (el objetivo era ≥ 80 %)</span></div>
<div><strong>15,5 %</strong><span>de CPU y 8 % de memoria del Jetson con todo el sistema corriendo</span></div>
<div><strong>38 ms</strong><span>de latencia de registro en el percentil 95</span></div>
<div><strong>79 / 79</strong><span>pruebas automatizadas aprobadas</span></div>
<div><strong>2 líneas</strong><span>funcionando en el mismo Jetson; solo cambia la configuración</span></div>
</div>

!!! tip "¿Por dónde empezar?"
    Si no sabes qué leer, abre el [mapa del sistema](sistema/mapa-del-sistema.md). En una página muestra de dónde sale cada dato y a dónde va. Si buscas cuánto acierta el conteo, ve a [Validación en planta](proyecto/resultados.md).

## Para entender el sistema

* [Mapa del sistema](sistema/mapa-del-sistema.md): recorrido del dato, desde la cámara hasta Mentor Monitor
* [Arquitectura](sistema/arquitectura.md): microservicios del borde y arquitectura hexagonal del detector
* [Algoritmo de conteo](sistema/algoritmo-de-conteo.md): señales, fórmulas, máquina de estados y autocalibración
* [Modelo de datos](sistema/modelo-de-datos.md): tablas locales y esquema por línea
* [Integración (Node-RED y Modbus)](sistema/integracion.md): mapa de registros, alarmas y envío con confirmación
* [Calidad del software](sistema/calidad-del-software.md): pruebas, cobertura, complejidad, recursos y latencia

## Para operar el sistema

* [Manual de operación](operacion/index.md): qué hacer según lo que pasa
* [Despliegue en el Jetson](operacion/despliegue.md): cómo se actualiza el detector sin romper la línea
* [Agregar una segunda cámara](operacion/segunda-camara.md): perfil `cam2` en el mismo equipo
* [Calibrar una cámara](operacion/calibrar-camara.md): zona de conteo (ROI), modo de detección y umbrales
* [Incidencias frecuentes](operacion/incidencias.md): cámara caída, cámara movida, Jetson sin internet…
* [Hardware de planta](infraestructura/hardware.md): equipos, capacidad medida y recomendaciones

## El proyecto

* [Acerca del proyecto](proyecto/index.md): problema, qué hace el sistema, alcance y tecnologías
* [Requisitos funcionales y no funcionales](proyecto/requisitos.md)
* [Validación en planta](proyecto/resultados.md): precisión, ritmo de la línea, limitaciones y próximos pasos

## Además

* [Glosario](glosario.md)

!!! note "Sobre este sitio"
    El sitio es público. Por eso no publica direcciones IP, usuarios, claves ni el nombre de la empresa. Donde un comando necesita uno de esos datos, aparece un marcador como `<IP-CAMARA>`. Los datos reales están en el equipo y en los archivos `.env`, que no se suben al repositorio.
