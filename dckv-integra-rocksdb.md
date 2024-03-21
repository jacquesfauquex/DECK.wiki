# dckv integra rocksdb

## parser

Un parseador lee un formato complejo de datos y metadatos y lo transforma en otro más fácil de usar en memoria. Lo deserializa haciendo acesible cada átomo de data o metadata desde un índice en memoria. La forma genérica de tal índice es el formato key-value. Pero en razón de la profundidad de la metadata DICOM (atributos que contienen dataset), otras opciones fueron elegidas.

Hasta ahora, conocemos dos tipos de parseadores DICOM

El primero (por ejemplo dcm4che) transforma la codificación binaria en estructuración textual xml y luego crea en memoria el Document Object Model (DOM) correspondiente de tal forma a poder usar herramientas genéricas de xml (en particular XPath y XSLT) para acceder individualmente a cada átomo de metadata.

El segundo (por ejemplo dcmtk) usa programación orientada a objetos y define las clases de objetos, múltiples instancias de las mismas y relaciones entre ellas (sequence, item, attribute, etc) en memoria para deserializar el dicom binario original.

Ambos estos tipos de parseadores implican el uso de mucha memoria y llegan a su limite operativa cuando por ejemplo se trata de parsear un estudio pesando 10 GB. Para lograrlo, se normalizó la dissección metadata / data (que contiene muchos bytes, por ejemplo pixeles de una imagen, etc) y dentro de la metadata referencia a la data por referencia de tipo url. DICOM XML y DICOM JSON adoptaron esta técnica y llaman bulkdata a los datos no copiados dentro del xml o json.

Proponemos otra opción para la escritura de un parser DICOM: el uso del tradicional modelo key-value para registrar el resultado del parseo. Para tal opción, el key no es estrictamente equivalente a un tag, sino que compone los tags secuencias del contexto y del tag del atributo. La presencia del contexto dentro del key es lo que caracteriza este parseador. Por eso lo llamamos DCKV: "DICOM CONTEXTUAL KEY VALUE".

## LSM-Tree

Facebook usa LSM-Tree como motor de su base de datos mysql para registrar el social graph. Hicieron un branch de levelDB y crearon la libraría RocksDB, que usan desde MyRocks Engine como reemplazo de innoDB como motor de Mysql server. 

innoDB no aprovecha la velocidad de los SSD. RocksDB hace mejor porque trabaja con bloques (generalmente de 64 MB), el primero de los cuales esta en memoria dinámica, el siguiente en memoria pero siendo immutable, listo para copiar a SSD, los 3 siguientes en una primera capa en forma de archivo SST (Sorted String Table) sobre SSD, y luego más archivos SST conteniendo keys de rango más acotado, lo que permite ignorar bloques enteros cuando se busca un key dentro de todos los archivos del árbol almacenado en el SSD.

Una explicación más precisa del LSM-Tree se encuentra aquí: https://dev.to/creativcoder/what-is-a-lsm-tree-3d75

Las ventajas de este modelo son:
- para listas de key-value chicas, todo se computa en memoria
- cuando la lista desborda, se complementa con archivos escritos a SSD, pero eso de forma totalmente transparente. La libraría RocksDB se encarga de toda la logistica
- La lógica de empresa, en nuestro caso el parseo DICOM no tiene que preocuparse de los detalles operativos que se realizan en la capa fundacional RocksDB. Solo se trata de usar los comandos de inserción, deleción y busqueda provistos por el API de RocksDB

## Tutoriales RocksDB:

- https://artem.krylysov.com/blog/2023/04/19/how-rocksdb-works/
- https://blog.petitviolet.net/post/2021-03-25/use-rocksdb-from-rust
- https://blog.petitviolet.net/post/2021-05-25/building-database-on-top-of-rocksdb-in-rust
- https://github.com/petitviolet/rrrdb

## Caracteristicas de RocksDB útiles para DCKV

