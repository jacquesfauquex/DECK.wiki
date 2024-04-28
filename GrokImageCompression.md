# GrokImageCompression

Un compresor es un complemento de un parseador serializador DICOM. GrokImageCompression es el mejor opensource de ellos para jpeg 2000 (j2k). Kakadu parece ser la referencia a nivel comercial, por ejemplo dentro de OsiriX. GrokImageCompression nació de un "crowdfounded project" activamente financiado por Horos / Purview. Alex Bettarini solucionó el desafío de eliminar la dependencia de OsiriX 5.9 opensource al compresor jpeg 2000 kakadu y reemplazarla por una integración del compresor jpeg 2000 openjpeg (de la universidad de Louvain). El contexto era de OsiriX privatizandose y Horos intentando mantener un branch indepdendiente 64 bit. Hasta aquel punto, el código de OsiriX era abierto, con la excepción de kakadu 64 bit y de una libraría papyrus.
Aaron Boxer (boxerab) estuvó a misma epoca trabajando sobre un branch de openjpeg y finalmente es este branch que quedó incluido en Horos. Aaron Boxer siguió desarrollando muy activamente su branch hasta hoy, mejorando la velocidad del codec e incluyendo nuevas partes del estándar jpeg 2000, por ejemplo "high throughput" (https://ds.jpeg.org/whitepapers/jpeg-htj2k-whitepaper.pdf). Encord, empresa para la cual trabaja Chris Hafey, incorporó reciente htj2k a su producto DICOM https://encord.com/blog/htj2k-support-for-dicom-files-encord/ .

Fuese solamente por tema de velocidad, Grok compite de igual a igual con Kakadu y corre dentro del navegador con webassembly. Eso hace de grok un candidato de primer nivel para uso dentro de un visualizador dicom html5.

Existe una alternativa viable con jpeg, jpeg lossless y el nuevo jpegxl, familia de productos que representan otra rama de los codec considerados por el estándar DICOM.

No obstante, j2k tiene una ventaja tecnologica sobre jpegxl: la posibilidad de segmentar una imagen en varios niveles de calidad, y entregar uno o más niveles dependiendo de la calidad deseada, o entregar niveles adicionales a pedido. Requiere un pacs con almacenamiento preconfigurado con los niveles de calidad y un visualizador diseñado especificamente, pero siendo así, se obtiene realmente una ventaja tecnologica en cuanto a velocidad y ancho de banda, sin perjuicio a la posibilidad de acceder a la calidad óptima, fiel pixel a pixel con el original.

Además, de por sí, sin la mejora por capas de calidad, htj2k es mucho más rápido que jpeg-xl cuando funciona desde webasembly. https://docs.google.com/document/d/1gS3cc7p00M3_Ub-0AC7shm16H_FCC2IyxqE2TCjpzUI

Proyecto webassembly kakadu: https://github.com/chafey/kakadujs/

# Instalación

Grok pasó por una reorganización mayor, incluyendo cambio de dependencias en su versión 12, publicada a principio de abril 2024. Por lo cual no es recomendable empezar un proyecto nuevo en base a versión de grok anterior a 12.

Grok 12 requiere el organizador de compilación CMAKE 3.16+ y un compilador C++23, por ejemplo Clang 17 o 18 cumplen perfectamente con los requisitos de C++23. https://en.cppreference.com/w/cpp/compiler_support/23

https://github.com/GrokImageCompression/grok/blob/master/INSTALL.md
(la referencia a clang 12 nos parece erronea, nos parece necesario clang 17+ en razón del uso de comandos cd C++23

Grok por defecto incorpora librarías de formatos tales tiff y otros, para sus operaciones de transformar desde o hasta estos formatos. Si nuestro workflow usa bitmap raw little endian, no necesitamos estas dependencias y podemos compilar con las directivas:
- -DGRK_BUILD_LiBTIFF:BOOL=OFF

Puede crear librarías dinámicas o estáticas:
- -DBUILD_SHARED_LIBS:bool=ON   (o OFF)

## Instalación sobre macos

Para macos, el instructivo usa homebrew. De hecho grok está publicado también en esta plataforma. 
Preferimos macports a homebrew en razón de compatibilidad con macos versiones 10 y 11.


Appleclang soporta C++23, pero solo desde la versión 15 de XCode (https://developer.apple.com/xcode/cpp/), que requiere una de las últimas versiones del sistema operativo.

Clang 17 o 18 se instalan para macos desde macports (actualmente en versión 2.9.3).

# instalación webasembly

Binaryen Emscripten
```
The Emscripten SDK can installed by following [these instructions](https://emscripten.org/docs/getting_started/downloads.html) The SDK includes a helper script, emcmake, to configure cmake.

emcmake command:

$ emcmake cmake -DBUILD_SHARED_LIBS=OFF -DGRK_BUILD_CODEC=OFF -DGRK_BUILD_LIBPNG=OFF -DBUILD_TESTING=OFF -DGRK_BUILD_CORE_EXAMPLES=ON  PATH/TO/SOURCE

Now the core example that decompresses from a buffer can be runs as follows:

$ node --experimental-wasm-threads bin/core_decompress_from_buf.js

Note: WebAssembly by default is sand-boxed and not allowed to access the file system, so only the core_decompress_from_buf example will run.
```

