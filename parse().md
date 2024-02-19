# parse()

## signature

```

parse(
      uint8_t *keybytes,
      uint8 keydepth,
      uint16 keycss,
      uint8_t *valbytes,
      uint8_t *llbytes,
      uint32 *ll,
      NSMutableData *lldata,
      NSInputStream *stream,
      uint64 *idx,
      uint32 beforebyte,
      uint32 beforetag,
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


Faltan:
- consolidación de los datos más largos que el buffer de recepción
- registro del cs del item
- procesamiento especifico de los attributos de pixel, digital signature y trailing padding.
- gestión de errores

https://raw.githubusercontent.com/jacquesfauquex/DICOM_contextualizedKey-values/master/main.m

