# dckv kvdb

## parser

Un parseador lee un formato complejo de datos y metadatos y lo transforma en otro más fácil de usar en memoria. Lo deserializa haciendo acesible cada átomo de data o metadata desde un índice en memoria. La forma genérica de tal índice es el formato key-value (KV). Pero en razón de la profundidad de la metadata DICOM (atributos que contienen dataset), otras opciones fueron elegidas.

Hasta ahora, conocemos dos tipos de parseadores DICOM:

- El primero (por ejemplo dcm4che) transforma la codificación binaria en estructuración textual xml y luego crea en memoria el Document Object Model (DOM) correspondiente de tal forma a poder usar herramientas genéricas de xml (en particular XPath y XSLT) para acceder individualmente a cada átomo de metadata.

- El segundo (por ejemplo dcmtk) usa programación orientada a objetos y define las clases de objetos, múltiples instancias de las mismas y relaciones entre ellas (sequence, item, attribute, etc) en memoria para deserializar el dicom binario original.

Ambos estos tipos de parseadores implican el uso de mucha memoria y llegan a su límite operativa cuando por ejemplo se trata de parsear un estudio pesando 10 GB. Para lograrlo, se normalizó la disección metadata / data (que contiene muchos bytes, por ejemplo pixeles de una imagen, etc) y dentro de la metadata referencia a la data por referencia de tipo url. DICOM XML y DICOM JSON adoptaron esta técnica y llaman bulkdata a los datos no copiados dentro del xml o json.

Proponemos otra opción para la escritura de un parser DICOM: el uso del tradicional modelo KV para registrar el resultado del parseo dentro de una base de datas KV (KVDB). Para tal opción, el key no puede ser estrictamente equivalente al tag de un atributo, sino que compone los tags secuencias del contexto y el tag del atributo. Los detalles del formato de key se encuentran ahí [ahí](.) La presencia del contexto dentro del key es lo que caracteriza este parseador. Por eso, le llamamos DCKV: "DICOM CONTEXTUAL KEY VALUE".

## Gestor RocksDB LSM-Tree de Key-Value

Facebook usa LSM-Tree como motor de su base de datos mysql para registrar el "social graph". Hicieron un branch de levelDB y crearon la libraría RocksDB, que usan desde MyRocks Engine como reemplazo de innoDB como motor de Mysql server. La razón de esta ingenieria es que innoDB no aprovecha la velocidad de los SSD. RocksDB hace mejor porque trabaja con bloques (generalmente de 64 MB), el primero de los cuales está en memoria dinámica, el siguiente en memoria pero siendo immutable, listo para copiar a SSD, los 3 siguientes en una primera capa en forma de archivo SST (Sorted String Table) sobre SSD, y luego más archivos SST conteniendo keys de rango más acotado, lo que permite ignorar bloques enteros cuando se busca un key dentro de todos los archivos del árbol almacenado en el SSD. Una explicación más precisa del LSM-Tree se encuentra aquí: https://dev.to/creativcoder/what-is-a-lsm-tree-3d75

Las ventajas de este modelo son:
- para listas de key-value chicas, todo se computa en memoria
- cuando la lista desborda, se complementa con archivos escritos a SSD de forma totalmente transparente para el programa usando la libraría.

### Tutoriales RocksDB:

- optimizado para SSD: https://artem.krylysov.com/blog/2023/04/19/how-rocksdb-works/
- rust: https://blog.petitviolet.net/post/2021-03-25/use-rocksdb-from-rust
- rust (integración RocksDB dentro de un programa de sql): https://blog.petitviolet.net/post/2021-05-25/building-database-on-top-of-rocksdb-in-rust https://github.com/petitviolet/rrrdb

## Caracteristicas de RocksDB útiles para DCKV

