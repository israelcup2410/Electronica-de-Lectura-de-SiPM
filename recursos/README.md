# Recursos del laboratorio

Documentos e imágenes utilizados en los ensayos de la electrónica de lectura. Las mediciones y sus condiciones se describen en el [informe de laboratorio](../docs/informe-de-laboratorio.md).

## Documentación técnica

| Documento | Aplicación |
| --- | --- |
| [Marano et al. (2013) · Improved SPICE electrical model of silicon photomultipliers](documentos/SiPM_SpiceSimulation.pdf) | Modelo eléctrico del SiPM reproducido y parametrizado en el proyecto. |
| [Analog Devices · AD8012](documentos/AD8012.pdf) | Especificaciones del operacional utilizado en la tarjeta de ocho canales. |
| [onsemi · AND9809/D](documentos/AND9809-D.pdf) | Diseños de referencia de las placas de evaluación del SiPM. |
| [onsemi · AND9787/D](documentos/AND9787-D.pdf) | Guía de ensayos con la placa SMA. |
| [ON Semiconductor · AND9788/D](documentos/AND9788-D.pdf) | Manipulación y soldadura del encapsulado. |
| [Circuito de referencia](documentos/circuito-referencia.pdf) | Esquema adjunto al ensayo con generador de pulsos. |

## Montaje y soldadura

- Imágenes del montaje y de la placa de polarización: [imagen 1](imagenes/montaje-1.jpg) · [imagen 2](imagenes/montaje-2.jpg) · [imagen 3](imagenes/montaje-3.jpg).
- Imágenes del ensayo de soldadura y amplificación: [imagen 1](imagenes/soldadura-amplificacion-1.jpg) · [imagen 2](imagenes/soldadura-amplificacion-2.jpg).
- [Imagen de referencia de la placa de evaluación](imagenes/referencia-placa.jpg).

## Pruebas y electrónica de lectura

| Ensayo o diseño | Material |
| --- | --- |
| Respuesta óptica | [Prueba fluorescente](imagenes/prueba-fluorescente.jpg) · [Prueba en oscuridad](imagenes/prueba-oscuridad.jpg) |
| Caracterización de la tarjeta de ocho canales | [Registro de la medición](imagenes/medicion-tarjeta.jpg) · [Circuito de offset](imagenes/offset.png) |
| Amplificador V1 | [Esquema eléctrico](../docs/figuras/v1-esquema.jpg) · [Trazado de la PCB](../docs/figuras/v1-pcb.jpg) |

## Simulaciones

- [SiPM_SpiceSim.zip](simulaciones/SiPM_SpiceSim.zip) contiene los archivos originales del ensayo con el modelo del sensor.
- El archivo original `Amplifier_LTspice.7z` contiene los ensayos de la cadena de amplificación. Descargar las tres partes en la misma carpeta y abrir la primera con 7-Zip. [Parte 1](simulaciones/Amplifier_LTspice.7z.001) · [Parte 2](simulaciones/Amplifier_LTspice.7z.002) · [Parte 3](simulaciones/Amplifier_LTspice.7z.003). La suma SHA-256 del archivo reunido es `c9a388f2384de8f876df51cafbed5813fe93776dcfe7e9b8f4bb032bf52c994f`.
- El [informe de simulación](../docs/simulacion-y-diseno.md) describe los parámetros, la procedencia del modelo y las limitaciones de validación.
