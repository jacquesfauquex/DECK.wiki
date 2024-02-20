# parse()

## signature

```

parse(
      uint8_t *keybytes,        //por ref buffer key attritemchain
      uint8 keydepth,           //        nivel en el buffer key attritemchain de esta recurrencia (múltiples de 8)
      uint16 keycs,             //        charset de entorno

      uint8_t *valbytes,        //por ref buffer para valores de tamaño vl
      uint8_t *llbytes,         //por ref buffer para leer vll
      uint32 *ll,               //por ref integer que corresponde al buffer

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
              +-----------+------------+
              |           |            |
              lengthCero  item loop    SZ
                          |
                   +------+----------+
                   |      |          |
                   IQ     dataset    IZ
```


## Técnica de recursión

- las variables pasadas por referencia son unicas y pueden ser leidas y escritas desde cualquier nivel de la recursión
- hacemos referencia a un mismo espacio en memoria (por buffer uint8_t, variable y estructura). variable y estructura permiten escribir y leer mucho más facilmente que si pasaba por el acceso a cada byte individualmente desde el buffer uint8_t. por ejemplo struct ele permite acceder a g,G,u,U,r,l del atributo

Por ejemplo el buffer keybytes está referido también por attrstruct y por itemstruct instanciados dentro de una recursión.

```
keybytes      -------- -------- -------- -------- -------- ... 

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




Faltan:
- registro del cs del item
- procesamiento especifico de los attributos de pixel, digital signature y trailing padding.
- repartición por family

https://raw.githubusercontent.com/jacquesfauquex/DICOM_contextualizedKey-values/master/main.m

