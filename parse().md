# parse()

## signature

```parse(
         NSData *data,
         uint16 *duobytes,
         uint32 *offset,
         uint64 length,
         uint32 beforetag,
         NSString *keyprefix,
         NSMutableDictionary *hashmap,
         NSError *error
        )
```

## detalles de computo de fin de dataset

- dúobytechainlength, lastdatasettag con valor 0xFFFFFFFF tiene por consecuencia natural que sean ignorados. 

- Cuando ambos tienen valor inferior a max unsigned int, la validación de cualquiera de las dos condiciones finaliza el parseo del dataset.

- el metodo lee los atributos sucesivamente hasta encontrar un tag > lastdatasettag o hasta superar dúobytechainlength - 4. Menos 4 porque otro atributo más requiere por lo menos 4 duóbytes (tag + vr + length). Es necesaria esta sustracción para que le lectura del tag siguiente, necesaria para el while, no se haga por fuera del espacio de data cuando se llega al fin del parseo.

## lógica de parseo

El parseo de primer nivel se interumpe cuando se encuentra item length, lastdatasettag, IZ o SZ

El attributo SQ tiene tratamiento especifico. Una vez evacuados los dos casos que encuentren SQ vacía, arranca el loop de items

Una vez evacuados los dos casos que encuentren el item vacío, arranca la recursion de parseo de dataset

```
dataset loop ( <length or <tag )
|
+------------+------------+
|            |            |
attr vl      attr vll     SQ
                          |
              +-----------+------------+
              |           |            |
              0 length    item loop    SZ
                          |
              +-----------+----------+
              |           |          |
              IQ          dataset    IZ
```

## prototipo

parsea dos objetos y guarda el resultado dentro de un hashmap.

Siendo un prototipo objective-c dónde los keys y values no pueden ser de tipo bytechain, escribimos los keys como strings y en value indicamos offset y length del atributo dentro del archivo de input.

Para la lectura de dúobytechain, accedemos al buffer leido como si fuese una tabla de unsigned shorts (uint16). Los índices y largos corresponden así a dúobytes. Pero dado la serialización little endian, ajustamos las funciones para realizar el swapping necesario.

En total son menos de 200 lineas de código.

Faltan:
- procesamiento especifico de los attributos de pixel, digital signature y trailing padding.
- gestión de errores

https://raw.githubusercontent.com/jacquesfauquex/DICOM_contextualizedKey-values/master/main.m

