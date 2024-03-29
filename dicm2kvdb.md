# dicm2kvdb

## parser in and out

Un parseador lee un formato complejo de datos y metadatos y lo transforma en otro más fácil de usar en memoria. Lo deserializa haciendo acesible cada átomo de data o metadata desde un índice en memoria. La forma genérica de tal índice es el formato key-value (KV). Pero en razón de la profundidad de la metadata DICOM (atributos que contienen dataset), otras opciones fueron elegidas.

Hasta ahora, conocemos dos tipos de parseadores DICOM:

- El primero (por ejemplo dcm4che) transforma la codificación binaria en estructuración textual xml y luego crea en memoria el Document Object Model (DOM) correspondiente de tal forma a poder usar herramientas genéricas de xml (en particular XPath y XSLT) para acceder individualmente a cada átomo de metadata.

- El segundo (por ejemplo dcmtk) usa programación orientada a objetos y define las clases de objetos, múltiples instancias de las mismas y relaciones entre ellas (sequence, item, attribute, etc) en memoria para deserializar el dicom binario original.

Ambos estos tipos de parseadores implican el uso de mucha memoria y llegan a su límite operativa cuando por ejemplo se trata de parsear un estudio pesando 10 GB. Para lograrlo, se normalizó la disección metadata / data (que contiene muchos bytes, por ejemplo pixeles de una imagen, etc) y dentro de la metadata referencia a la data por referencia de tipo url. DICOM XML y DICOM JSON adoptaron esta técnica y llaman bulkdata a los datos no copiados dentro del xml o json.

Proponemos otra opción para la escritura de un parser DICOM: el uso del tradicional modelo KV para registrar el resultado del parseo dentro de una base de datas KV (KVDB). Para tal opción, el key no puede ser estrictamente equivalente al tag de un atributo, sino que compone los tags secuencias del contexto y el tag del atributo. Los detalles del formato de key se encuentran [ahí](.) La presencia del contexto dentro del key es lo que caracteriza este parseador. Por eso, le llamamos DCKV: "DICOM CONTEXTUAL KEY VALUE".

## KVDB LSM-Tree

Facebook usa LSM-Tree como motor de su base de datos mysql para registrar el "social graph". Hicieron un branch de levelDB y crearon la libraría RocksDB, que usan desde MyRocks Engine como reemplazo de innoDB como motor de Mysql server. La razón de esta ingenieria es que innoDB no aprovecha la velocidad de los SSD. RocksDB hace mejor porque trabaja con bloques (generalmente de 64 MB), el primero de los cuales está en memoria dinámica, el siguiente en memoria pero siendo immutable, listo para copiar a SSD, los 3 siguientes en una primera capa en forma de archivo SST (Sorted String Table) sobre SSD, y luego más archivos SST conteniendo keys de rango más acotado, lo que permite ignorar bloques enteros cuando se busca un key dentro de todos los archivos del árbol almacenado en el SSD. Una explicación más precisa del LSM-Tree se encuentra aquí: https://dev.to/creativcoder/what-is-a-lsm-tree-3d75

Las ventajas de este modelo son:
- para listas de key-value chicas, todo se computa en memoria
- cuando la lista desborda, se complementa con archivos escritos a SSD de forma totalmente transparente para el programa usando la libraría.

### Tutoriales RocksDB:

- optimizado para SSD: https://artem.krylysov.com/blog/2023/04/19/how-rocksdb-works/
- rust: https://blog.petitviolet.net/post/2021-03-25/use-rocksdb-from-rust
- rust (integración RocksDB dentro de un programa de sql): https://blog.petitviolet.net/post/2021-05-25/building-database-on-top-of-rocksdb-in-rust https://github.com/petitviolet/rrrdb

## Caracteristicas de KVDB útiles para DCKV

- keys y values son byte chains
- keys sorteados Permite delimitar rangos, que se visitan por iterador.
- particionado lógico en varias DBs (DBs, o categories o "column family" https://github.com/facebook/rocksdb/wiki/Column-Families). Cuando se abre la base en lectura, se puede seleccionar cuales column family abrir. No es obligatorio abrir todas.
- posibilidad de editar las DB integralmente en memoria (memcache) antes de su escritura a SSD.
- Una base de datos está materializada por un directorio dentro de un sistema de archivos. El parametro para abrir una base de datos es su ubicación dentro del sistema de archivos. Es posible abrir la db desde una reubicación.


### Definimos las categorias siguientes:
     
  - privado: atributos de grupo impar, privados
    
  - serie: atributos de nivel paciente estudio y serie y sop (grupo2), comunes a todas las instancias. Agregamos en esta categoria los atributos de nivel instancia de objectos SR y encapsulatedCDA, de tal forma que dichos objetos esten completamente accesibles desde una sola column family.
    
  - canvas: atributos de presentación de la imagen en un canvas (columnas, profundidad, ventana, etc...).
    
  - nativo: atributos específicos de la representación nativa (bitmap) de la imagen, incluyendo el atributo 7FE0,0010 de pixeles cuando el contenido es copiado
    
  - encapsulado: alternativa a nativo para las imágenes en sintaxis de transferencia comprimida. Los fragmentos van en otra categoria específica. 
                
  - default: todo los otros atributos. En caso que la clasificación dentro de una categoría no sea exhaustiva, no tendría consecuencias graves, porque el atributo no categorizado se encontraría en la categoría de todo lo no categorizado.
    
  
Nota:
  
Una serie puede:
- contener ni nativo ni encapsulado. Por ejemplo serie de CDA encapsulado
- contener nativo
- contener encapsulado
- contener ambos nativo y encapsulado (pero cuando se serializa se usará o nativo o encapsulado)



## workflow de recepción inicial, sin coerción ni compresión

- parseo hasta (0002,0010) : 3 atributos en variables
  
  - verificar (0002,0010) "Transfert Syntax" implicit o big -> abortar
    
  - verificar (0002,0003) "SOP Instance" pre-existente en file system: ¿qué hacer?
    
  - en función de (0002,0002) "SOP Class":
    
    - CDA,SR,KOS:
       - creación db serie
       - copia atributos (0002,0002), (0002,0003), (0002,0010) a serie
       - parseo con handlers de db (series, series, series, series, series, series)
       - commit
       - move a IN/aetDest/aetSource/date/studyUID/mod_seriesUID/sopinstanceUID.mdbx

    - otro:
       - creación db series, canvas, native, encap, default, private      
       - copia atributos (0002,0002), (0002,0003) a default
       - copia de (0002,0010) a canvas
       - parseo con handlers de db (series, canvas, native, encap, default, private)
       - elimination bases vacias
       - commit
       - move a IN/aetDest/aetSource/date/studyUID/mod_seriesUID/sopinstanceUID.mdbx

- en output, se entrega la ruta del archivo creado, o un mensaje de error, empezando por "ERROR". Si el llamado a dicm2kvdb espera una respuesta, por ejemplo confirmación de recepción, la obtiene lo más rápidamente posible, dado que el parseo está incorporado al proceso de escritura a SSD y que no se procede en esta etapa ni a coerción ni a compresión.
