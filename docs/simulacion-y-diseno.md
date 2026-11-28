# Simulación del SiPM y diseño de la etapa de amplificación

## 25 de octubre de 2026 · Modelo del sensor

El modelo eléctrico original pertenece a **D. Marano et al. (2013)**. El proyecto reprodujo su representación de las microceldas activas y pasivas en LTspice y adaptó parámetros para estudiar la electrónica de lectura. La topología publicada y su validación en el artículo corresponden a sus autores. La selección de parámetros y los ensayos con la cadena de lectura corresponden a esta implementación. [Artículo original](https://doi.org/10.1016/j.nima.2013.05.127).

El [esquema del sensor](../simulaciones/sensor/SimSiPMFinal.asc) usa 27 V de polarización, una carga de 50 Ω y los parámetros `N=18981`, `Nf=1` y `Vbd=24.5`. Son entradas del archivo. Aún falta comparar en una misma condición de medida la altura y la forma del pulso simulado con una traza experimental del sensor.

## 30 de octubre de 2026 · Simulación de la cadena

Se utilizó el pulso del modelo como entrada de una etapa con el AD8012 de la tarjeta de polarización y amplificación para ocho canales. Se tomó la electrónica de CosmicWatch como referencia de diseño. El cuaderno no identifica la revisión exacta empleada. [Publicación de CosmicWatch y material de diseño](referencias.md#diseño-de-lectura-y-bibliografía-del-muógrafo).

El [ensayo con offset](../simulaciones/amplificador/OffsetSimulationVD.asc) usa `N=18970` y `Nf=12`. Conviene conservar esa diferencia al comparar sus pulsos con los del esquema del sensor. En los ensayos registrados:

- El nivel continuo de entrada afectó a la amplificación. Al referenciar la realimentación a tierra, el offset también contribuyó a la salida.
- Con la misma relación entre resistencias, los valores absolutos menores dieron mayor amplitud en las simulaciones anotadas. La observación motivó el cambio de componentes.
- Sustituir el divisor que fijaba el punto medio por una fuente ideal no produjo cambios observables en esa simulación. Falta contrastar ambos casos en banco.

### Archivos para LTspice

Abrir el esquema principal dentro de su carpeta y conservar a su lado los pares `.asc` y `.asy` de las celdas activas y pasivas. Para el amplificador, el símbolo `AD8012an.asy` solicita el macromodelo `AD8012.cir` de Analog Devices. Obtenerlo del fabricante y colocarlo junto al esquema. Los archivos del sensor proceden de `SiPM_SpiceSim.zip` y los del amplificador, de `Amplifier_LTspice.7z`. Se conservaron sus parámetros originales. Esta documentación se preparó inspeccionando los esquemas archivados, sin una nueva ejecución de LTspice. [Recursos del AD8012](https://www.analog.com/en/products/ad8012.html).

**Registro y adjuntos originales.** [SiPM Spice Simulation](https://onedrive.live.com/redir.aspx?cid=68A6E274A452DEC1&page=edit&resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&parId=68A6E274A452DEC1!s83942bdfa0b546e7b1162d709004fef1&wd=target%28Simulations.one%7C943a749e-9fec-408f-9b76-ff1b6f43c447%2FSiPM%20Spice%20Simulation%7C5d4a4b9c-9a0f-4466-99e3-0aa2b732c478%2F%29) · [Amplifier Simulation](https://onedrive.live.com/redir.aspx?cid=68A6E274A452DEC1&page=edit&resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&parId=68A6E274A452DEC1!s83942bdfa0b546e7b1162d709004fef1&wd=target%28Simulations.one%7C943a749e-9fec-408f-9b76-ff1b6f43c447%2FAmplifier%20Simulation%7C66190ffc-1ca0-44e6-8495-9785769f57fd%2F%29) · [Offset circuit](https://onedrive.live.com/redir.aspx?cid=68A6E274A452DEC1&page=edit&resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&parId=68A6E274A452DEC1!sf96d18d131ec496a993a1f8a863fe864&wd=target%28Characterising%20Amplification%20Card.one%7Ccbb20c32-7009-41c3-9120-ab1d8bde68e5%2FOffset%20circuit%7Cdf67ebff-8411-4447-8291-54e31850a90c%2F%29)

## PCB V1

Se adaptaron valores de resistencias y capacitores de la etapa de CosmicWatch y se mandó a fabricar una PCB para ensayos. El esquema de la V1 rotula U1 como OPA656, mientras que el esquema de simulación anterior usa el AD8012. La validación de la PCB requiere caracterizar el componente realmente montado.

![Esquema eléctrico de la V1 archivado en el cuaderno](figuras/v1-esquema.jpg)

![Distribución de conectores, componentes y pistas de la PCB V1](figuras/v1-pcb.jpg)

Según la anotación de montaje, mirando de frente los conectores SMA, de izquierda a derecha están la entrada de offset, la señal del SiPM y la salida. El conector de barril alimenta al operacional. Un potenciómetro ajusta el offset y se dejó una posición adicional para ajustar la resistencia de lectura del SiPM.

**Fuente de las figuras y del montaje.** [V1](https://onedrive.live.com/redir.aspx?cid=68A6E274A452DEC1&page=edit&resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&parId=68A6E274A452DEC1!s7859e58e1c0e4b50a0dcce17f814904d&wd=target%28Nuevo%20Amplificador.one%7C8b30401f-75b2-4985-91fe-53a6da42369e%2FV1%7C3fcb1f5f-3cef-bb4c-8771-a4e73238fd50%2F%29)
