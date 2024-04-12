# dckvapi

El modelo de parseo DCKV es una especialización del modelo genérico key-value.

DCKV es independiente de cualquier modelo específico de bases de datos KVDB o de transformnadores KVT que reciban la información parseada.

Con objetivo de modularización y uso múltiple del código, definimos un API (Aplication Programming Interface) genérico que pemita el interfaz con la mayoría de KVDB y KVT. El API tiene la forma de un header C listando prototipos de funciones. Cualquier KVDB o KVT que implemente estas funciones puede acoplarse al parser.

Cada función del API retorna:
* 1 en caso de operación exitosa
* 0 en caso de operación fallida

Un KVDB o KVT para el cual no es necesaria tal o cual función del API puede implementarla con una sola linea de código, devolviendo el valor 1.

dckvapi define:
- OBLIGATORIO: la creación de contenido parseado (o sea la C del conjunto de operaciones CRUD).
- OPCIONAL:    operaciones U (Update) y D (Delete). El parser no invoca estas últimas.

## Función principal

```
bool appendkv(
              uint8_t            *kbuf,    //keychain buffer de 0xFF bytes
              int                klen,     //largo de la keychain
              BOOL               vll,      //vr de largo definido en los bytes 8-11 del atributo, o no
              enum kvVRcategory  vrcat,    //categoriza los VR en menos grupos en función de los requerimientos de representación
              NSString           *vurl,    //url de origen de los datos. Junto con vloc y vlen, permite construir referencias a datos sin copia de los mismos
              unsigned long long vloc,     //índice del principio del valor del atributo en el stream
              unsigned long      vlen,     //largo predefinido del valor
              NSInputStream      *vstream, //cuando la referencia está presente, el valor todavía no fue leído desde el stream
              uint8_t            *buFFFF   //búffer de 0xFFFF bytes que contiene el valor (cuando vstream es nulo) o queda a disposición en caso de vstream referenciado
              );
```

- requiere que todas las enmiendas esten clasificadas por key ascendientes
- vStream permite pipe que el implementador de API puede aprovechar para evitar copias. mdbx parece permitir esta opción.
- buFFFF es un búfer de 0xFFFF bytes recibido por referencia, útil para la lectura del stream. Su dimensión corresponde al tamaño máximo de atributos de tipo vl. Gracias al uso repetido del mismo búfer, evita repetidas allocaciones de memoria para nuevos búfers. Cuando se pasa nil al argumento vStream, buFFFF contiene el valor de v.


## otras funciones del API:

dcmvapi define 4 tipos de operaciones. No incluye operaciones de lecturade kv.


### tx (transaction)

```
bool urltx(char* url);
```
   - inicialización de una transacción
   - la implementación es responsable de mantenerla abierta para registrar todas las operaciones de db y cw.
   - url indica dónde se registarán las operaciones

```
bool committx(void);
```
   - finaliza con validación a la transacción. Si la implementación pospone la aplicación de las operaciones hasta la validación, committx es la etapa en la cual se deben aplicar.

```
bool canceltx(void);
```
   - anula y finaliza la transacción. Si la implementación pospone la aplicación de las operaciones hasta la validación, estas no se aplicarán y quedarán perdidas.

### db (tabla)

```
bool createdb(enum kvDBcategory kvdb);//0 -> no se creó, o ya existe, always kvCoerce mode
bool reopendb(enum kvDBcategory kvdb);//0 -> no estaba abierto o no se pudo reabrir
bool existsdb(enum kvDBcategory kvdb);
```
### cw(create write) obligatorio

### ow ((re)opened write) opcional