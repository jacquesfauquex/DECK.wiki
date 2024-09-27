# eDCKV

[DCKV](https://github.com/jacquesfauquex/DCKV/wiki) defines los key-value para registrar una instancia DICOM. eDCKV agrega la posibilidad de registrar **todas las instancias de un estudio** DICOM dentro de un único listado de key-value para todas las instancias. La "e" de eDCKV recuerda la palabra exam en ingles (o estudio en español).


Formalmente, los keys eDCKV son derivadas de las keys DCKV mediante prefijo (PREF) de 8 bytes, que permite identificar la serie e instancia a la cual se refiere el resto del key.

```
DCKV:       (SQIT)* ATRC
eDCKV: PREF (SQIT)* ATRC
```

Además de permitir la coexistencia de atributos de instancias distintas, el prefijo clasifica dichos atributos por familias transversales a las instancias.

```
DCKV
|
+------------+--------------+---------------+----------------+--------------+
|            |              |               |                |              |
[E]xamDCKV   [S]eriesDCKV   [P]rivateDCKV   [I]nstanceDCKV   [N]ativeDCKV   [C]ompressedDCKV
                                                                            |
                                              +--------------+--------------+
                                              |              |              |
                                              [F]astqlDCKV   [H]ighqlDCKV   [O]riginalqlDCKV
                                                                  
```



## [E]xamDCKV 
`00 00 00 00 00 00 00 00` : atributos de nivel patient y study, comunes a todas las instancias del estudio.
- **prefijo empezando con 00 00**
- En eDCKV, se guarda una sola copia de estos atributo, que no tiene referencia ni de serie ni de instancia.


## [S]eriesDCKV
`00 01 SS SS CC CC RR RR` : atributos de nivel serie comunes a todas las instancias de la serie
- **prefijo empezando con 00 01**
- `SS SS` : short litte endian -32768 <> +32767 correspondiente al número de serie. 
   - Si el número de serie no existe, se crea uno negativo 
      - 0x8000 (-32768 está FF FF :reservado para cda encapsulated de solicitud.
      - 0x8001...0x800F reservados para CDA de informe
      - 0x8010...0x8FFF sirven para numeros de series artificiales
- `CC CC` : índice en la [tabla de sop class](https://github.com/jacquesfauquex/DCKV/blob/master/dicm/SopClasses.m).
- `RR RR` : contiene 00 00 salvo que sea por ejemplo un grayscale softcopy presentation state (GSPS) o similar que indica como presentar otra serie. En este caso, RR RR contiene el número de serie atribuido a la serie que contiene los pixeles sobre los cuales aplica la representación. Ver el módulo Presentation State Relationship, attribute Referenced Series Sequence 00081115 [acá](https://dicom.innolitics.com/ciods/grayscale-softcopy-presentation-state/presentation-state-relationship) y [acá](https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.11.html#sect_C.11.11).
- el formato del prefijo no contiene referencia a ninguna instancia particular de la serie. El mismo atributo tiene validez para todas las instancias de las serie.
   - El atributo 00080080 InstitutionName es de nivel serie en el estándar DICOM. Derogamos esta disposición y le consideramos como de nivel exam.


## [P]rivateDCKV
`00 02 SS SS II II 00 00` : atributos privados.
- **prefijo empezando con 00 02**
- `II II` : short litte endian -32768 <> +32767 correspondiente al nro de instancia
- estos atributos pueden ignorarse en las respuestas de un VNA y se guardan exclusivamente para el caso de entrega de copias de las imágenes a una estación de trabajo de la misma marca que el equipo de adquisición.


## [I]nstanceDCKV
`00 03 SS SS II II 00 00` : prefijo de los atributos propios de una instancia
- **prefijo empezando con 00 03**
- Si el parseo descubre un atributo nuevo (por ejemplo un atributo definido en un suplemento reciente al estándar DICOM), se agrega a nivel instancia, repetido en cada una de ellas.
   

## [N]ativeDCKV
`00 04 SS SS II II 00 00` : atributos imagen en formato nativo
- **prefijo empezando con 00 04**
- en forma nativo no puede haber más de una imagen en una instancia
- además del atributo 7E000010 de pixeles, entran tambien en este grupo
   - obviamente 7E000008 7E000009 (que se alternativas a 7E000010 para pixel tipo float y double
   - per tambien algunos atributos más directamente relacionados con la compresión o no
      - 00020010 transfert syntax
      - 00082111 derivation description
      - 00204000 image comment
- distinción de prefijo nativo y comprimido permite que coexisten dentro de eDCKV dos representaciones de los pixeles. Una nativa y otra comprimida. En caso que existan ambos, cuando se exporta la imagen, se tiene que seleccionar el uno o el otro.

## [C]ompressedDCKV
`00 05 SS SS II II FF FF` : atributos imagen en formato encapsulado comprimido
- **prefijo empezando con 00 05**
- `FF FF` : unsigned short litte endian numera los frames del atributo 0x7FE00010 en caso de pixeles encapsulados. Se crea una copia del atributo para cada frame. Los dos bit de menos peso (bits 0 y 1) indican el nivel de calidad (0=base, 1=fast, 2=hres, 3=idem). bits 16-2 indican el numero de fragmento. En enhanced objects es igual a numero del frame (empezando con 1). Permite el registro de un máximo de 20479 frames dentro de un SOP instance.

## [F]astqlDCKV   [H]ighqlDCKV   [O]riginalqlDCKV
`00 05 SS SS II II FF FF` : atributos imagen en formato comprimido
- complementa C en caso de compresión JPEG2000 lossless con 4 'quality layers' -capas de calildad- (C,F,H,O)
- para este caso, los fragmentos de la capa de calidad más baja quedan dentro de C, con los otros atributos relativos a los pixeles almacenados, y distribuimos, con mismo key los fragmentos de capa de calidad en F, H, O en otras categorias.

Nota explicativa : existen tres tipos de encapsulación, de los cuales dos son estándares:
- la instancia de imagen única con varios niveles de calidad, cada uno dentro de un fragmento
- el objeto enhanced con varios frames distintos dentro de una única instancia. En este caso, el estándar dictamina que cada fragmento contenga un frame completo.
- nos interesa implementar también un caso especifico de la combinación de ambos tipos como formato de almacenamiento de pacs: JPEG2000 losseless con 4 capas de calidad separadas en fragmentos distintos para cada frame de un multiframe. Para exportar el multiframe, se requiere una combinación de los niveles de calidad. Se realiza por transcoding a la salida del pacs, transformando uno o más niveles de calidad en un unico output. Si el transcoding usa menos de 4 layer, es lossy. Si usa los 4 layers es lossless.

ver (Per-Frame Functional Groups Sequence)[https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.16.html#sect_C.7.6.16].

## Serialization to file system

The numerous eDCKV key value of a study are serialized to file system as a directory containing up to 9 files. The directory is named using the Study Instance UID. The files are named using the first prefix and key of the contents, followd by the extension '.e', '.s', '.p', '.i', '.n', '.c', '.f', '.h', '.o', depending on the category. If there is no key value in a category, there shall be no file for it.

## structure of a file

The file is a sequence of
- one or more buffers made of a preface and one or more key-value
- one epilog

### buffers

The maximum size of a buffer is 0xFFFF bytes.
It can contain a maximum of 255 root attributes (sequence contents doesn't count)

The preface is made of:
- bytes0-3: offset of next buffer data or of epilog (that is that the four latest bytes of the curreafter 
- byte1: key value count. 0x00 means that this buffer is a continuation of the last value of the previous one.
- bytes2-3: 
- bytes 2-35: [md5](https://github.com/BLAKE3-team/BLAKE3/tree/master/c)


The key values within the files are written as follows:
- 1 byte: length of the key (kl). This length includes the prefix length.
- kl bytes: the key
- 4 bytes: length of the value (vl)
- vl bytes: the value

All the keys of an instance are in ascending order, without bytes between them. 



### Preface format

- byte0: 00 (which can't be misinterpreted as being a kl since all kl are positive)
- byte1: character e, s, p, i, n, c, f, h, o, indicating the category of the contents
- bytes2-3: key value count written in little endian. 0x0000 means that this buffer is a continuation of the last value of the previous one.
- bytes 4-35: md5

### epilog

### benefits of this design
- read only the necesary files (for instance, p can be overlooked in most situations)
- possible coexistence of native and compressed versions with one copy of the common metadata only
- the 4 first bytes confirm the type of the file
- the following 4 allow for precisely sized array for key reading

### concurrency
Objects of a same study may be received by concurrent processes. We avoid dealing with this problem in the parser by means of a two-layers orquestration:
- base layer: parsing processes dump the results in new dirs, made visible at the finalization of the task
- upper layer: an unique asyncronous process scans the repository to:
   - find new dirs, 
   - checks if a corresponding study uid folder exists:
      - if true, it merge the contents of the new dir
      - if false, it renames the new dir

#### dirs names
The listing of a dir follows the alphabetic order, where:
- a starting '.' makes it invisible
- a starting '+' places the dir before any number-starting names in the list

While a parsing is busy writting, it does so to a .UUID dir. When it has commited the last writing, it changes the name of the dir to '+studydate@uuid=studyuid', making it visible. The new name contains information for the checking of the preexistence of the destination dir in the repository. Furthermore, it containes a uuid, to allow the coexistence of various new dirs in the waiting list to be processed by the upper layer process.

The scanning process finds a '+' dir and integrates it in the repository