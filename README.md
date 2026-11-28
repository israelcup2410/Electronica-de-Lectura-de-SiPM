# Electrónica de lectura de SiPM para un muógrafo

Desarrollo experimental de la polarización y lectura de fotomultiplicadores de silicio (SiPM) para un detector de muones. La pregunta de banco es si la electrónica permite distinguir los pulsos individuales del sensor del ruido que produce la propia tarjeta.

## Estado al 27 de noviembre de 2026

Se comprobó la respuesta del SiPM a la iluminación después de la soldadura y se caracterizó la tarjeta de polarización y amplificación para ocho canales con señales de un generador. Se adaptó a LTspice el modelo publicado por Marano et al. y se diseñó una PCB de amplificación ajustable tomando CosmicWatch como referencia. La validación de la nueva placa, la medida de cuentas oscuras y la adquisición de eventos siguen abiertas.

| Documento | Contenido |
| --- | --- |
| [Informe de laboratorio](docs/informe-de-laboratorio.md) | Montaje, pruebas ópticas, controles, mediciones de la tarjeta y límites de interpretación |
| [Simulación y diseño](docs/simulacion-y-diseno.md) | Origen del modelo, archivos LTspice, pruebas de offset y diseño de la V1 |
| [Hoja de ruta](docs/hoja-de-ruta.md) | Hitos en curso, dependencias y evidencia prevista para cerrar cada etapa |
| [Recursos del laboratorio](recursos/README.md) | Documentos PDF, fotografías, esquemas y archivos originales de simulación |
| [Referencias](docs/referencias.md) | Artículos, documentación de los componentes y procedencia de los resultados |

Los valores experimentales se transcribieron del cuaderno *InvestigaciónMuografo*. Las condiciones de medida que faltan se indican en el informe.
