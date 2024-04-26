# viewdckv

## contexto

dicm2dckv permite acceso granular y rapido a cualquier atributo de cualquier instancia de un estudio. El paradigma es muy diferente del de los PACS tradicionales, que copian unos atributos a índice y necesitan leer el archivo dicm de cada instancia para encontrar los otros atributos necesarios a la visualización.

DICOMweb fue diseñado para coexistir con PACS tradicionales. Es el protocolo usado por los visualizadores DICOM HTML5. Es muy ineficiente, salvo eventualmente implementación muy sofisticada de los métodos REST metadata y bulkdata. Aún así, se transfiere al visualizador :
- más datos de lo necesario, 
- un mismo dato varias veces,
- los datos de pixeles tales cuales, sin posibilidad de progresión de la nitidez con layers de calidad.

studydckv, formato kv de almacenamiento de datos dentro de un PACS de nueva generación fue diseñado para optimizar todos estos aspectos.

La delimitación qido / wado dentro de un estudio desaparece. Todos los pedidos REST de studydckv piden especificamente un conjunto de atributos (incluyendo o no los pixeles) y no reciben nada más. Además el formato studydckv tiene por separado 4 layers de calidad para poder mostrar la imagen como miniatura, baja resolución, alta resolución y sin pérdida. De tal forma que se puede bajar el nivel bajo y luego los niveles adicionales, sin volver a bajar los niveles anteriores.

## tecnología

Interacción de html5, javascript, webassembly rust y webgl.

## modelo de datos

El mismo modelo de datos dckv (un key value clasificado con key y value siendo de tipo bytechain) se usa de ambos lados servidor / cliente. Del lado servidor, la fuente de dckv es una base de datos mdbx y del lado cliente un hashmap en memoria.

El visualizador cliente pide todos los atributos que necesite via request REST, que del lado servidor un Connector recibe y transforma en pedidos a la base de datos mdbx. Se implementan macros, que corresponden muy exactamente con la información que necesita el visualizador.