- keys y values son byte streams (los tags DICOM también se pueden escribir en forma optima en bytes)
- keys están sorteados y permiten delimitar rangos, que se visitan por iterator (en base a los keyPaths que definimos, se hace posible seleccionar los rangos de una secuencia o de un item
- selección de key por prefijo
- particionado lógico "column family" https://github.com/facebook/rocksdb/wiki/Column-Families (lo usamos para clasificar categorias de atributos)
- escrito en C++ con api C. Existe el wrapping rust https://docs.rs/rocksdb/latest/rocksdb/ (más de 100 contibutores desde 2014 y por lo menos 2 activos en 2023)
- RocksDB integró la funcionalidad de BlobDB y puede separar values muy grandes de la tabla y acceder a ellas por referencia
- merge
- cuando se abre la base en lectura, se puede seleccionar cuales column family abrir. No es obligatorio abrir todas.
- optimización gracias a escritura por lotes de key-values "rocksDBIndexedWriteBatch"

### RocksDB 6.18+ incluye BlobDB

https://rocksdb.org/blog/2021/05/26/integrated-blob-db.html

https://github.com/facebook/rocksdb/wiki/BlobDB

BlobDB is essentially RocksDB for large-value use cases. The basic idea, which was proposed in the [WiscKey paper](https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf), is key-value separation: by storing large values in dedicated blob files and storing only small pointers to them in the LSM tree, we avoid copying the values over and over again during compaction. This reduces write amplification, which has several potential benefits like improved SSD lifetime, and better write and read performance. On the other hand, this comes with the cost of some space amplification due to the presence of blobs that are no longer referenced by the LSM tree, which have to be garbage collected.

RocksDB 6.18 version re-implemented BlobDB (RocksDB's Key-Value separation scheme), integrated it into the main logic of RocksDB

Configuración correspondiente a nivel column family:
```
ColumnFamilyOptions.enable_blob_files = config_->RocksDB.enable_blob_files;
```


## Integración de RockDb dentro del pipeline de parseo

- El parseo pasa por una o más etapas segun el producto que se quiere generar
- El origen es un archivo DICOM binario explicit little endian o comprimido (variante de explicit little endian
- Se escribe el resultado dentro de una base de datos RocksDB correspondiente a una serie DICOM con "column familes", para separar los atributos en categorias. Agrega un poco de complejidad al procesamiento, pero con potencial importante para optimizaciones futuras. 

Por ejemplo: 
- los atributos privados no necesitan pasar a un visualizador html5. 
- Un pacs no necesita guardar los datos del paciente, del estudio o de la serie repetidos en cada una de las instancias de un estudio. 

### Definimos las categorias siguientes:
     
  - privado: atributos de grupo impar, privados
    
  - serie: atributos de nivel paciente estudio y serie y sop (grupo2), comunes a todas las instancias
    
  - canvas: atributos de presentación de la imagen en un canvas (columnas, profundidad, ventana, etc...).
    
  - nativo: atributos específicos de la representación nativa (bitmap) de la imagen, incluyendo el atributo 7FE0,0010 de pixeles cuando el contenido es copiado
    
  - encapsulado: alternativa a nativo para las imágenes en sintaxis de transferencia comprimida. Los fragmentos van en otra categoria específica. 
                
  - default: todo los otros atributos. En caso que la clasificación dentro de una categoría no sea exhaustiva, no tendría consecuencias graves, porque el atributo no categorizado se encontraría en la categoría de todo lo no categorizado.
    
  
### Nota:
  
Una serie puede:
- contener ni nativo ni encapsulado. Por ejemplo serie de CDA encapsulado
- contener nativo
- contener encapsulado
- contener ambos nativo y encapsulado (pero cuando se serializa se usará o nativo o encapsulado)


# Arquitectura de RocksDB API

Esta descripción no es exaustiva. Es selectiva y describe exclusivamente las caracteristicas útiles para DCKV.
La ilustración en base a código usa el wrapping objective-c (https://github.com/iabudiab/ObjectiveRocks). Pero es de traducción fácil a rust o puro C. 

## ubicación

Una base de datos está materializada por un directorio dentro de un sistema de archivos. El parametro para abrir una base de datos es su ubicación dentro del sistema de archivos. Es posible mover un directorio de base de datos a otra ubicación y luego abrirla desde esta nueva ubicación. Ejemplo de uso de esta caracteristica: 
- crear una db en una úbicación temporaria, 
- parsear archivo dicom, 
- copiar StudyDate, StudyInstanceUID y SeriesInstanceUID, 
- cerrar db
- mover db a ubicación definitiva, que incluye como ultimos elementos del path StudyDate, StudyInstanceUID y SeriesInstanceUID.


## columnar

Una columna es una lista de key-values. Cuando existen más de una columna, las mismas no están sincronizadas, son realmente independientes, cada una con su propia lista de key-values. Cada columna es una instancia de db. RocksDB permite abrir juntas una agrupación de db (llamadas columnas).

Por defecto, una base de datos contiene una sola columna, titulada "default". Existe una versión simplificada de los métodos que ignora el potencial columnar de RocksDB, que realiza las operación sobre la columna "default".

Nuestro diseño usa multiples columnas, por lo cual ignoraremos los métodos limitados a la columna "default". Cada columna está referida por su nombre y el puntero a la instancia de la clase db correspondiente. Es el puntero a la instancia que se usa para invocar la ejecución de métodos.


## apertura

Se distinguen 2 casos:

### apertura creación de db

```
RocksDB *db = [RocksDB databaseAtPath:@"/filesistem/rocksdb" andDBOptions:^(RocksDBOptions *options) {
   options.createIfMissing = YES;
   //other db options
}];

RocksDBColumnFamily *cf1 = [db createColumnFamilyWithName:@"cf1name" andOptions:^(RocksDBColumnFamilyOptions *options) {
   // db Options for the column family
}];
```
El primer comando, gracias a la opción createIfMissing, crea la base de datos. Luego se le adjunta una o más column family con el segundo comando. La instancia de la primera db es responsable de ejecutar el comando, lo que crea el vínculo entre ambos. Por opción se define el nombre de la column family, y como resultado de la operación se obtiene el puntero a la db adjunta (column family).

Se puede pedir a db o a cf1 de ejecutar método definido en el api db.


### apertura db preexistente

```
RocksDBColumnFamilyDescriptor *descriptor = [RocksDBColumnFamilyDescriptor new];
[descriptor addColumnFamilyWithName:@"default" andOptions:^(RocksDBColumnFamilyOptions *options) { // Options }];
[descriptor addColumnFamilyWithName:@"cf1"     andOptions:^(RocksDBColumnFamilyOptions *options) { // Options }];

RocksDB *db = [RocksDB databaseAtPath:@"/Users/jacquesfauquex/rocksdb2" 
                       columnFamilies:descriptor 
                   andDatabaseOptions:^(RocksDBDatabaseOptions *options) { // Options }];
      
NSArray *columnFamilies = [db columnFamilies];
RocksDBColumnFamily *default = columnFamilies[0];
RocksDBColumnFamily *cf1    = columnFamilies[1];
```

Antes de abrir la base de datos preexistente, es necesario crear un descriptor correspondiente a la db por defect y agregando cada column family.

El descriptor pasa como parametro de apertura de la base de datos. El proceso crea instancias de db para la db por defecto y para cada column family.

Se obtiene la lista de punteros correspondiente a cada column family mediante el método columnFamilies ejecutado por la instancia principal "default" de db (puntero devuelto como resultado de la apertura). El método columnFamilies devuelve un array de punteros, de los cuales el columnFamilies[0] repite el puntero a "default".

### De estas descripciones de apertura se debe destacar lo siguiente
- columna family es una subclasse de db, que puede ejecutar todos los métodos de db, excepto la derivación de column family
- tratándose de instancias distintas, se deberan cerrar cada una por separado, empezando por las column families
- el método de apertura de db existente permite especificar todas o más o todas las column families, además de db, que es fundamental y obligatorio.


## escritura por lote

RocksDBIndexedWriteBatch es una lista extensible en memoria de modificaciones a aplicar luego a la base de datos o a cualquiera de sus column family. Es el mismo batch, creado en base a la db que sirve también para las column families

```
RocksDBIndexedWriteBatch *writebatch=[db indexedWriteBatch];
```

Una vez creada, registra secuencialmente las modificaciones a aplicar. Por ejemplo:

```
[writebatch setData:data1 forKey:key1 inColumnFamily:columnFamilies[1]];

[writebatch setData:data2 forKey:key2 inColumnFamily:columnFamilies[0]];
//equivalente a [writebatch setData:data2 forKey:key2];
//referiendose a db "default"
```

En el ejemplo, una vez completa la lista de cambios a realizar, se usa dos veces writebatch:

```
[db applyWriteBatch:writebatch writeOptions:^(RocksDBWriteOptions *writeOptions) { //options } error:&error]
[cf1 applyWriteBatch:writebatch writeOptions:^(RocksDBWriteOptions *writeOptions) { //options } error:&error]
```
La primera operación escribe exclusivamente las modificaciones relativas a db. La segunda exclusivamente relativas a cf1.

## configuraciones principales

https://github.com/iabudiab/ObjectiveRocks?tab=readme-ov-file#configuration

### Nota

El "indexed" en RocksDBIndexedWriteBatch significa que se puede consultar el writebatch y eventualmente modificarlo antes de escribirlo.

```
//cantidad de operaciones en el lote
NSLog(@"%d",rocksDBIndexedWriteBatch.count);

//lectura de un valor
NSData *valueData=[rocksDBIndexedWriteBatch dataForKey:keyData inColumnFamily:cf1 error:&error];
```


# Workflow parseo escritura RocksDB

1. Apertura RocksDB en ubicación temporaria
2. Creación column families default, privado, serie
3. Creación writebatch
4. Parseo metadata repartido dentro de las column families
5. Según los casos creación o no de column families canvas, nativo, encapsulado
6. Parseo data
7. Escritura writebatch
8. Cierre writebatch, column families y db
9. Reubicación definitiva del directorio base de datos