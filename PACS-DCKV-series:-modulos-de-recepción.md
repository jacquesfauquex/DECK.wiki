# PACS DCKV series: modulos de recepción

contexto complejo:
- varias requests simultaneas
- más de un objeto en cada request
- varios paquetes para completar el objeto 

Requiere una gestión fina de los procesos para preservar dos aspectos:
- un tiempo de respueta al request acotado a lo mínimo
- respuesta que confirme que cada uno de los objetos fue recibido correctamente, o no.
- uso optimizado de la memoria y de los núcleos a disposición.

Identificamos varios componentes que tienen que colaborar para implementar una solución completa:
- socket demultiplexer, que permite varias conexiones simultaneas, derivadas a workers distintos, cada uno gestionado un socket privado desde fork propio.
- stream slicer, que llama un worker distinto para cada sop instances
- parser stdin mdbx stdout
- async series multiplexer, que crea los objetos series finales, con eventuales coerciones y compresiones para su integración en el pacs.

---
REQREP

https://bravenewgeek.com/a-look-at-nanomsg-and-scalability-protocols/


https://github.com/blabaere/scaproust

nng

zeromg es el producto inicial, fue base para nanomsg, ahora reeemplazado por nng mejora y abre a nuevos protocolos
para gestionar esta orquestación, nng implementa cirtuitos de distribución tales como websocket.
https://github.com/wishdev/nng/tree/fgets/docs
https://github.com/wishdev/nng/blob/fgets/docs/man/nng.7.adoc
https://crates.io/crates/nng
https://nanomsg.org/v1.1.5/nanomsg.html
https://nanomsg.org/gettingstarted/index.html
https://nanomsg.org/rfcs/index.html
https://nanomsg.org/documentation-zeromq.html
https://staysail.github.io/nng_presentation/nng_presentation.html
https://leanpub.com/nngref2e
https://github.com/wishdev/nng/blob/fgets/docs/man/libnng.3.adoc
https://nng.nanomsg.org/man/v1.7.3/index.html

---

websocket

https://www.rfc-editor.org/rfc/rfc6455
https://http.dev/ws
https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers
https://www.rfc-editor.org/rfc/rfc8441.html
https://www.rfc-editor.org/rfc/rfc9220.html

para comunicar con navegador por http1,2,3
https://github.com/najamelan/ws_stream_wasm?tab=readme-ov-file

rust
https://docs.rs/ws_stream_wasm/latest/ws_stream_wasm/
https://github.com/snapview/tungstenite-rs
http://websockets-rs.github.io/rust-websocket/doc/websocket/index.html
---

## stream demultiplexer

Se trata de la entrada dentro del workflow. Definimos varios componentes alternativos según el modo de entrada:
- servicio DICOMweb store HTTP (antes llamado stow) que contiene un mime-multipart (chunked o no) serializando una o más instancias DICM binario (uno por chunk)
- servicio propietario zipstore chunked que contiene un zip multipart (chunked o no) serializando una o más instancias DICM binario (uno por chunk)
- folders and DICMfiles reader
- folders and DICMfiles reader por referencia
- DIMSE storescp