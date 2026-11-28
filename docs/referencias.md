# Referencias y procedencia

## Modelo eléctrico del SiPM

D. Marano, G. Bonanno, M. Belluso, S. Billotta, A. Grillo, S. Garozzo, G. Romeo, O. Catalano, G. La Rosa, G. Sottile, D. Impiombato y S. Giarrusso (2013). *Improved SPICE electrical model of silicon photomultipliers*. Nuclear Instruments and Methods in Physics Research Section A, 726, 1–7. Fuente del modelo reproducido y parametrizado en LTspice. La referencia se identificó en el PDF adjunto a la nota de simulación. [DOI](https://doi.org/10.1016/j.nima.2013.05.127). [PDF](../recursos/documentos/SiPM_SpiceSimulation.pdf).

## Documentación de componentes

| Fuente | Uso en el proyecto |
| --- | --- |
| onsemi, *Reference Designs for the SMA and SMTPA MLP-Packaged SiPM Evaluation Boards* (AND9809/D). [PDF](../recursos/documentos/AND9809-D.pdf) | Comparación del circuito de polarización y las salidas con las placas de referencia. |
| onsemi, *SiPM SMA Board Experiment Guide* (AND9787/D). [PDF](../recursos/documentos/AND9787-D.pdf) | Referencia para las pruebas ópticas y observaciones con osciloscopio. |
| ON Semiconductor, *Handling and Soldering of Molded Leadframe Packaged SiPM Sensors* (AND9788/D). [PDF](../recursos/documentos/AND9788-D.pdf) | Manipulación del encapsulado y soldadura. |
| Analog Devices, *AD8012 — Dual 350 MHz Low Power Amplifier*. [PDF](../recursos/documentos/AD8012.pdf) · [Modelos del fabricante](https://www.analog.com/en/products/ad8012.html) | Identificación del operacional de la tarjeta de polarización y amplificación para ocho canales y procedencia del macromodelo SPICE. |

## Diseño de lectura y bibliografía del muógrafo

- S. N. Axani et al. (2018). *The CosmicWatch Desktop Muon Detector: a self-contained, pocket sized particle detector*. Journal of Instrumentation, 13, P03019. Referencia del proyecto CosmicWatch. El cuaderno atribuye a CosmicWatch la inspiración de la etapa de amplificación. [DOI](https://doi.org/10.1088/1748-0221/13/03/P03019) · [Material de diseño publicado, versión 2](https://github.com/spenceraxani/CosmicWatch-Desktop-Muon-Detector-v2).
- Wang et al. (2024). *Electronics design for a muon imaging system using triangular plastic scintillators with WLS fiber readouts*. Journal of Instrumentation, 19, P02033. Lectura identificada en el cuaderno para la etapa de centelladores y fibras WLS. [DOI](https://doi.org/10.1088/1748-0221/19/02/P02033).

## Registro experimental

Las mediciones de tensión, corriente y ganancia, las observaciones ópticas y las figuras de la V1 proceden del trabajo de laboratorio de Israel Cupacán. Los materiales que acompañan los ensayos están disponibles en el [índice de recursos](../recursos/README.md).
