# DCKV-rocksdb: algoritmo de un parseo perezoso (lazy parsing)

DCKV-rocksdb parsea exclusivamente la succesión de atributos, items y datasets desde un stream DICOM explicit little endian (o transfer syntaxis derivados como lo son todos los transfer syntax comprimidos) y crea los key-value con key y value de tipo bytechain dentro de un hashmap rust, una base de datos rocksdb o similares.

El tipo bytechain de los valores permite copiarlos directamente de DICM binario a base de datos, sin análisis de dichos valores. Tal análisis (segundo nivel de parseo no contemplado dentro de DCKV-rocksdb parser) queda reservado para la serialización, cuando fuese necesario.


## Casos de uso ejemplos

### segundo nivel de parseo innecesario
Queremos corregir el PatientID. Parseamos, sobreescribimos el value de key 00100010PN dentro de rocksdb y serializamos, copiando de vuelta los bytechain de valores tales cuales como habían sido guardados.

### segundo nivel de parseo necesario
Queremos obtener una representación json del dataset. Parseamos, y luego iteramos rocksdb. los dos últimos bytes del key indican una eventual encapsulación o el vr del atributo. En base al vr, se transforma el contenido binario del value en string, number, base64 o lo que corresponda en la representación json.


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

Rgistramos toda secuencia e item como siendo de tamaños indefinidos, delimitados por attributos estructurales que complementan el attributo SQ. Tenemos principio y fin de secuencia y de item, respectivamente SQ, SZ, IQ, IZ.

| key_item_idx | key_tag  | key_vr | value                | comentario
|--------------|----------|--------|----------------------|-----------
|              |          | SQ     | GGggUUuuSQ00FFFFFFFF | 
| 00000001++   | 00000000 | IQ     | FFFEE000FFFFFFFF     | El key_tag 00000000 es siempre el primero del item
| 00000001++   | FFFEE00D | IZ     | FFFEE00D00000000     | el key_item_number incrementa desde 1 y nunca llega a FFFEE00D
| FFFEE0DD     | 00000000 | SZ     | FFFEE0DD00000000     | FFFEE0DD más grande que cualquier key_item_number

nota: los valores de SQ, IQ, IZ y SZ contienen bytechains permitiendo serialización por copia.


## Gramática binaria de un atributo

La gramática binaria de un atributo tiene una de dos formas, una para atributo limitado a valor de tamaño inferior a 65355 bytes y otra para atributos de valor más grande:
 
**vl** : valuelength (short little endian) largo del valor para los atritubos de vr en los cuales el largo no puede superar 65535 bytes (AE,AS,AT,CS,DA,DS,DT,FL,FD,IS,LO,LT,PN,SH,SL,SS,ST,TM,UI,UL,US)

**vll** : valuelargelength (int little endian) largo del valor de los otros vr

idx vl vll   | | grup | unid | vr   | vl   | vll val 
-------------|-|------|------|------|------|--------
dúobyte idx  | | 0    | 1    | 2    | 3    | 4 ...     
largo ushort | | GGgg | UUuu | V_R_ | xxxx | (value) 
largo uint   | | GGgg | UUuu | V_R_ | 0000 | xxxxxxxx (value)


## Arquitectura general

DCKV usa streams para pasar los objetos de un componente a otro.
Especificamos 4 tipos de componentes:
- input stream demultiplexer
-- hashmap parser worker
- series queuing router
-- series rocksdb writer


### input stream demultiplexer

Se trata de la entrada dentro del workflow. Definimos varios componentes alternativos según el modo de entrada:
- servicio DICOMweb store HTTP/1.1 (antes llamado stow) que contiene un mime-multipart (chunked o no) serializando una o más instancias DICM binario (uno por chunk)
- servicio DICOMweb store HTTP/2 (antes llamado stow) que contiene un mime-multipart (chunked o no) serializando una o más instancias DICM binario
- servicio DICOMweb store HTTP/3 (antes llamado stow) que contiene un mime-multipart (chunked o no) serializando una o más instancias DICM binario
- servicio propietario zipstore chunked que contiene un zip multipart (chunked o no) serializando una o más instancias DICM binario (uno por chunk)
- folders and DICMfiles reader
- folders and DICMfiles reader por referencia
- DIMSE storescp

