# GrokImageCompression

Un compresor es un complemento de un parseador serializador DICOM. GrokImageCompression es el mejor opensource de ellos para jpeg 2000 (j2k). Kakadu parece ser la referencia a nivel comercial, por ejemplo dentro de OsiriX. GrokImageCompression nació de un "crowdfounded project" activamente financiado por Horos / Purview. Alex Bettarini solucionó el desafío de eliminar la dependencia de OsiriX 5.9 opensource al compresor jpeg 2000 kakadu y reemplazarla por una integración del compresor jpeg 2000 openjpeg (de la universidad de Louvain). El contexto era de OsiriX privatizandose y Horos intentando mantener un branch indepdendiente 64 bit. Hasta aquel punto, el código de OsiriX era abierto, con la excepción de kakadu 64 bit y de una libraría papyrus.
Aaron Boxer (boxerab) estuvó a misma epoca trabajando sobre un branch de openjpeg y finalmente es este branch que quedó incluido en Horos. Aaron Boxer siguió desarrollando muy activamente su branch hasta hoy, mejorando la velocidad del codec e incluyendo nuevas partes del estándar jpeg 2000, por ejemplo "high throughput".

Fuese solamente por tema de velocidad, Grok compite de igual a igual con Kakadu, pero además ahora esta diseñado para compilarse con encripten y correr dentro del navegador con webassembly. Eso hace de grok un candidato de primer nivel para uso dentro de un visualizador dicom html5.

Existe una alternativa viable con jpeg, jpeg lossless y el nuevo jpegxl, familia de productos que representan otra rama de los codec considerados por el estándar DICOM.

No obstante, j2k tiene una ventaja tecnologica sobre jpegxl: la posibilidad de segmentar una imagen en varios niveles de calidad, y entregar uno o más niveles dependiendo de la calidad deseada, o entregar niveles adicionales a pedido. Requiere un pacs con almacenamiento preconfigurado con los niveles de calidad y un visualizador diseñado especificamente, pero siendo así, se obtiene realmente una ventaja tecnologica en cuanto a velocidad y ancho de banda, sin perjuicio a la posibilidad de acceder a la calidad óptima, fiel pixel a pixel con el original.

## Instalación sobre macos

Grok requiere el organizador de compilación CMAKE y un compilador C++23. CMake 2.20 y Clang 17 complen perfectamente con los requisitos. 

Appleclang soporta C++23, pero solo desde la versión 15 de XCode, que requiere una de las últimas versiones del sistema operativo.

