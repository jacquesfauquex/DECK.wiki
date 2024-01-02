# dckv integra rocksdb

## parser

Un parseador lee un formato complejo de datos y metadatos y lo transforma en otro más fácil de usar en memoria. Lo deserializa haciendo acesible cada atomo de data o metadata desde un índice en memoria. La forma genérica de tal índice es el formato key-value.

Conocemos dos tipos de parser DICOM

El primero (por ejemplo dcm4che) transforma la codificación binaria en estructuración textual xml y luego crea en memoria el Document Object Model (DOM) correspondiente de tal forma a poder usar herramientas genéricas de xml (en particular XPath y XSLT) para acceder individualmente a cada atomo de data o metadata.

El segundo (por ejemplo dcmtk) usa programación orientada a objetos y define las clases de objetos necesarios (sequence, item, attribute, etc) en memoria para deserializar el dicom binario original. Se desarrolla para cada clase los metodos y herramientas genéricos para acceder a la información y se instancian las clases tantas veces como necesario para plasmar toda la estructura del objeto.

Ambos estos tipos de parser implican el uso de mucha memoria y llegan a su limite operativa cuando por ejemplo se trata de parsear un estudio de 10 GB. Se resuelve con todos tipos de complejidades adicionales, como por ejemplo manejar referencias a la data que contienen muchos bytes (pixeles de una imagen, etc) y cargarla a memoria exclusivamente cuando sea necesario. DICOM XML y DICOM JSON adoptaron esta técnica y llaman bulkdata a los datos no copiados dentro del xml o del json.

Pero existe otra novedosa opción para la escritura de un parser DICOM: la creación de una base de datos Log-structured merge-tree* (LSM-Tree) como resultado del parseo. Tal es nuestro objetivo de DCKV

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
    
  - nat: (native) atributos específicos de la representación nativa (bitmap) de la imagen, incluyendo el atributo 7FE0,0010 de pixeles
    
  - cod: alternativa a nat conteniendo en versión comprimida.
    
  - enc: (encapsulated) complemento de cod, que contiene los fragmentos de la codificación. En el caso de un archivo multiframe, hacemos corresponder un frame con un fragmento exactamente.
    
  - res: (resource) atributos que en JSON o XML se registran como referencia a un archivo de bulkdata separado (quedan excluidos los enc que )
    
  - ref: (reference) lo mismo que res, pero haciendo referencia a la data presentada en el archivo dicom de input (sin copia de la misma)
    
  - dat: (dataset) todo los otros atributos. En caso que la clasificación dentro de una categoría no sea exhaustiva, no tendría consecuencias graves, porque el atributo no categorizado se encontraría en la categoría de todo lo no categorizado.
    
  
  Notas:
  
  (1) En cuanto a imagen, si es nativa, can+nat permite mostrar la en pantalla. Si es comprimida, can+cod+enc son necesarios
  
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