- keys y values son byte streams (los tags DICOM también se pueden escribir en forma optima en bytes)
- keys están sorteados y permiten delimitar rangos, que se visitan por iterator (en base a los keyPaths que definimos, se hace posible seleccionar los rangos de una secuencia o de un item
- particionado lógico https://github.com/facebook/rocksdb/wiki/Column-Families (lo usamos para clasificar categorias de atributos)
- escrito en C++. Existe el wrapping rust https://docs.rs/rocksdb/latest/rocksdb/ (más de 100 contibutores desde 2014 y por lo menos 2 activos en 2023)
- BlobDB, separa values grandes de la tabla y accede a ellas por referencia

### BlobDB

https://rocksdb.org/blog/2021/05/26/integrated-blob-db.html

https://github.com/facebook/rocksdb/wiki/BlobDB

BlobDB is essentially RocksDB for large-value use cases. The basic idea, which was proposed in the [WiscKey paper](https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf), is key-value separation: by storing large values in dedicated blob files and storing only small pointers to them in the LSM tree, we avoid copying the values over and over again during compaction. This reduces write amplification, which has several potential benefits like improved SSD lifetime, and better write and read performance. On the other hand, this comes with the cost of some space amplification due to the presence of blobs that are no longer referenced by the LSM tree, which have to be garbage collected.

RocksDB 6.18 version re-implemented BlobDB (RocksDB's Key-Value separation scheme), integrated it into the main logic of RocksDB

Configuración correspondiente:
```
ColumnFamilyOptions.enable_blob_files = config_->RocksDB.enable_blob_files;
min_blob_size = 4096
blob_file_size = 128M
blob_compression_type = lz4
enable_blob_garbage_collection = true
blob_garbage_collection_age_cutoff = 0.25
blob_garbage_collection_force_threshold = 0.8
```


## Integración de RockDb dentro del pipeline de parseo

- El parseo pasa por una o más etapas segun el producto que se quiere generar
- El origen es un archivo DICOM binario explicit little endian o comprimido (variante de explicit little endian
- Se escribe el resultado dentro un LSM Tree con "column familes", para separar los atributos en categorias. Agrega un poco de complejidad al procesamiento, pero con potencial importante para optimizaciones futuras. 

Por ejemplo: 
- los atributos privados no necesitan pasar a un visualizador html5. 
- Un pacs no necesita guardar los datos del paciente, del estudio o de la serie repetidos en cada una de las instancias de un estudio. 

Definimos las categorias siguientes:
 
  - fmi: file meta information (group 0002)
    
  - pri: atributos de grupo impar, privados
    
  - stu: (study) atributos de nivel paciente y estudio, comunes a todas las instancias
    
  - ser: (series) atributos de nivel serie, incluyendo los de modalidad también
    
  - can: (canvas) atributos de presenentación de la imagen en un canvas (columnas, profundidad, ventana, etc...).
    
  - nat: (native) atributos específicos de la representación nativa (bitmap) de la imagen, incluyendo el atributo 7FE0,0010 de pixeles cuando el contenido es copiado

  - natref: (native by referencia) referencia al bitmap de la imagen atributo 7FE0,0010
    
  - cod: alternativa a nat para las imágenes en sintaxis de transferencia comprimida. Los fragmentos van en otra categoria específica
    
  - fra: (fragment) complemento de cod, que contiene exclusivamente los fragmentos comprimidos. En el caso de un archivo multiframe, hacemos corresponder un frame con un fragmento exactamente.

  - fraref: (fragmentos by referencia) alternativa a fra.
    
  - res: (resource) atributos que en JSON o XML se registran como referencia a un archivo de bulkdata separado (quedan excluidos los nat y fra ya categorizados)
    
  - resref: (resource by reference) lo mismo que res, pero haciendo referencia a la data presentada en el archivo dicom de input (sin copia de la misma)
    
  - dat: (dataset) todo los otros atributos. En caso que la clasificación dentro de una categoría no sea exhaustiva, no tendría consecuencias graves, porque el atributo no categorizado se encontraría en la categoría de todo lo no categorizado.
    
  
  ### Notas:
  
  (1) En cuanto a imagen nativa, can+nat permite mostrar la en pantalla cuando los bytes de 7FE0,0010 están en el value. Si se obtienen por referencia, se necesita can+nat+natref más el resource externo. No se agregan las categorias cod, fra, fraref

  (2) Alternativamente una imagen comprimida puede presentarse dentro de un canvas con las categorias can+cod+fra cuando los bytes de los fragmentos están copiados. Si se obtienen por referencia, son necesarios can+cod+fra+ref más el recourso externo. No se agregan las categorias nat, natref

