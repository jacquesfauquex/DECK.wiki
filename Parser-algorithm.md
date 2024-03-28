# DCKV: algoritmo de un parseo perezoso (lazy parsing)

DCKV parsea exclusivamente la succesión de atributos, items y datasets desde un stream DICOM explicit little endian (o transfer syntaxis derivados como lo son todos los transfer syntax comprimidos) y crea los key-value con key y value de tipo bytechain dentro de un hashmap o DB KV.

El tipo bytechain de los valores permite copiarlos directamente de DICM binario a base de datos, sin análisis de dichos valores. Tal análisis (segundo nivel de parseo no contemplado dentro del parser) queda reservado para la serialización, cuando fuese necesario.


## Casos de uso ejemplos

### segundo nivel de parseo innecesario
Queremos corregir el PatientID. Parseamos, sobreescribimos el value de key 00100010PN y serializamos, copiando de vuelta los bytechain de valores tales cuales como habían sido guardados.

### segundo nivel de parseo necesario
Queremos obtener una representación json del dataset. Parseamos, y luego iteramos. los dos últimos bytes del key indican una eventual encapsulación o el vr del atributo. En base al vr, se transforma el contenido binario del value en string, number, base64 o lo que corresponda en la representación json.


## Lexico

**buffer** : espacio mutable FIFO de recepción de bytes. Recibe sucesivamente nuevos bytes hasta una entrega final. Entrega una cantidad de los bytes recibidos los más viejos. Una vez entregados, los bytes ya no son disponibles par el consumidor.

**bytechain** : cadena immutable de bytes a los cuales se accede mediante índice dónde el numero corresponde a un byte. A continuación, a modo de ejemplo, representamos por separado cada byte del bytechain o mediante dos caracteres hexadecimales, o mediante un caracter ASCII seguido de un guión bajo :

idx ```00 01 02 03 04 05 06 07 08 09```

val ```10 00 10 00 P_ N_ 02 00 Y_ O_```

**dúobytechain** : cadena de bytes a los cuales se acceden por pares mediante índice dónde el numero corresponde a dos bytes consecutivos. El índice del ultimo element de un dúobytechain es la mitad del mismo espacio en memoria visto como bytechain. Ejemplo del bytechain visto como dúobytechain :

idx ```00   01   02   03   04  ```

val ```1000 1000 P_N_ 0200 Y_O_```

**(bytechain:offset:length)** : slice de bytechain

**(dúobytechain:offset:length)** : slice de dúobytechain. Multiplicar offset y length por 2 para conocer la cantidad de bytes.

**tag** : etiqueta de dos short DICOM. Lo leimos con swap de bytes gGuU -> GgUu

**vr** : value representation DICOM (dúobytechain ascii). vr está representado en nuestro parseo por a keysuffix ascii

**keyprefix** : parte del key que precede al tag del atributo. Tiene el formato 

```( item attr )* item``` 

O sea: cero o más repeticiones de la dupla número de item + tag del atributo, una para cada nivel de encapsulación, seguido del número del item actual.

En resumen, un key esta formado de la concatenación keyprefix + tag + vr


## Encapsulación

Rgistramos toda secuencia e item como siendo de tamaños indefinidos, delimitados por attributos estructurales que complementan el attributo SQ. Tenemos principio y fin de secuencia y de item.

| key_item_idx | key_tag  | key_vr+cs | value                | comentario
|--------------|----------|-----------|----------------------|-----------
|              |          | 0000      | GGggUUuuSQ00FFFFFFFF | 
| 00000001++   | 00000000 | 2b2b      | FFFEE000FFFFFFFF     | El key_tag 00000000 es siempre el primero del item
| 00000001++   | ........ | VRCS      | ...                  | attrs del item, con CS cuando corrspoonde
| 00000001++   | FFFFFFFF | 5f5f      | FFFEE00D00000000     | el key_item_number incrementa desde 1 y nunca llega a FFFEE00D
|              |          | FFFF      | FFFEE0DD00000000     | FFFEE0DD más grande que cualquier key_item_number

nota: el valor de los atributos estructurales son bytechains permitiendo serialización por copia.


## Gramática binaria de un atributo

La gramática binaria de un atributo tiene una de dos formas, una para atributo limitado a valor de tamaño inferior a 65355 bytes y otra para atributos de valor más grande:
 
**vl** : valuelength (short little endian) largo del valor para los atritubos de vr en los cuales el largo no puede superar 65535 bytes (AE,AS,AT,CS,DA,DS,DT,FL,FD,IS,LO,LT,PN,SH,SL,SS,ST,TM,UI,UL,US)

**vll** : valuelargelength (int little endian) largo del valor de los otros vr

idx vl vll   | | grup | unid | vr   | vl   | vll val 
-------------|-|------|------|------|------|--------
dúobyte idx  | | 0    | 1    | 2    | 3    | 4 ...     
largo ushort | | GGgg | UUuu | V_R_ | xxxx | (value) 
largo uint   | | GGgg | UUuu | V_R_ | 0000 | xxxxxxxx (value)
