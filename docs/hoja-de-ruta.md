# Hoja de ruta

Actualizada el 27 de noviembre de 2026. El cuaderno identifica cinco frentes: manejo del SiPM, filtrado y amplificación, acople óptico, sincronización de Red Pitaya y adquisición de datos. Los criterios de cierre siguientes son propuestas para registrar el avance.

## Hito inmediato · Caracterizar la V1 con una entrada conocida

En el seguimiento posterior al diseño, Israel reportó una salida sinusoidal con periodo aproximado de 50 ns (20 MHz) y amplitud indicada de 3 V, con alimentación de ±4 V y la entrada desconectada. La convención de amplitud y la causa de la oscilación están por determinar. Es una observación comunicada después de la entrada V1 del cuaderno.

| Hito | Estado | Próxima evidencia |
| --- | --- | --- |
| 1. Estabilidad y ganancia de la V1 | En curso | Registrar la salida con la entrada referenciada a masa, indicar carga, sonda, alimentación y offset. Repetir con pulsos conocidos y medir entrada y salida en la placa. Guardar trazas comparables y la convención de amplitud. |
| 2. Resolver pulsos del SiPM | Pendiente de la caracterización de la V1 | Comparar el ruido de la cadena sin sensor con una adquisición en oscuridad con el SiPM conectado, manteniendo los ajustes del osciloscopio. Conservar trazas sin promediar. |
| 3. Medir cuentas oscuras y contrastar el modelo | Pendiente de resolver pulsos | Documentar polarización, temperatura, umbral y tiempo de adquisición. Informar cuentas por segundo y comparar amplitud y forma medidas frente a LTspice bajo una carga equivalente. |
| 4. Acoplar sensor y centellador | Planificado | Documentar geometría y acople óptico. Registrar una prueba con configuración y control de fondo conocidos. |
| 5. Adquirir señales con Red Pitaya | Planificado | Guardar una adquisición de prueba con canal, escala, frecuencia de muestreo y configuración de disparo. |
| 6. Sincronizar canales o unidades Red Pitaya | Planificado | Inyectar una señal común, registrar coincidencias y medir el desfase temporal antes de interpretar eventos del detector. |

## Cómo actualizar un hito

Añadir la fecha del ensayo, enlazar la traza o el archivo de datos, registrar las condiciones y resumir qué cambió en la interpretación. Cuando exista evidencia suficiente, marcar el hito como completado y enlazar el informe correspondiente.
