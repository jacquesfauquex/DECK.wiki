# eDCKV

eDCKV es DCKV con un prefijo 0SFI (grupo 0000, #series, #frame, #instance). 

[DCKV](https://github.com/jacquesfauquex/DCKV/wiki) defines los key-value para registrar una instancia DICOM. eDCKV agrega la posibilidad de registrar todas las instancias de un estudio DICOM dentro de un único listado de key-value.

Se logra vía un prefijo de 8 bytes agregado a cada key, que permite identificar la serie y la instancia a la cual se refiere el resto del key.

Definimos 3 tipos de prefijo depdendiendo de si el atributo es de nivel instance, series o study/patient.

## prefijo atributo instancia

- 00 00 SS SS FF FF II II : prefijo de los atributos propios de una instancia

00 00 : permite distinguir eDCKV keys de DCKV keys (grupo 00 00 no existe en el diccionario DICOM)
SS SS : short litte endian -32768 <> +32767 correspondiente al número de serie. 
   - Si el número de serie no existe, se crea uno negativo 
      - 0x8000 (-32768 está FF FF :reservado para cda encapsulated de solicitud.
      - 0x8001...0x800F reservados para CDA de informe
      - 0x8010...0x8FFF sirven para numeros de series artificiales
   
FF FF : unsigned short litte endian correspondiente al nro de frame empezando por 1
   - si el objeto no contiene frames (por ejemplo CDA) entonces elegimos el número de frame==0
II II : short litte endian -32768 <> +32767 correspondiente al nro de instancia

Nota : FF FF es sumamente importante para objetos enhanced (multiframe), o sea instancias que contienen más de un frame. En este caso, una serie puede contener una o más instancias que contienen cada una frames de un mismo volumen. Para ordenar los frames del volumen importa más el índice del frame que el número de instancia. Por eso, FF FF va antes de II II en el prefijo. Con SS SS FF FF tenemos la información para seleccionar todos los frames de una serie y ordenarlos. ver (Per-Frame Functional Groups Sequence)[https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.16.html#sect_C.7.6.16].

## prefijo atributo serie

00 03 SS SS CC CC RR RR : atributos de nivel serie comunes a todas las instancias de la serie

CC CC : índice en la tabla de sop class que precisa el sop class de la serie (https://github.com/jacquesfauquex/DCKV/blob/master/dicm/SopClasses.m

RR RR : contiene 00 00 salvo que sea por ejemplo un grayscale softcopy presentation state (GSPS) o similar que indica como presentar otra serie. En este caso, RR RR contiene el número de serie atribuido a la serie que contiene los pixeles sobre los cuales aplica la representación. (Ver el módulo Presentation State Relationship, attribute Referenced Series Sequence 00081115 (acá)[https://dicom.innolitics.com/ciods/grayscale-softcopy-presentation-state/presentation-state-relationship] y (acá)[https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.11.html#sect_C.11.11]

## prefijo atributo study/patient

00 01 00 00 00 00 00 00 : atributos de nivel patient y study, comunes a todas las instancias del estudio

