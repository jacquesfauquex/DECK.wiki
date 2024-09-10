# eDCKV

eDCKV es DCKV con un prefijo PREF. 

DCKV
|
+----------+------------+-------------+--------------+------------+
|          |            |             |              |            |
examDCKV   seriesDCKV   privateDCKV   instanceDCKV   nativeDCKV   compressedDCKV

[DCKV](https://github.com/jacquesfauquex/DCKV/wiki) defines los key-value para registrar una instancia DICOM. eDCKV agrega la posibilidad de registrar todas las instancias de un estudio DICOM dentro de un único listado de key-value.

Se logra vía un prefijo de 8 bytes agregado a cada key, que permite identificar la serie y la instancia a la cual se refiere el resto del key.

Definimos varias formas del prefijo PREF.


## (0) prefijo atributo study/patient

`00 00 00 00 00 00 00 00` : atributos de nivel patient y study, comunes a todas las instancias del estudio.


## (1) prefijo atributo serie

`00 01 SS SS CC CC RR RR` : atributos de nivel serie comunes a todas las instancias de la serie

`CC CC` : índice en la [tabla de sop class](https://github.com/jacquesfauquex/DCKV/blob/master/dicm/SopClasses.m).

`RR RR` : contiene 00 00 salvo que sea por ejemplo un grayscale softcopy presentation state (GSPS) o similar que indica como presentar otra serie. En este caso, RR RR contiene el número de serie atribuido a la serie que contiene los pixeles sobre los cuales aplica la representación. Ver el módulo Presentation State Relationship, attribute Referenced Series Sequence 00081115 [acá](https://dicom.innolitics.com/ciods/grayscale-softcopy-presentation-state/presentation-state-relationship) y [acá](https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.11.html#sect_C.11.11).


## (2) prefijo atributo privado

`00 02 SS SS II II 00 00` : atributos privados.


## (3) prefijo atributo instancia

- `00 03 SS SS II II 00 00` : prefijo de los atributos propios de una instancia

`00 03` : permite distinguir eDCKV keys de DCKV keys (grupo 00 00 no existe en el diccionario DICOM)
`SS SS` : short litte endian -32768 <> +32767 correspondiente al número de serie. 
   - Si el número de serie no existe, se crea uno negativo 
      - 0x8000 (-32768 está FF FF :reservado para cda encapsulated de solicitud.
      - 0x8001...0x800F reservados para CDA de informe
      - 0x8010...0x8FFF sirven para numeros de series artificiales
`II II` : short litte endian -32768 <> +32767 correspondiente al nro de instancia
   

## (4) prefijo atributo imagen en formato nativo

`00 04 SS SS II II 00 00` : atributos imagen en formato nativo


## prefijo atributo imagen en formato comprimido

`00 05 SS SS II II FF FF` : atributos imagen en formato comprimido

`FF FF` : unsigned short litte endian numera los frames del atributo 0x7FE00010 en caso de pixeles encapsulados. Se crea una copia del atributo para cada frame. Los dos bit de menos peso (bits 0 y 1) indican el nivel de calidad (0=base, 1=fast, 2=hres, 3=idem). bits 16-2 indican el numero de fragmento. En enhanced objects es igual a nro de frame (empezando con 1). Permite el registro de un máximo de 20479 frames dentro de un SOP instance.

Nota : existen tres tipos de encapsulación, de los cuales dos son estándares:
   - La instancia de imagen única con varios niveles de calidad, cada uno en un fragmento
   - el objeto enhanced con varios frames distintos dentro de una única instancia. En este caso, el estándar dictamina que cada fragmento contenga un frame completo.

Como formato de almacenamiento de pacs, nos interesa implementar también un caso especifico de la combinación de ambos tipos, con 4 niveles de calidad JPEG2000 separados en fragmentos distintos para cada frame de un multiframe.


ver (Per-Frame Functional Groups Sequence)[https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.16.html#sect_C.7.6.16].
