# dckvapi

El modelo de parseo DCKV es una especialización del modelo KV (key value).

Es independiente del modelo KV de una base de datos KVDB o de un transformnador KVT que reciba la información parseada.

Con voluntad de modularización y uso múltiple del código, definimos un API (Aplication Programming Interface) genérico que pemita el interfaz con la mayoría posible de KVDB y KVT. Tiene la forma de un header C con prototipos de funciones. Cualquier KVDB o KVT que implemente estas funciones puede acoplarse al parser.

Cada función del API retorna:
* 1 para decir que la operación no generó errores
* 0 para decir que hubo error

Un KVDB o KVT que no usa tal o cual función del API puede implementar con una sola linea devolviendo el valor 1.

dckvapi define las operaciones necesarias para la creación de contenido parseado (o sea la C del conjunto de operaciones CRUD).
Adicionalmente, podrá definir operaciones U (Update) y D (Delete), pero no son de implementación obligatoria. El parser no las invoca.

dcmvapi define 3 tipos de operaciones:
- tx (transaction)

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

- db (tabla)

```
bool createdb(enum kvDBcategory kvdb);//0 -> no se creó, o ya existe, always kvCoerce mode
bool reopendb(enum kvDBcategory kvdb);//0 -> no estaba abierto o no se pudo reabrir
bool existsdb(enum kvDBcategory kvdb);
```

- cw (creation write)

operaciones exclusivas para creación no categorizada

requiere que todas las enmiendas este clasificadas por key ascendientes

```
bool appendkv(
              uint8_t            *kbuf,
              int                klen,
              BOOL               vll,
              enum kvVRcategory  vrcat,
              NSString           *vurl,
              unsigned long long vloc,
              unsigned long      vlen,
              NSInputStream      *vstream,
              uint8_t            *buFFFF
              );
```
   - appendkv uses vStream y puede cargarlo directamente en el buffer de la db

   - buFFFF es un búfer de 0xFFFF bytes útil para la lectura del stream en otros tipos de implementaciones. Su dimensión corresponde al tamaño máximo de atributos de tipo vl. si vStream is nil, buFFFF contains the data of v


```
bool appendk8v(
               uint64             k8,
               BOOL               vll,
               enum kvVRcategory  vrcat,
               NSString           *vurl,
               unsigned long long vloc,
               unsigned long      vlen,
               uint8_t            *vbuf
               );
```