En todos casos, se crea un dúobytechain para cada objeto DICM recortado del preámbulo. Luego se llama por closure al parseador y en función de la respuesta del mismo, se consolida una respuesta al usuario precisando que se pudo parsear, o no. El llamado a parseador, siendo closure, se puede paralelizar.


#### hashmap parser worker

Se reparte la tarea de parseo entre los varios workers predefinidos. 

INPUT : 
- dúobytechain DICM recortado del preámbulo
- referencia a un hashmap vacio
- referencia a un registro de error 
- referencia a variable (para recibir el offset de la parte del stream no parseada)
- referencia a url del archivo (en caso de file DICOM por referencia)

El proceso realiza el parseo, evalua si la parte de pixeles es de tamaño correspondiente a la metadata

```unsigned int newoffset parse(&data, offset, dúobytechainlength, lastdatasettag, keyprefix, &hashmap)```

- el metodo lee los atributos sucesivamente hasta encontrar un tag > lastdatasettag o hasta superar itemlength - 8. Menos 8 porque otro atributo más requiere por lo menos 8 bytes (tag + vr + length). Es necesaria esta sustracción para que le lectura del tag siguiente, necesaria para el while, no se haga por fuera del espacio de data cuando se llega al fin del parseo.
- el metodo contiene un llamado a si mismo (caso attributo vr SQ) de naturaleza recursiva para explorar los datasets encapsulados.
- itemlength, lastdatasettag con valor 0xFFFFFFFF tiene por consecuencia natural que sean ignorados. Cuando ambos tienen valor inferior a max unsigned int, la validación de cualquiera de las dos condiciones finaliza el parseo del dataset.
- data tiene imperativamente que ser más largo que 12 bytes para que el parseo pueda empezar la primera iteración.

```
dataset
|
+------------+------------+-------+-----------+
|            |            |       |           |
attr vl      attr vll     SQ      item end    end tag
                          |
+--------------+----------+-------+
|              |                  |
0 length       SQ end tag         item
                                  |
                                  +--------------+-----------------+
                                  |              |                 |
                                  0 length       item end tag      dataset
```



