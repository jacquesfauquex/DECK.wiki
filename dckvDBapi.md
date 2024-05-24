# dckvDBapi

El modelo de parseo DCKV es una especialización del modelo genérico key-value.

DCKV es independiente de cualquier modelo específico de bases de datos KVDB o de transformnadores KVT que reciban la información parseada.

Con objetivo de modularización y uso múltiple del código, definimos un API (Aplication Programming Interface) genérico que pemita el interfaz con la mayoría de KVDB y KVT. El dckvDBapi tiene la forma de un header C listando prototipos de funciones. Cualquier KVDB o KVT que implemente estas funciones puede acoplarse al parser.

Cada función del API retorna:
* 1 en caso de operación exitosa
* 0 en caso de operación fallida

Un KVDB o KVT para el cual no es necesaria tal o cual función del API puede implementarla con una sola linea de código, devolviendo el valor 1.

dckvDBapi define 4 perfiles:
- parseo de instancia: la creación de contenido desde parseado de una instancia DICM.
- consolidación de estudio: lectura de DB de instancias, transformación de las keys de instancias (iKey) en keys de estudio (eKey) y agrupación de las mismas dentro de una única DB de estudio.
- lectura: operaciones de lectura de eKeys, discretamente, por rango, por suffix, por regex
- edición:  operaciones Update y Delete

dckvDBapi define las funciones de acceso directo a as DB. Definimos otra api, dckvHTTPapi, de segundo nivel, que usa el primer nivel, para la comunicación rest desde un cliente html5. dckvHTTPapi está definida en la wiki del projecto github.com/opendicom/sirius-view.


## Función para parseo de instancia

```
bool appendkv(
              uint8_t            *kbuf,     //keychain buffer de 0xFF bytes
              unsigned long      kloc,      //0,8,... keychain (nivel de key raíz, encapsulado)
              BOOL               vll,       //vr de largo definido en los bytes 8-11 del atributo, o no
              enum kvVRcategory  vrcat,     //categoriza los VR en menos grupos en función de los requerimientos de representación
              unsigned long long vloc,      //índice del principio del valor del atributo en el stream
              unsigned long      vlen,      //largo predefinido del valor
              BOOL               fromStdin, //cuando la referencia está presente, el valor todavía no fue leído desde el stream
              uint8_t            *vbuf      //búffer de 0xFFFF bytes que contiene el valor (cuando from stdin is false)
              );
```

- requiere que todas las enmiendas esten clasificadas por key ascendientes
- stdin permite pipe que el implementador de API puede aprovechar para evitar copias. mdbx parece permitir esta opción.
- la dimensión de vbuf corresponde al tamaño máximo de atributos de tipo vl. Gracias al uso repetido del mismo búfer, evita repetidas allocaciones de memoria para nuevos búfers.

appendkv es una función de tipo cw(create write). Por su caracter secuencial (append), se puede usar exclusivamente para una creación de instancia. No para complementarla o editarla. En contra parte de estas limitaciones, puede acelerar el proceso de creación de key-value ordenados, porque la instancia dicom ya está ordenada por defecto.


## otras funciones del API para output db

Cuando el output es una db, otras operaciones de inicializaciones son necesarias. dckvapi presenta un modelo genérico que luego se especializa en la implementación para cada db particular.


### tx (transaction)

```
tx urltx(char* url);
```
   - inicialización de una transacción
   - la implementación es responsable de mantenerla abierta para registrar todas las operaciones de db y cw.
   - url indica dónde se registarán las operaciones

```
bool committx(tx);
```
   - finaliza con validación a la transacción. Si la implementación pospone la aplicación de las operaciones hasta la validación, committx es la etapa en la cual se deben aplicar.

```
bool canceltx(tx);
```
   - anula y finaliza la transacción. Si la implementación pospone la aplicación de las operaciones hasta la validación, estas no se aplicarán y quedarán perdidas.


### db (tabla)

```
bool createdb(enum kvDBcategory kvdb);//0 -> no se creó, o ya existe, always kvCoerce mode
bool reopendb(enum kvDBcategory kvdb);//0 -> no estaba abierto o no se pudo reabrir
bool existsdb(enum kvDBcategory kvdb);
```


### ow ((re)opened write) opcional