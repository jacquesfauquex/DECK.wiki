# dckv-integra-rocksdb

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

## Integreción de RockDb dentro del pipeline de parseo

- El parseo pasa por una o más etapas segun el producto que se quiere generar
- El origen es un archivo DICOM binario explicit little endian o comprimido (variante de explicit little endian
- Se escribe el resultado dentro un LSM Tree con "column familes", para separar los atributos en categorias. Agrega un poco de complejidad al procesamiento, pero con potencial importante para optimizaciones futuras. 

Por ejemplo: 
- los atributos privados no necesitan pasar a un visualizador html5. 
- Un pacs no necesita guardar los datos del paciente, del estudio o de la serie repetidos en cada una de las instancias de un estudio. 

Definimos las categorias siguientes:

- fmi: file meta information (group 0002)</p>
</li>
<li><p>pri: atributos de grupo impar, privados</p>
</li>
<li><p>stu: (study) atributos de nivel paciente y estudio, comunes a todas las instancias</p>
</li>
<li><p>ser: (series) atributos de nivel serie, incluyendo los de modalidad también</p>
</li>
<li><p>can: (canvas) atributos de presenentación de la imagen en un canvas (columnas, profundidad, ventana, etc...).</p>
</li>
<li><p>nat: (native) atributos específicos de la representación nativa (bitmap) de la imagen, incluyendo el atributo 7FE0,0010 de pixeles</p>
</li>
<li><p>cod: alternativa a nat conteniendo en versión comprimida.</p>
</li>
<li><p>enc: (encapsulated) complemento de cod, que contiene los fragmentos de la codificación. En el caso de un archivo multiframe, hacemos corresponder un frame con un fragmento exactamente.</p>
</li>
<li><p>res: (resource) atributos que en JSON o XML se registran como referencia a un archivo de bulkdata separado (quedan excluidos los enc que )</p>
</li>
<li><p>ref: (reference) lo mismo que res, pero haciendo referencia a la data presentada en el archivo dicom de input (sin copia de la misma)</p>
</li>
<li><p>dat: (dataset) todo los otros atributos. En caso que la clasificación dentro de una categoría no sea exhaustiva, no tendría consecuencias graves, porque el atributo no categorizado se encontraría en la categoría de todo lo no categorizado.</p>
</li>
</ul>
</li>
</ul>
<p>  Notas:</p>
<p>  (1) En cuanto a imagen, si es nativa, can+nat permite mostrar la en pantalla. Si es comprimida, can+cod+enc son necesarios</p>

origen | parso + categorización | compresión | coerción | serialización
-- | -- | -- | -- | --
DICM, XML, JSON | LSM Tree + column families | J2KR (opcional) | en base a directivas json o yamln | DICM, XML o JSON (opcional)
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  


# DCKV integra RocksDB

## Parser

Un parseador lee un formato complejo de datos y metadatos y lo transforma en otro más fácil de usar en memoria. Lo deserializa haciendo accesible cada atomo de data o metadata desde un índice en memoria. La forma genérica de tal índice es el formato key-value.

Conocemos dos tipos de parser DICOM.

El primero (por ejemplo dcm4che) transforma la codificación binaria en estructuración textual xml y luego crea en memoria un Document Object Model (DOM) en base a estructuras complejas de tal forma a poder usar herramientas genéricas de xml (en particular XPath y XSLT) para acceder individualmente a cada atomo de data o metadata.

El segundo (por ejemplo dcmtk) usa programación orientada a objetos y define las clases de objetos necesarios (sequence, item, attribute, etc) en memoria para deserializar el dicom binario original. Se desarrolla para cada clase los metodos y herramientas genéricos para acceder a la información y se instancian las clases tantas veces como necesario para plasmar toda la estructura del objeto.

Ambos estos tipos de parser implican el uso de mucha memoria y llegan a su limite operativa cuando por ejemplo se trata de parsear un estudio de 10 GB. Se resuelve con todos tipos de complejidades adicionales, como por ejemplo referirse a la data que contienen muchos bytes (pixeles de una imagen, etc) y cargarla a memoria exclusivamente cuando sea necesario. DICOM XML y DICOM JSON adoptaron esta técnica y llaman bulkdata a los datos no copiados dentro dell xml o del json.

Pero existe otra opción para la escritura de un parser DICOM, que tal vez no ha sido explorada nunca hasta ahora: la creación de una base de datos Log-structured merge-tree* (LSM-Tree) como resultado del parseo. Tal es el objetivo de DCKV.

## LSM-Tree

Facebook usa LSM-Tree como motor de su base de datos mysql para registrar el social graph. Hicieron un branch de levelDB y crearon la libraría RocksDB, que usan desde MyRocks Engine como reemplazo de innoDB como motor de Mysql server. innoDB no aprovecha la velocidad de los SSD.

RocksDB hace mejor porque trabaja con bloques (generalmente de 64 MB), el primero de los cuales esta en memoria dinámica, el siguiente en memoria pero siendo immutable, listo para copiar a SSD, los 3 siguientes en una primera capa en forma de SST (Sorted String Table) File sobre SSD, y luego más files bloques SST conteniendo keys de rango más acotado, lo que permite ignorar bloques enteros cuando se busca un key dentro de todos los archivos del árbol almacenado en el SSD.

Una explicación más precisa del LSM-Tree se encuentra aquí: [[What is a LSM Tree? - DEV Community](https://dev.to/creativcoder/what-is-a-lsm-tree-3d75)](https://dev.to/creativcoder/what-is-a-lsm-tree-3d75)

Las ventajas de este modelo son:

- para listas de key-value chicas, todo se computa en memoria
  
- cuando la lista desborda, se complementa con archivos escritos a SSD, pero eso de forma totalmente transparente. La libraría RocksDB se encarga de toda la logistica.
  
- La lógica de empresa, en nuestro caso el parseo DICOM no tiene que preocuparse de los detalles operativos que se realizan en la capa fundacional RocksDB. Solo se trata de usar los comandos de inserción, deleción y busqueda provistos por el API de RocksDB.
  

## Tutoriales RocksDB:

- [[How RocksDB works - Artem Krylysov](https://artem.krylysov.com/blog/2023/04/19/how-rocksdb-works/)](https://artem.krylysov.com/blog/2023/04/19/how-rocksdb-works/)
  
- [[Use RocksDB from Rust | petitviolet blog](https://blog.petitviolet.net/post/2021-03-25/use-rocksdb-from-rust)](https://blog.petitviolet.net/post/2021-03-25/use-rocksdb-from-rust)
  
- [[Building Relational Database on top of RocksDB in Rust | petitviolet blog](https://blog.petitviolet.net/post/2021-05-25/building-database-on-top-of-rocksdb-in-rust)](https://blog.petitviolet.net/post/2021-05-25/building-database-on-top-of-rocksdb-in-rust)
  
- [[GitHub - petitviolet/rrrdb: RDB on top of RocksDB in Rust](https://github.com/petitviolet/rrrdb)](https://github.com/petitviolet/rrrdb)
  

##

## Caracteristicas de RocksDB útiles para DCKV

- keys y values son byte streams arbitrarios
  
- keys están sorteados y permiten delimitar rangos visitados por iterator
  
- particionado lógico [[Column Families · facebook/rocksdb Wiki · GitHub](https://github.com/facebook/rocksdb/wiki/Column-Families)](https://github.com/facebook/rocksdb/wiki/Column-Families)
  
- escrito en C++. existe el wrapping [[rocksdb - Rust](https://docs.rs/rocksdb/latest/rocksdb/)](https://docs.rs/rocksdb/latest/rocksdb/) con más de 100 contibutores desde 2014 y por lo menos 2 activos en 2023
  

## Integreción de RockDb dentro del pipeline de parseo

El parseo puede pasar por una o más etapas segun el producto que se quiere generar.

- El origen es un archivo DICOM binario explicit little endian o comprimido (que también es explicit little endian).
  
- Se escribe el resultado dentro un LSM Tree con "column familes", para separar los atributos en categorias. Agrega un poco de complejidad al procesamiento, pero con potencial importante para optimizaciones futuras. Por ejemplo: los atributos privados no necesitan pasar a un visualizador html5. En un pacs no es necesario guardar los datos del paciente, del estudio o de la serie repetidos en cada una de las instancias de un estudio. Definimos las categorias siguientes:
  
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
  

| origen | parso + categorización | compresión | coerción | serialización |
| --- | --- | --- | --- | --- |
| DICM, XML, JSON | LSM Tree + column families | J2KR (opcional) | en base a directivas json o yamln | DICM, XML o JSON (opcional) |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |
|     |     |     |     |     |