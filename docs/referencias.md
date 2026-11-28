# Referencias y procedencia

## Modelo eléctrico del SiPM

D. Marano, G. Bonanno, M. Belluso, S. Billotta, A. Grillo, S. Garozzo, G. Romeo, O. Catalano, G. La Rosa, G. Sottile, D. Impiombato y S. Giarrusso (2013). *Improved SPICE electrical model of silicon photomultipliers*. Nuclear Instruments and Methods in Physics Research Section A, 726, 1–7. Fuente del modelo reproducido y parametrizado en LTspice. La referencia se identificó en el PDF adjunto a la nota de simulación. [DOI](https://doi.org/10.1016/j.nima.2013.05.127).

## Documentación de componentes

| Fuente | Uso en el proyecto |
| --- | --- |
| onsemi, *Reference Designs for the SMA and SMTPA MLP-Packaged SiPM Evaluation Boards* (AND9809/D). [Nota técnica](https://www.onsemi.com/download/application-notes/pdf/and9809-d.pdf) | Comparación del circuito de polarización y las salidas con las placas de referencia. |
| onsemi, *SiPM SMA Board Experiment Guide* (AND9787/D). [Nota técnica](https://onedrive.live.com/redir.aspx?cid=68A6E274A452DEC1&page=edit&resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&parId=68A6E274A452DEC1!s13d3d08886ff43fbaef06d9a72c4b3e9&wd=target%28Soldering%20and%20Testing.one%7Cae5d0be4-354d-471b-ba58-ad6b4f3c6a59%2FIdeal%20Driver%7C13f295ed-b247-b64f-bb0e-bcee2b0f4799%2F%29) | Referencia para las pruebas ópticas y observaciones con osciloscopio. |
| ON Semiconductor, *Handling and Soldering of Molded Leadframe Packaged SiPM Sensors* (AND9788/D). [Nota técnica](https://onedrive.live.com/redir.aspx?cid=68A6E274A452DEC1&page=edit&resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&parId=68A6E274A452DEC1!s13d3d08886ff43fbaef06d9a72c4b3e9&wd=target%28Soldering%20and%20Testing.one%7Cae5d0be4-354d-471b-ba58-ad6b4f3c6a59%2FActual%20driver%20and%20soldering%7C43809c4a-4333-dc49-86d9-b34aec0323b5%2F%29) | Manipulación del encapsulado y soldadura. El procedimiento concreto de banco está registrado en OneNote. |
| Analog Devices, *AD8012 — Dual 350 MHz Low Power Amplifier*. [Ficha y modelos](https://www.analog.com/en/products/ad8012.html) | Identificación del operacional de la tarjeta de polarización y amplificación para ocho canales y procedencia del macromodelo SPICE. |

## Diseño de lectura y bibliografía del muógrafo

- S. N. Axani et al. (2018). *The CosmicWatch Desktop Muon Detector: a self-contained, pocket sized particle detector*. Journal of Instrumentation, 13, P03019. Referencia del proyecto CosmicWatch. El cuaderno atribuye a CosmicWatch la inspiración de la etapa de amplificación. [DOI](https://doi.org/10.1088/1748-0221/13/03/P03019) · [Material de diseño publicado, versión 2](https://github.com/spenceraxani/CosmicWatch-Desktop-Muon-Detector-v2).
- Wang et al. (2024). *Electronics design for a muon imaging system using triangular plastic scintillators with WLS fiber readouts*. Journal of Instrumentation, 19, P02033. Lectura identificada en el cuaderno para la etapa de centelladores y fibras WLS. [DOI](https://doi.org/10.1088/1748-0221/19/02/P02033).

## Registro experimental

Las mediciones de tensión, corriente y ganancia, las observaciones al iluminar los sensores y las figuras de la V1 proceden del cuaderno de Israel Cupacán. Cada informe enlaza las entradas originales para quienes tengan permiso en OneNote. Las publicaciones anteriores respaldan los modelos, componentes y diseños de referencia. [Cuaderno InvestigaciónMuografo](https://onedrive.live.com/redir.aspx?resid=68A6E274A452DEC1!sdc9b4dcbd747415f9dd8118f64318c03&id=documents&page=edit&cid=68a6e274a452dec1).