```
unsigned int newoffset parse(&data, baseoffset, itemlength, lastdatasettag, keyprefix, &hashmap){
currentoffset = baseoffset
itemmaxattroffset = baseoffset + itemlength - 8
tag = data[currentoffset] + (data[currentoffset+1] << 16)
while (( currentoffset < itemmaxattroffset ) && ( tag <= lastdatasettag ))
    vr = data[currentoffset + 2]
    vl = data[currentoffset + 3]

    switch (vr)
	case 0x5341: //AS 4 chars (one value only)
	case 0x4144: //DA 8 chars (one value only)
    	case 0x4541: //AE variable length (eventually ended with 0x20)
	case 0x5444: //DT variable length (eventually ended with 0x20)
	case 0x4d54: //TM variable length (eventually ended with 0x20)
	case 0x5343: //CS variable length (eventually ended with 0x20)
	case 0x4853: //SH variable length (eventually ended with 0x20) charset - CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x4f4c: //LO variable length (eventually ended with 0x20) charset + CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x544c: //LT variable length (eventually ended with 0x20) charset + CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x5453: //ST variable length (eventually ended with 0x20) charset + CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x4e50: //PN variable length (eventually ended with 0x20) charset
	case 0x5349: //IS variable length (eventually ended with 0x20)
	case 0x5344: //DS variable length (eventually ended with 0x20)
	case 0x4C53: //SL Signed Long
	case 0x4C55: //UL Unsigned Long
	case 0x5353: //SS Signed Short
	case 0x5355: //US Unsigned Short
	case 0x4C46: //FL Float
	case 0x4446: //DL Double
	case 0x5441: //AT hexBinary 4 bytes
	    hashmap.set (data:currentoffset + 4:vl) forkey concat(keyprefix,tag,vr)];
	    currentoffset+=4+vl
            tag = data[currentoffset] + (data[currentoffset+1] << 16)
	    break;

	case 0x4955: //UI eventual padding 0x00 cuidado con end C string ! (opción to optimize rep....)
	    hashmap.set (data:currentoffset + 4:vl) forkey concat(keyprefix,tag,vr)];
	    currentoffset+=4+vl
	    tag = data[currentoffset] + (data[currentoffset+1] << 16)
            break;

	case 0x4355: //UC
	case 0x5455: //UT contains one or more paragraphs and Control Characters, CR, LF, FF, and ESC.
	    //may be padded with trailing spaces, which may be ignored, but leading spaces are considered to be significant.
	    //Data Elements with this VR shall not be multi-valued 
	    //and therefore character code 5CH (the BACKSLASH "\" in ISO-IR 6) may be used.
	case 0x5255: //UR (URI/URL) always UTF-8
	case 0x5653: //Signed 64-bit Very Long
	case 0x5655: //Unsigned 64-bit Very Long
	case 0x424F: //OB
            // An octet-stream where the encoding of the contents is specified by the negotiated Transfer Syntax. 
            // OB is a VR that is insensitive to byte ordering 
            // see Section 7.3
            // The octet-stream shall be padded with a single trailing NULL byte value (00H) when necessary
	case 0x444F: //OD
            // A stream of 64-bit IEEE 754:1985 floating point words. 
            // OD is a VR that requires byte swapping within each 64-bit word when changing byte ordering 
            // see Section 7.3
	case 0x464F: //OF
	    // A stream of 32-bit IEEE 754:1985 floating point words. 
            // OF is a VR that requires byte swapping within each 32-bit word when changing byte ordering
            // see Section 7.3
	case 0x4C4F: //OL
	    // A stream of 32-bit words where the encoding of the contents is specified by the negotiated Transfer Syntax.
            // OL is a VR that requires byte swapping within each word when changing byte ordering
            // see Section 7.3
	case 0x564F: //OV
	    // A stream of 64-bit words where the encoding of the contents is specified by the negotiated Transfer Syntax.   
            // OV is a VR that requires byte swapping within each word when changing byte ordering
            // see Section 7.3
	case 0x574F: //OW
            // A stream of 16-bit words where the encoding of the contents is specified by the negotiated Transfer Syntax. 
            // OW is a VR that requires byte swapping within each word when changing byte ordering 
            // see Section 7.3
	case 0x4E55: //UN
            // undefined
	    unsigned int vll = data[currentoffset+4] + ( data[currentoffset+5] << 16 )
	    hashmap.set (data:currentoffset + 6:vll) forkey concat(keyprefix,tag,vr)];
            currentoffset+=6+(vll/2);
            tag = data[currentoffset] + (data[currentoffset+1] << 16)
            break;
            
	case 0x5153: //SQ
	    unsigned int itemcounter=1;
	    keypSQprefix=concat(keyprefix,tag)
	    uint32 vll = data[currentoffset+4] + ( data[currentoffset+5] << 16 )
	    hashmap.set concat(tag,'SQ',00FFFFFFFF) forkey concat(keyprefix,tag,vr)];
	    currentoffset+=6
            tag = data[currentoffset] + (data[currentoffset+1] << 16)
            if (vll==0x0) //empty defined SQ length sequence
	    	hashmap.set FFFEE0DD00000000 forkey concat(keySQprefix,FFFEE0DD00000000SZ)];
	    else 
		if ( tag==0xe0ddfffe )//SQ undefined length without contents
		    hashmap.set FFFEE0DD00000000 forkey concat(keySQprefix,FFFEE0DD00000000SZ)];
		    currentoffset+=4
                    if (currentoffset < itemmaxattroffset) tag = data[currentoffset] + (data[currentoffset+1] << 16)
                    break;
		else
		    //sequence with one or more item(s)
		    while (tag==0xe000fffe) //itemstart (si no, será end tag o atributo siguiente del nivel superior)
			rocksdb set FFFEE000FFFFFFFF forkey concat(keySQprefix,itemnumber,00000000IQ)
                	unsigned int itemlength=data[currentoffset+2]+(data[currentoffset+3]<<16)
			currentoffset+=4
			if (itemlength==0)
			    rocksdb set FFFEE00D00000000 forkey concat(keySQprefix,itemnumber,FFFEE00DIZ)]
		        else
		            if ( tag==0xe00dfffe )//SQ undefined length without contents
//call to recursion
                            else
                                 currentOffset+=4
		            hashmap.set FFFEE00D00000000 forkey concat(keySQprefix,itemnumber,FFFEE00DIZ)];
	                    itemcount++
                            if (currentoffset < itemmaxattroffset) tag = data[currentoffset] + (data[currentoffset+1] << 16)
		    hashmap.set FFFEE0DD00000000 forkey concat(keySQprefix,FFFEE0DD00000000SZ)];
}
```


