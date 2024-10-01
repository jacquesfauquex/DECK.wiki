# dckvDBapi

El modelo de parseo DCKV es una especialización del modelo genérico key-value.

DCKV es independiente de cualquier modelo específico de formato de archivo, de bases de datos o de transformnadores que reciban la información parseada.

Con objetivo de modularización y uso múltiple del código, definimos un API (Aplication Programming Interface) genérico que pemita el interfaz con cualquiera de ellos. El dckvDBapi tiene la forma de un header C listando prototipos de funciones. Cualquier target application que implemente estas funciones puede acoplarse al parser.

Cada función del API retorna:
* 1 en caso de operación exitosa (o sin implementación particular)
* 0 en caso de operación fallida



## general

Cuando el output es una db, algunas operaciones de inicialización son necesarias.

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


## parseo de instancia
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

- requiere que todas las enmiendas esten clasificadas por key en orden ascendiente.
- la dimensión de vbuf corresponde al tamaño máximo de atributos de tipo vl.

appendkv es una función de tipo cw(create write). Por su caracter secuencial (append), se puede usar exclusivamente para una creación de instancia. No para complementarla o editarla. En contra parte de estas limitaciones, puede acelerar el proceso de creación de key-value ordenados, porque la instancia dicom ya está ordenada por defecto.

