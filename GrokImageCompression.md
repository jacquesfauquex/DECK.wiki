# GrokImageCompression

El compresor es el complemento natural de un parseador/serializador DICOM. Para jpeg 2000 (j2k), GrokImageCompression es el mejor de fuentes libres y Kakadu la referencia a nivel comercial. Kakadu por ejemplo se encuentra adentro de OsiriX, visualizador DICOM más usado en el mundo. GrokImageCompression nació de un "crowdfounded project" activamente financiado por Horos / Purview. Alex Bettarini solucionó el desafío de eliminar Kakadu de OsiriX 5.9 y reemplazarla por una integración del compresor jpeg 2000 openjpeg (de la universidad de Louvain) 64 bit. El contexto era de OsiriX privatizandose y Horos intentando mantener un branch indepdendiente 64 bit de OsiriX 5.9 opensource para su propio negocio (Purview).
Por otro lado, Aaron Boxer estaba trabajando un branch mejorado de openjpeg. Finalmente es este branch que quedó incluido en Horos. Aaron Boxer siguió desarrollando muy activamente su branch, mejorando la velocidad del codec e incluyendo nuevas partes del estándar jpeg 2000, en particular "high throughput" (https://ds.jpeg.org/whitepapers/jpeg-htj2k-whitepaper.pdf). Una reorganización mayor de grok tuvo lugar a principio de abril 2024. 

##htj2k
htj2k parece ser definitivamente el camino a seguir para almacenamientos gigantes de imágenes médicas:
- nvidia desarrolló [nvJPEG2000](https://docs.nvidia.com/cuda/nvjpeg2000/userguide.html) con tecnología CUDA para aceleración desde tarjeta gráfica. Ejemplo de pipeline de decodificación: https://github.com/NVIDIA/CUDALibrarySamples/tree/master/nvJPEG2000/nvJPEG2000-Decoder-Pipelined. Mirar también https://developer.nvidia.com/blog/advancing-medical-image-decoding-with-gpu-accelerated-nvimagecodec/
- AWS pone htj2k al centro de su almacenamiemto cloud: https://docs.aws.amazon.com/healthimaging/latest/devguide/reference-htj2k.html. Herramientas AWS rust: https://aws.amazon.com/es/developer/tools/ https://github.com/aws-samples/aws-healthimaging-samples/tree/main/imaging-viewer-ui
- Encord, empresa para la cual trabaja Chris Hafey, incorporó reciente htj2k a su producto DICOM https://encord.com/blog/htj2k-support-for-dicom-files-encord/ .

##jpegxl
Existe una alternativa al uso de j2k. La familia de codecs jpeg, jpeg lossless y el nuevo jpegxl están tambien registrados dentro del estándar DICOM. No obstante, j2k tiene una ventaja tecnologica sobre jpegxl: la posibilidad de segmentar una imagen en varios niveles de calidad, y entregar uno o más niveles dependiendo de la calidad deseada, o entregar niveles adicionales a pedido. Requiere un pacs con almacenamiento preconfigurado con los niveles de calidad y un visualizador diseñado especificamente, pero siendo así, se obtiene realmente una ventaja tecnologica en cuanto a velocidad y ancho de banda, sin perjuicio a la posibilidad de acceder a la calidad óptima, fiel pixel a pixel con el original.

##htj2k webassembly
Además, de por sí, sin la mejora por capas de calidad, htj2k es mucho más rápido que jpeg-xl cuando funciona desde webasembly. https://docs.google.com/document/d/1gS3cc7p00M3_Ub-0AC7shm16H_FCC2IyxqE2TCjpzUI .  Proyecto webassembly kakadu: https://github.com/chafey/kakadujs/

Ejemplo de uso de webassembly (mirar código fuente de las páginas): 
- https://openjph.org/javascript/demo.html
- https://chafey.github.io/openjphjs/test/browser/index.html
- https://github.com/chafey/openjphjs?tab=readme-ov-file

# Instalación de Grok

A principio de abril 2024, Grok, para su versión 12, pasó por una reorganización mayor, incluyendo cambio de dependencias. No es recomendable empezar un proyecto nuevo en base a versión de grok anterior a 12.

Grok 12 requiere el organizador de compilación CMAKE 3.16+ y un compilador C++23, por ejemplo Clang 17 o 18. https://en.cppreference.com/w/cpp/compiler_support/23

Un instructivo de instalación está disponible en https://github.com/GrokImageCompression/grok/blob/master/INSTALL.md .
En él, la referencia a clang 12 nos parece erronea. En el instructivo, leimos que por defecto Grok incorpora librarías de codecs tales tiff y otros. Pero si nuestro workflow usa exclusivamente bitmap raw little endian, no necesitamos estas dependencias y podemos compilar con las directivas:
- -DGRK_BUILD_LiBTIFF:BOOL=OFF
La única dependencia necesaria es a LCMS2, gestión de espacios de colores.


## Instalación sobre macos

- Para macos, el instructivo aconseja homebrew. De hecho grok está publicado también en esta plataforma. 
Preferimos macports a homebrew en razón de compatibilidad con macos versiones 10 y 11. Homebrew se limita a las 3 últimas versiones.

- Appleclang soporta C++23, pero solo desde la versión 15 de XCode (https://developer.apple.com/xcode/cpp/), que requiere una de las últimas versiones del sistema operativo. Clang 17 o 18 se instalan para macos desde macports.

- no supimos como configurar el GUI cmake para que compile con Clang instalado desde macports. Lo hicimos entonces desde terminal:

```
cd github folder
cmake -DCMAKE_C_COMPILER=/opt/local/bin/clang-mp-17 -DCMAKE_CXX_COMPILER=/opt/local/bin/clang++-mp-17 /Volumes/GITHUB/grok
make
make install
```

Instalados (release):
- /usr/local/include/grok-12.0/grk_config.h
- /usr/local/lib/libgrokj2k.12.0.1.dylib
- /usr/local/lib/libgrokj2k.1.dylib
- /usr/local/lib/libgrokj2k.dylib
- /usr/local/include/grok-12.0/grok.h
- /usr/local/bin/grk_decompress
- /usr/local/bin/grk_compress
- /usr/local/bin/grk_dump
- /usr/local/lib/libgrokj2kcodec.12.0.1.dylib
- /usr/local/lib/libgrokj2kcodec.1.dylib
- /usr/local/lib/libgrokj2kcodec.dylib
- /usr/local/include/grok-12.0/grok_codec.h


# instalación webasembly

Instalar entorno de desarrollo [Binaryen Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html)
```
$ emcmake cmake -DBUILD_SHARED_LIBS=OFF -DGRK_BUILD_CODEC=OFF -DGRK_BUILD_LIBPNG=OFF -DBUILD_TESTING=OFF -DGRK_BUILD_CORE_EXAMPLES=ON  PATH/TO/SOURCE
```

decompresión desde node:
```
$ node --experimental-wasm-threads bin/core_decompress_from_buf.js
```

Dado que WebAssembly no permite acceso a sistema de archivos se usa la función core_decompress_from_buf.