En OUTPUT, se entrega : 
- un int de offset. si offset es igual a length se parseó correctamente

Los otros resultados están dentro de variables propiedades de la clase que llamó al parser


### series queuing router

INPUT:
- dúobytechain DICM recortado del preámbulo
- referencia al hashmap del dúobytechain ya parseado
- referencia a un registro de error 
- referencia a variable con el offset de la parte del stream no parseada
- referencia a url del archivo (en caso de file DICOM por referencia)

En base a rootdir,studyIUID, seriesIUID:
- verifica si rocksdb está abierto
- si no, crea y abre rocksdb
- llama por closure a series rocksdb writer


#### series rocksdb writer

- analiza los ultimos atributos y los escribe a rocksdb
- si no hay falla, iteración de los key value del hashmap, ajuste de los keys y put del resultado al rocksdb


## Métodos


### DICMstreamProcessor(&stream, rootDir)


El método DICMstreamProcessor(&stream, rootDir): 
- lee 144 bytes de un stream DICOM binario (DICM)
- ajusta el baseoffset de 0 a 144 si se confirma que (stream:128:4) == 0x4D434944, es decir en caso de lectura de un archivo parte 10 del estándar DICOM

- llama parse(&data,baseoffset,dúobytechainlength=(datalength-baseoffset)/2,lastdatasettag=7FE00003,keyprefix='',&hashmap), que devuelve un newoffset para escrutinar data y guarda el resultado del parseo dentro del hashmap rust referenciado en parámetro &hashmap. Permite obtener:
-- la información para crear el keyprefix definitivo de nivel raíz (instanceNumber, aquisition Time ...)
-- la información StudyInstanceUID y SeriesInstanceUID para definir el nombre de archivo de dump de rocksdb dentro de rootDir.
-- eventualmente, información para recuperar los fragmentos de pixel data (extended offset table de fragment-frame)


- busca si existe un dump de la serie dentro de rootDir y lo abre, sino crea un nuevo rocksdb
- itera el hashmap rust y crea los records correspondientes en la rocksdb, clasificandolos por categoria, y luego de prefijar los keys con el numero computado desde los atributos que fueron parseados.
- lee uno de los tags de pixel y si existe mediante método específico:
-- procesa7FE00008() e intenta leer tagsiguiente (OF pixels)
-- procesa7FE00009() e intenta leer tagsiguiente (OD pixels)
-- procesa7FE00010(extendedOffsetTable, ExtendedOffsetTableLength,EncapsulatedPixelDataValueTotalLength)
- si FFFAFFFA existe, procesaFFFAFFFA() (DigitalSignature)
- si FFFCFFFC existe, procesaFFFCFFFC() (DatasetTrailingPadding)




### unsigned int newoffset parse(&data, offset, dúobytechainlength, lastdatasettag, keyprefix, &hashmap)

- DICOM binario (DICM) fue diseñado para microprocesador con registros de 16 bit (2 bytes). Parseamos entonces el bytechain como un dúobytechain, de por 2 bytes a la vez. 
### procesa7FE00008() OF pixels

### procesa7FE00009() OD pixels

### procesa7FE00010(extendedOffsetTable, ExtendedOffsetTableLength,EncapsulatedPixelDataValueTotalLength)
Contiene los pixeles en uno de dos formatos:
- bitmap
- comprimido encapsulado dentro de fragmentos. Eventualmente precedidos por un fragmento tabla de offset.

++++
TODO
++++

#pragma mark · fragments
 


Slice

The return value of the it->key() and it->value() calls above are instances of the rocksdb::Slice type. Slice is a simple structure that contains a length and a pointer to an external byte array. Returning a Slice is a cheaper alternative to returning a std::string since we do not need to copy potentially large keys and values. In addition, rocksdb methods do not return null-terminated C-style strings since rocksdb keys and values are allowed to contain '\0' bytes.