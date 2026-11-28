# Informe de laboratorio · Polarización y lectura del SiPM

Registro consolidado hasta el 27 de noviembre de 2026. El trabajo busca identificar qué parte de la señal medida procede del sensor y qué parte introduce la cadena electrónica.

## Montaje y comprobación del sensor

Se comparó la tarjeta disponible con el esquema de evaluación de onsemi. En el montaje del laboratorio se anotaron resistencias de 50 Ω y una capacitancia total aproximada de 40 nF. Un sensor considerado averiado respondió a la prueba de diodo del multímetro. Esa prueba permitió identificar la polaridad, pero por sí sola no mide la respuesta a fotones. [Diseño de referencia y guía de pruebas](referencias.md#documentación-de-componentes).

Se prepararon pistas con un Dremel y se verificó el aislamiento entre zonas de cobre. El cuaderno registra el precalentamiento, la subida gradual de temperatura, el enfriamiento y la precaución de evitar que el encapsulado se moviera con el acrílico caliente. Después de soldar un segundo SiPM, se compararon ambos bajo la misma iluminación fluorescente y se observó una respuesta semejante. El perfil anotado corresponde al ajuste de la pistola de aire. Para reproducir la soldadura debe distinguirse ese ajuste de la temperatura real del encapsulado. [Guía de manipulación AND9788/D](referencias.md#documentación-de-componentes).

[Documentación técnica del sensor](../recursos/README.md#documentación-técnica) · [Imágenes de montaje y soldadura](../recursos/README.md#montaje-y-soldadura)

## Respuesta óptica y pruebas en oscuridad

| Condición | Observación | Interpretación y alcance |
| --- | --- | --- |
| Polarización de 28 V | Unos 40 mV en oscuridad parcial y 5 V con la luz encendida | Se observó una variación de nivel continuo. En esta prueba no se resolvieron pulsos individuales. |
| Polarización de 29 V | La fuente llegó al límite de corriente configurado de 15 mA | El valor describe la intervención del límite de la fuente. |
| Sensor en caja, 26 V, osciloscopio en modo promedio | Unos 5 mV pico a pico y 50 kHz. La forma persistió al apagar las luces. Se anotó un nivel mínimo de 10 mV en oscuridad. | El origen de la componente de 50 kHz quedó abierto. La traza promediada no permite extraer una tasa de eventos individuales. |
| Ensayo con iluminación fluorescente | Señal periódica de 120 Hz | Se interpretó como respuesta a la modulación de la iluminación, compatible con el doble de la frecuencia de red de 60 Hz. |

[Prueba en oscuridad](../recursos/imagenes/prueba-oscuridad.jpg) · [Prueba de iluminación fluorescente](../recursos/imagenes/prueba-fluorescente.jpg)

## Caracterización de la tarjeta de polarización y amplificación para ocho canales

Se identificó una etapa que, alimentada a 5 V, proporciona aproximadamente 26–30 V ajustables para polarizar el SiPM. La resistencia de lectura de 50 Ω convierte la corriente del sensor en tensión. La etapa posterior emplea el AD8012. Las primeras notas planteaban una configuración inversora y la inspección posterior identificó una configuración no inversora. [Ficha técnica del AD8012](referencias.md#documentación-de-componentes).

### Por qué la lectura del SiPM requiere un offset

El AD8012 de la tarjeta se alimenta entre 0 y 5 V. La resistencia de lectura de 50 Ω entrega pulsos pequeños cuya línea base está cerca de 0 V. Como el operacional no es *rail-to-rail*, esa línea base queda fuera de su intervalo de entrada en modo común. Para la alimentación de 5 V, Analog Devices indica un intervalo típico de entrada de 1,2 a 3,8 V. Por eso, con el SiPM conectado directamente, la etapa no puede reproducir esos pulsos con la ganancia lineal prevista, aunque sí amplifique una señal del generador con un nivel continuo adecuado. [Ficha técnica del AD8012, especificaciones con alimentación simple de 5 V](https://www.analog.com/media/en/technical-documentation/data-sheets/AD8012.pdf).

El **offset de lectura** desplaza la línea base del pulso al intervalo útil del AD8012. Su ajuste debe dejar margen tanto en la entrada como en la salida: si la realimentación se referencia a tierra, también se amplifica el nivel continuo y la salida puede saturarse. Este ajuste se aplica a la etapa de lectura; la polarización de 26–30 V del SiPM cumple una función distinta.

Las simulaciones del proyecto en LTspice respaldan este diagnóstico. Se usó el macromodelo `AD8012.cir` de **Analog Devices**, fabricante del operacional. Según los resultados registrados en el cuaderno, sin offset la etapa no amplificó adecuadamente el pulso simulado del SiPM; al desplazar el punto de operación se recuperó la amplificación. En banco, la dependencia con el nivel continuo del generador es coherente con ese resultado. Queda por medir la ganancia para pulsos reales del SiPM en función del offset aplicado. [Esquema del ensayo en LTspice](../simulaciones/amplificador/OffsetSimulationVD.asc) · [Registro de la simulación y sus condiciones](simulacion-y-diseno.md).

| Ensayo | Resultado del cuaderno |
| --- | --- |
| Consumo de la tarjeta | A 5 V se registraron 63 mA y 0,319 W. En el barrido de alimentación se observó un máximo cercano a 100 mA alrededor de 3,6 V. |
| Ganancia con generador de funciones | Aproximadamente 50 V/V para una entrada de 10 mV y 60 V/V para unos 30 mV. La estimación inicial por resistencias era del orden de 10 V/V. |
| Punto de operación | En dos ensayos se anotaron niveles distintos, 1,77 V y 0,870 V. El ajuste de 1,77 V no reprodujo el comportamiento anterior. |
| Control sin sensor | La forma parecida a una onda cuadrada también aparecía con el SiPM desconectado. Con el sensor apantallado se observaron cambios demasiado pequeños para cuantificarlos. |

Quedó por explicar la diferencia entre la ganancia estimada y la medida. Faltan registros uniformes de frecuencia, terminación, amplitud de entrada medida en la placa y condiciones de offset para reconstruir las dos mediciones. Los resultados establecen respuesta a señal inyectada y a iluminación. La identificación de avalanchas individuales, la tasa de cuentas oscuras y la detección de muones requieren nuevas medidas.

[Registro de la medición](../recursos/imagenes/medicion-tarjeta.jpg) · [Circuito de referencia del ensayo](../recursos/documentos/circuito-referencia.pdf) · [Imagen del circuito de offset](../recursos/imagenes/offset.png)
