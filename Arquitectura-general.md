# Arquitectura general

Mediante INPUT stream, DCKV recibe los objetos DICM en memoria y libera la misma cuando el resultado del parseo este escrito a SSD.

El diseño debe soportar recibir:
- varias requests simultaneas
- más de un objeto en cada request
- varios paquetes para completar el objeto 

Este diseño requiere una gestión fina de los procesos para preservar dos aspectos:
- un tiempo de respueta al request acotado a lo mínimo
- respuesta que confirme que cada uno de los objetos fue recibido correctamente, o no.
- uso optimizado de la memoria y de los núcleos a disposición.

Identificamos varios componentes que tienen que colaborar para implementar la solución completa:
- stream demultiplexer, que permite varias conexiones simultaneas, derivadas a sockets distintos, cada uno gestionado un socket privado desde fork propio.
- stream slicer, que separa el stream en sop instances
- socket reader acoplado al parser de sop instances
- series multiplexer, que crea los objetos series finales para su integración en el pacs.

---

## stream demultiplexer

Se trata de la entrada dentro del workflow. Definimos varios componentes alternativos según el modo de entrada:
- servicio DICOMweb store HTTP (antes llamado stow) que contiene un mime-multipart (chunked o no) serializando una o más instancias DICM binario (uno por chunk)
- servicio propietario zipstore chunked que contiene un zip multipart (chunked o no) serializando una o más instancias DICM binario (uno por chunk)
- folders and DICMfiles reader
- folders and DICMfiles reader por referencia
- DIMSE storescp

En todos casos, se crea un stream para cada objeto DICM recortado del preámbulo. Luego se llama a un parser correspondiente
