# parse()

## signature

```

parse(
      uint8_t *keybytes,        //por ref buffer key attritemchain
      uint8 keydepth,           //        nivel en el buffer key attritemchain de esta recurrencia (múltiples de 8)
      BOOL readfirstattr        //        indica si los 8 primeros bytes del primer atributo ya están en keybytes, 
                                //        o si es necesario leerlos desde el stream
      uint16 keycs,             //        charset de entorno
      uint8_t *valbytes,        //por ref buffer para valores de tamaño vl

      NSInputStream *stream,    //por ref
      uint64 *idx,              //por ref (computación artificial de la posición en el stream, desde el cero del inicio)
      uint32 beforebyte,        //        limite de idx para la secuencia o el item
      uint32 beforetag,         //        limite por valor de tag

      RocksDB *db,              //por ref
      NSError *error

      )
```

## lógica de parseo

El metodo lee los atributos sucesivamente hasta encontrar un tag >= lastdatasettag o hasta superar lo largo predefinido de una secuencia o de un item.

El attributo SQ tiene tratamiento especifico. Una vez evacuado el caso de SQ vacío, arranca el loop de items y recursion de parseo de dataset

```
dataset loop ( <length or <tag )
|
+------------+------------+
|            |            |
attr vl      attr vll     SQ
                          |
   +----------+-----------+------------+
   |          |           |            |
   0000       lengthCero  item loop    ffff
                          |
               +----------+----------+
               |          |          |
               00000000++ dataset    ffffffff--
```


## Técnica de recursión

- las variables pasadas por referencia son unicas y pueden ser leidas y escritas desde cualquier nivel de la recursión
- hacemos referencia a un mismo espacio en memoria (por buffer uint8_t, variable y estructura). variable y estructura permiten escribir y leer mucho más facilmente que si pasaba por el acceso a cada byte individualmente desde el buffer uint8_t. por ejemplo struct ele permite acceder a g,G,u,U,r,l del atributo

Por ejemplo el buffer keybytes está referido también por attrstruct y por itemstruct instanciados dentro de una recursión.

```
keybytes    0 -------- -------- -------- -------- -------- ... 148

primer nivel
attrstruct    gGuUrrll
itemstruct             gGuUrrll

secundo nivel
attrstruct             gGuUrrll
itemstruct                      gGuUrrll

tercer nivel
attrstruct                      gGuUrrll
itemstruct                               gGuUrrll

...
```

- attrstruct es un slice de 8 bytes del buffer keybytes, que puede servir para lectura de stream. Leimos del stream directamente a attrstruct, rellenando así de a 8 bytes el buffer principal keybytes directamente desde el stream, sin copia secundaría. Es sumamente eficiente en cuanto a memoria. Más aún porque se usa el mismo attrstruct para todos los attrs de un dataset.
- la existencia de attrstruct e itemstruct permite hacer la transición entre un nivel de recursión y el siguiente dentro de una secuencia. Lo que era itemstruct en un nivel de la recursion pasa a ser attrstruct en el siguiente nivel.

En resumen, el buffer keybytes se modifica permanente a la ocasión del parseo de cada uno de los attributos de todas las profundidades. Se toman fotos fijas de mismo al momento de registrar cada attributo dentro de rocksdb. El key para rocksdb tiene largo de un multiple de 8 bytes (8 para el primer nivel, 16 para el segundo y así sucesivamente).

## Categorias de atributos

vl bin
- FD://floating point double
- FL://floating point single
- SL://signed long
- SS://signed short
- UL://unsigned long
- US://unsigned short

vl tag code
- AT://attribute tag

vl ascii code
- CS://coded string

vl oid code
- UI://unique ID

vl ascii
- AE://application entity
- AS://age string
- DA://date
- DS://decimal string
- DT://date time
- IS://integer string
- TM://time

vl charset
- LO://long string
- LT://long text
- SH://short string
- ST://short text

vl person
- PN://person name

vll bin
- OB://other byte
- OD://other double
- OF://other float
- OL://other long
- OV://other 64-bit very long
- OW://other word
- SV://signed 64-bit very long
- UV://unsigned 64-bit very long

vll charset
- UC://unlimited characters
- UR://universal resource identifier/locator
- UT://unlimited text

UN
- UN://unknownocesamiento de attributo SQ

SQ
- SQ://sequence

## procesamiento de SQ

- registrar SQ con vr 0000 in rocksdb
- leer ll
- si ll==0 
   - registrar SQ con vr ffff in rocksdb
   - idx+=12
- si ll!=0
   - calcular beforebyteSQ
   - inicializar itemnumber
   - ajustar idx e incrementar depth de 8
   - leer item siguiente desde stream
   - calcular item tag little endian
   - mientras index < limite e item tag es itemstart
      - registrar item start
      - calcular beforebyteIT
      - ejecutar llamado recursivo a parse()
      - si current item attr es fin de item
         - registrar item end
         - mover idx
      - si current item attr es diferente de fin de item
         - crear y registrar un item end
      - incrementar itemnumber
      - calcular item tag little endian
   - decrementar depth de 8
   - registrar fin de secuencia
   - si current item attr es fin de secuencia
      passar a atributo siguiente
   - sino copiar itemstruct a attrstruct


## Faltan:

- procesamiento especifico de los attributos de pixel, digital signature y trailing padding.
- repartición por family

https://raw.githubusercontent.com/jacquesfauquex/DICOM_contextualizedKey-values/master/main.m

